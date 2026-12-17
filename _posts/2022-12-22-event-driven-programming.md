---
layout: post
title: Event-driven programming
date: 2022-12-22 00:00:00
categories: [Software, Design]
tags: [embedded, event-driven, state-machine, architecture]
last_modified_at: 2026-11-15
---

> a concept of programming and design system.

## Event-driven programming
  Event-driven is a program structure that can react to multiple event sequences, which can arrive at unpredictable times.
Event-driven application is not in control while waiting for an event(i.e. not active). Once the event arrives, the application is called to handle the event and then it returns to waiting state. This allows an event-driven system to wait for multiple events, so the system remains responsive to all events it needs to handle.  

Event-driven program typically includes: event loop and applications(event process function)  
The event loop: is the only place where the program waits (BLOCK) for events.  
The event-driven application: is not allowed to block(NO BLOCKING), because it must quickly return control after handling each event back to the event loop.  

The event-driven systems shall have key characteristics such as:  
1. asynchronous event delivery  
2. run to completion  
3. inversion of control: event drives the application(i.e. from application point of view, the control resides in event-loop or the sequences of occurred events in the system = inverted compared to sequential program)  
4. non-blocking application  

General structure of an event-loop:
```c
while (1)                /* event-loop */
{
    Event e = get_event();  /* BLOCKING: the event-loop get_event from event queue */
    dispatch(e);            /* NO-BLOCKING: application process the incoming event */
}
```

> **event object:** signals(ID) and parameters(Data)  
> **producer:** actor that pushes event object to event queue(e.g. os, ISR, timer)  
> **consumer:** actor that pops event object from event queue and dispatches to corresponding event handler(e.g. c++ asio io_context, python asyncio)  
> **subscriber:** actor that handles event  
> **rule:** sequential programming shall not be mixed with event-driven programming  

<figure>
  <img src="/assets/img/blogs/2022_12_22/event_loop_execution.svg" alt="Event-driven loop execution vs sequential blocking anti-pattern">
  <figcaption>Event-driven loop (run-to-completion) vs. blocking inside a handler.</figcaption>
</figure>

**Why sequential blocking breaks event-driven systems:**  
In sequential programming, code waits inline (e.g. `delay(5000)` or blocking `recv()`) until step 1 finishes before moving to step 2. If you put a blocking call inside an event handler (`dispatch(e)`):
- The **event loop cannot run** until the handler returns, so all other events in the queue are starved.
- **Run-to-Completion (RTC)** is violated and system responsiveness collapses.

```c
/* DON'T: mixing sequential blocking inside an event handler */
void on_button_pressed(Event const *e) {
    turn_on_led();
    delay_ms(5000);   /* BLOCKING: freezes the entire event loop for 5s! */
    turn_off_led();
}

/* DO: start an async timer and return immediately */
void on_button_pressed(Event const *e) {
    turn_on_led();
    start_timer(SIG_LED_TIMEOUT, 5000);  /* returns right away; timer posts event later */
}

void on_led_timeout(Event const *e) {
    turn_off_led();
}
```

## Best practices for concurrency & active object pattern
  In traditional multithreading, developers often let multiple threads read and write shared variables, then protect them with **mutual exclusion (mutexes, semaphores)**. However, shared-state concurrency quickly creates second-order problems:
- **Blocking & contention:** threads stall waiting for locks, hurting responsiveness.
- **Deadlock, starvation, priority inversion:** harder to reason about and debug as the system grows.
- **Architectural decay:** adding more threads to work around blocked threads makes the system even more fragile.

<figure>
  <img src="/assets/img/blogs/2022_12_22/state_machine.png" alt="Problems of shared-state concurrency and blocking">
  <figcaption>Shared-state concurrency and blocking synchronization cascade into missed deadlines and architectural decay.</figcaption>
</figure>

Best practices to use threads correctly:
  - **isolation of private data** between threads (no shared mutable state)
  - **asynchronous messages** (communicate by passing immutable/copied events rather than calling blocking APIs)

### Active object design pattern
- **Active Object** = `private-data` + `private-thread` + `private-queue`
- To communicate with Active Object: asynchronously posting event to its queue(no direct access to its internal data)
- Events are processed to completion(RTC) sequentially on its own private thread
- Strictest form of OOP(data encapsulation is enforced at thread boundary, not just class boundary)

⟹ **Active Object**: combination of RTOS, OOP, and Event-Driven programming

<figure>
  <img src="/assets/img/blogs/2022_12_22/active_object_pattern.svg" alt="Active Object design pattern architecture">
  <figcaption>Active Objects encapsulate private data, thread, and queue, communicating only via async events.</figcaption>
</figure>

General structure of an Active Object in C/RTOS:
```c
typedef struct {
    QueueHandle_t queue;      /* private-queue */
    TaskHandle_t  thread;     /* private-thread */
    uint8_t       state;      /* private-data (current FSM state) */
    uint32_t      duty_cycle; /* private-data (owned only by this AO) */
} ActiveObject;

void ao_post(ActiveObject *target, Event const *e) {
    queue_send(target->queue, e);  /* async message passing */
}

void ao_thread(void *arg) {
    ActiveObject *me = (ActiveObject *)arg;
    while (1) {
        Event e = queue_receive(me->queue);  /* BLOCKING: wait only at top of loop */
        ao_dispatch(me, &e);                 /* NO-BLOCKING: RTC on private thread */
    }
}
```

| Aspect | Traditional Thread + Mutex | Active Object Pattern |
| :--- | :--- | :--- |
| **Data sharing** | Shared global/heap data guarded by locks | Strictly private data, no locks needed inside AO |
| **Communication** | Synchronous calls / shared flags + mutexes | Asynchronous event posting to private queue |
| **Blocking point** | Scattered across code (every `lock()` / `wait()`) | Single place only: `get_event()` at top of loop |
| **Concurrency bugs** | Race conditions, deadlocks, priority inversion | Eliminated by thread isolation & RTC execution |

## Event, Active Object & Finite State Machine (FSM)
  In real systems, how an Active Object reacts to an event depends not only on *what event just arrived*, but also on *what happened before* (its current context). Without an explicit state model, handlers accumulate boolean flags(`is_initialized`, `is_running`, `has_error`), turning into deeply nested `if/else` spaghetti.

Combining **Event + Active Object + Finite State Machine** solves this cleanly:
> **state:** captures the relevant history/context of an Active Object at a given point in time  
> **transition:** switching from current state to target state upon receiving an event  
> **guard:** optional boolean condition that must hold true for a transition to occur  
> **action:** short, non-blocking operation executed on entry, exit, or during a transition  

<figure>
  <img src="/assets/img/blogs/2022_12_22/fsm_state_transition.svg" alt="Finite State Machine state transitions with error event handling">
  <figcaption>FSM inside an Active Object: explicit states, transitions, and error event handling.</figcaption>
</figure>

Example RTC dispatcher implementing the FSM above:
```c
typedef enum {
    STATE_IDLE = 0,
    STATE_RUNNING,
    STATE_FAULT,
    MAX_STATE
} MotorState;

typedef enum {
    SIG_START = 0,
    SIG_TIMEOUT,
    SIG_ERR_OVERHEAT,
    SIG_RESET
} MotorSignal;

void ao_dispatch(ActiveObject *me, Event const *e) {
    switch (me->state) {
        case STATE_IDLE:
            if (e->sig == SIG_START && is_ready()) {   /* event + guard */
                start_motor();                         /* action (non-blocking) */
                me->state = STATE_RUNNING;             /* transition */
            }
            break;

        case STATE_RUNNING:
            if (e->sig == SIG_TIMEOUT) {
                stop_motor();
                log_done();
                me->state = STATE_IDLE;
            } else if (e->sig == SIG_ERR_OVERHEAT) {
                enter_safe_state();
                me->state = STATE_FAULT;
            }
            break;

        case STATE_FAULT:
            if (e->sig == SIG_RESET && temp_ok()) {
                stop_motor();
                me->state = STATE_IDLE;
            }
            break;

        default:
            ASSERT(0);  /* impossible state -> contract violation */
            break;
    }
}
```

⟹ **Event** (what happened) + **FSM** (how to react based on current state) + **Active Object** (isolated thread & queue) = predictable, lock-free embedded software architecture.

## Design by Contract (DbC)
  In embedded C/C++ systems, runtime overhead must stay low and bugs must be exposed immediately rather than silently corrupting state. **Design by Contract** makes assumptions between caller and callee explicit using lightweight assertions(`ASSERT`).

- **Precondition:** condition that must be true *before* a function or handler executes(e.g. `e != NULL`, queue handle is valid).
- **Postcondition:** condition guaranteed to be true *after* execution finishes(e.g. event was successfully enqueued without overflow).
- **Invariant:** condition that must *always* hold true for an object between RTC steps(e.g. `me->state < MAX_STATE`).

```c
void ao_post(ActiveObject *target, Event const *e) {
    ASSERT(target != NULL);            /* precondition: valid receiver */
    ASSERT(e != NULL);                 /* precondition: valid event */

    bool ok = queue_try_send(target->queue, e);
    ASSERT(ok == true);                /* postcondition: queue must not overflow */
}

void ao_dispatch(ActiveObject *me, Event const *e) {
    ASSERT(me != NULL && e != NULL);   /* precondition */
    ASSERT(me->state < MAX_STATE);     /* invariant before step */
    /* ... FSM switch-case ... */
    ASSERT(me->state < MAX_STATE);     /* invariant after step */
}
```

> **rule:** DbC assertions (`ASSERT`) are for catching **software bugs** (broken internal contracts) during development and testing—or triggering a fail-safe shutdown/reset in production. They are **not** for handling normal runtime errors.

## Error vs Exception
  A common source of confusion in event-driven design is mixing up **Errors** and **Exceptions**. Knowing which one you are dealing with determines whether you handle it in your **FSM** or catch it with **Design by Contract**.

| Aspect | Error (Expected Condition) | Exception / Fault (Bug) |
| :--- | :--- | :--- |
| **Origin** | External world or normal operational failures (e.g. sensor timeout, bus disconnect, overheat, invalid user input) | Internal logic flaw or violated contract (e.g. `NULL` pointer, event queue overflow, out-of-range state enum) |
| **Expected?** | Yes — part of system requirements | No — indicates a defect in code or sizing |
| **Recoverable?** | Yes — system should handle and recover gracefully | No — normal logic cannot safely continue |
| **How to handle** | Model as an **Event** (e.g. `SIG_ERR_OVERHEAT`) and transition cleanly in the **FSM** | Catch immediately via **DbC (`ASSERT`)**, log fault, and transition to safe state / watchdog reset |

> **Ex:**  
> - Temperature sensor reports `110°C` ⟹ **Error** (expected physical event): post `SIG_ERR_OVERHEAT` to `AO_Controller`, FSM transitions to `STATE_FAULT` and shuts down motor safely.  
> - `ao_dispatch` receives `e == NULL` or `queue_try_send` overflows because queue size was misconfigured ⟹ **Exception / Bug**: `ASSERT` fires immediately so the defect is caught instead of silently dropping events.

⟹ Never silently swallow a contract violation, and never use `ASSERT` for expected external errors.
