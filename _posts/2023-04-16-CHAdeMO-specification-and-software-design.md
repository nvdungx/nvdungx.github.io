---
layout: post
title: CHAdeMO standard and design
date: 2023-04-16 01:40:25
categories: [Automotive, EV Charging]
tags: [ev-charging, chademo, can, autosar, canoe]
last_modified_at: 2026-12-04
---

  CHAdeMO is an association that specify the standards for **DC fast-charging system** which include:  
- **technical design** and requirement for charging components of EV Charging Station(charger and cable assembly) and required operation on the EV side.  
- **protocol** between EV Charging Station(Electrical Vehicle Supply Equipment - EVSE) and EV.  
- **bi-directional charging** function vehicle-to-grid/vehicle-grid-integration (V2G/VGI).  
all of them is specified in 1 specification with additional guideline on bidirectional V2L/V2H.  

Timeline of CHAdeMO protocol standards:
- 0.9: Most CHAdeMO chargers deployed worldwide work according to the 0.9 protocol.
- 1.0: The vehicle protection, compatibility and reliability enhanced.
- 1.1: Dynamic change of the current during charging enabled, emergency stop button made optional and a smaller cable diameters for V2H included.
- 1.2: Allowing for 200kW, with protection against over-temperature; overload/short-circuit current protection and coordination.
- 2.0: High power charging (up to 400kW), enabling large commercial vehicles, compatible with plug-and-charge functionality.
- 3.0: Ultra-high-power charging enabling over 500kW of power and using the next-gen plug ‘ChaoJi’

The latest CHAdeMO Protocol (3.0) allows for up to 900kW of charging (600A x 1.5kV).  
With the new edition of CHAdeMO, it shall be in co-development with China Electricity Council (CEC) GB/T 27930 standard to create a new High Power charging standard ChaoJi.  
Further information can be collected in their site [chademo.com](https://www.chademo.com)  

## I. Specification

  CHAdeMO technical specification is divided into 3 parts:  
*Part1. Standard - essential design requirements, and basic functionalities for DC quick charging such as*:  
- structural(mechanical component and hardware circuitry), and performance of charging assembly.
- monitoring, diagnostic and protection functions against thermal and electrical hazards.
- communication interface: CAN and additional IO control signal lines.
- charging control operations.

*Part2. Extended: extend functionalities, without undermining the standard function define in Part1*  
- dynamic charging control, high current, high voltage

*Part3. Compatibility: specify protocol compatibility between Charger and Vehicle during charging control operation. In addition it also specify the handling of compatibility between different manufacturer's specific functions.*  

## II. Charging System
<figure>
  <img src="/assets/img/blogs/2023_04_16/CHAdeMO_connector.svg" alt="CHAdeMO physical interface" width="400" height="400">
  <figcaption>CHAdeMO physical interface</figcaption>
</figure>
> DC+/DC-: DC power supplied power  
> FG (PE): Ground reference for control lines  
> SS1/SS2: Charge sequence signal start/stop charging  
> N/C: Reserved, not connected.  
> DCP: Charging enable vehicle grants EVSE permission to connect power  
> PP: Connector proximity detection charge interlock, disables drivetrain while connected  
> C-H/C-L: CAN bus communication with vehicle bus to establish operational parameters  

  Simplified CHAdeMO DC charging assembly components:  
![CHAdeMO charging](/assets/img/blogs/2023_04_16/CHAdeMO.png)

#### Hardware Control Lines + CAN Bus Co-Design
  Unlike GB/T 27930 (which uses CAN plus analog `CC1/CC2` only for plug detection), CHAdeMO relies on **both hardwired sequence/interlock lines and cyclic CAN communication** working together. Both Charger and Vehicle monitor and control the charging session:
<figure>
  <img src="/assets/img/blogs/2022_10_03/CHAdeMO-Sequence-Circuit.jpg" alt="CHAdeMO sequence circuit">
  <figcaption>CHAdeMO hardwired control sequence circuit (pins ①–⑩) and CAN bus interface.</figcaption>
</figure>

- **4 hardwired discrete control signals (`12V` optocoupler-isolated):**
  1. **`PP` (Pin ⑦ — Connector proximity):** powered by vehicle ignition `12V` (`h`); immediately locks out drivetrain while plug is inserted.
  2. **`SS1` (Pin ② — Charge sequence signal 1, Charger switch `d1`):** Charger closes `d1` to start the charging handshake and power the `DCFC` contactor coil supply path.
  3. **`DCP` (Pin ④ — Vehicle charge permission, Vehicle switch `k`):** Vehicle closes `k` (`j` optocoupler on Charger) to grant permission for EVSE insulation test and power output; opening `k` immediately aborts charging in hardware.
  4. **`SS2` (Pin ⑩ — Charge sequence signal 2, Charger switch `d2`):** Charger closes `d2` *only after* connector lock and insulation test pass, completing the circuit so Vehicle can safely close its `DCFC` contactors.

- **CAN Bus (`CAN 2.0A`, 11-bit standard ID, `500 kbps`, `Intel` little-endian, `100 ms` cycle; field layouts from `Chademo.dbc` & `vCanCcCdm`):**

| CAN ID | Sender | Cycle | Key Signals |
| :--- | :--- | :--- | :--- |
| **`0x100`** | EV (BMS) | `100 ms` | Min current, Min/Max battery voltage (`0..600V`), charged rate constant (`100%` in `>=0x02`, or `0.1 kWh` capacity in `0x01`) |
| **`0x101`** | EV (BMS) | `100 ms` | Max charging time (`10s` / `1min`), estimated charging time, total battery capacity (`0.1 kWh/bit`) |
| **`0x102`** | EV (BMS) | `100 ms` | `CHAdeMOProtocolNumber`, target battery voltage, **target charging current (`0..200A`/`255A`)**, `SoC`, `FaultFlag` (B4: OV, UV, I-dev, high temp, V-dev), `StatusFlag` (B5: `ChargingEnabled`, `ShiftPos`, `SysError`, `VehicleStatus`, `NormalStop`, `LatchStatus`) |
| **`0x108`** | EVSE (Charger) | `100 ms` | Welding detection identifier (B0), available max output voltage & current, threshold voltage, `ChargerID` (B7, `v3.0` `0xA8`) |
| **`0x109`** | EVSE (Charger) | `100 ms` | `CHAdeMOProtocolNumber`, **present output voltage & current**, `StateFaultFlag` (B5: `ChargerStatus`, `ChargerError`, `EnergizingState`, `BatteryIncompat`, `SysError`, `StopControl`, plus `v3.0` insulation/welding completion bits), remaining time |

> **Extended & Bidirectional frames (Part 2 / V2H):** CHAdeMO `1.1+` adds `0x110` / `0x118` for Dynamic Control & High Current/Voltage (`0..1023 A`, `0..1200 V`), while V2H bidirectional discharging uses `0x200` / `0x208` (`MaximumDischargeCurrent` / `PresentDischargeCurrent`).

#### Protocol Version Negotiation & 9-State Progression (`State A`–`State I`)
  Protocol versions are encoded in `CHAdeMOProtocolNumber`: **`0x01`** (`0.9`/`0.9.1`), **`0x02`** (`1.0`–`1.2`), **`0x03`** (`2.0`), and **`0xA8`** (`3.0 / ChaoJi`). During handshake, the EV compares the Charger's `0x109` version and **downgrades** to the lower common version (e.g. adapting `0x100` B6 and `0x102` B6 semantics for `0x01`). Note a major startup shift in **`3.0` (`0xA8`)**: in `< 3.0` the EV transmits `0x100–0x102` immediately after `d1` closes, whereas in `3.0` the **Charger transmits `0x108/0x109` first** (EV waits up to an initial timeout—`8000 ms` default in `vCanCcCdm` BSWMD config—before starting TX) and discrete `d1/d2/k` wires are replaced by `CC1`/`CC2` resistor ladders (with optional backward-compatibility adapters).

The full charging lifecycle maps cleanly onto **9 specification states (`State A`–`State I`)**:
1. **`State A`–`C` (Idle, Connection & Info Exchange):** `PP` (`⑦`) locks drivetrain; Charger closes `d1` (`②`); both sides exchange `0x100–0x102` and `0x108–0x109` at `100 ms`.
2. **`State D` (Permission & Insulation Test):** Vehicle closes `k` (`④`) and sets `ChargingEnabled = 1`; Charger locks connector, tests HV insulation (applying `1 A` min test current in CANoe `EVSEsimDO`), discharges line, and closes `d2` (`⑩`).
3. **`State E` (Charging Loop):** Vehicle closes `DCFC` contactors (after `1000 ms` `VehicleStatus` prep window, or `3000 ms` in `0.9`) and ramps target current (`0x102`); Charger regulates output (e.g. `50 V / 100 ms` & `2 A / 100 ms` up-ramp, `20 A / 100 ms` down-ramp). Once `d2` closes with `VehicleStatus == 0` and `PresentOutputVoltage >= 50 V`, the EVSE triggers a `500 ms` ground-fault detection interruption window before re-enabling isolation monitoring.
4. **`State F`–`I` (Stop, Welding Check & Voltage Check):** Target current drops to `0 A` (`<= 5 A` cut-off), Vehicle opens `k`, Charger opens `d1/d2` (`State F`), performs **Welding Detection** (`0x108` B0 / `0x109` `WeldingCheckStatus` in `State G`), verifies bus `< 10 V` (`State H`), and unlocks connector (`State I`).

<figure>
  <img src="/assets/img/blogs/2023_04_16/chademo_sequence_fsm.svg" alt="CHAdeMO State A to State I hardware and CAN sequence">
  <figcaption>Synchronized CHAdeMO States A–I across discrete I/O and 100 ms CAN frames.</figcaption>
</figure>

> **Safety cross-check rule:** Discrete pin states (`SS1`, `SS2`, `DCP`, `PP`) and CAN status flags (`0x102` / `0x109`) must agree at every step. Any inconsistency (e.g. `DCP` opened while CAN `Charge Enable = 1`, or missing `100 ms` CAN frames beyond tolerance) must immediately abort power transfer and open `d1`/`d2`/`k`.

## III. Software Architecture Design
### III.1 OSI Layered model
  Because CHAdeMO uses fixed `8-byte` `100 ms` cyclic CAN 2.0A frames paired with hardwired `12V` interlock lines, its communication stack is intentionally lightweight compared to GB/T 27930 (`PduR` + `J1939Tp`) or ISO 15118 (`TCP/IP` + `TLS` + `EXI` over HomePlug Green PHY). In AUTOSAR Classic (e.g. Vector `vCanCcCdm`), the CHAdeMO **Complex Driver (`CDD`) sits directly on top of `CanIf`**—bypassing `Com` and `PduR` completely:

| OSI Layer | CHAdeMO Implementation |
| :--- | :--- |
| **L7 Application** | `State A–I` charging FSM (`Standby → Handshake → Insulation → Charge → Weld/Stop`), current ramp & V2H control |
| **L6 / L5 Presentation & Session** | Fixed 8-byte `Intel` little-endian layout, version negotiation (`0x01`/`0x02`/`0x03`/`0xA8`), pin-vs-CAN cross-check, `9–11 msg/s` RX watchdog |
| **L4 / L3 Transport & Network** | **Bypassed** — every PDU fits in a single `8-byte` CAN frame; AUTOSAR `CDD` calls `CanIf_Transmit()` directly |
| **L2 Data Link** | `CanIf` + CAN 2.0A (11-bit IDs `0x100–0x102`, `0x108–0x109`), `100 ms` cyclic scheduling |
| **L1 Physical** | `500 kbps` CAN bus (`C-H`/`C-L`) + `12V` discrete control lines (`PP ⑦`, `SS1 ②`, `DCP ④`, `SS2 ⑩`) + DC power lines (`DC+/DC-`) |

<figure>
  <img src="/assets/img/blogs/2023_04_16/chademo_sw_architecture.svg" alt="CHAdeMO OSI layered software architecture with AUTOSAR CDD split">
  <figcaption>CHAdeMO OSI layer mapping and Charger vs. Vehicle (BMS SWC + vCanCcCdm CDD) architecture.</figcaption>
</figure>

### III.2 Charger side
  On the Charging Station (**EVSE / SECC**), the application software acts as the **safety gatekeeper** (connector lock, insulation test, output regulation, welding check) while tracking the EV's current demand:
1. **`HW_IO_Driver`:** Controls relay switches `d1` (`SS1 ②`) and `d2` (`SS2 ⑩`), drives the mechanical connector lock actuator, and reads `DCP ④` (or `CC1`/`CC2` in `v3.0`).
2. **`CAN_Com_Handler (EVSE)`:**
   - Transmits `0x108` and `0x109` strictly every `100 ms` once `d1` closes (or immediately at startup in `v3.0`).
   - Receives `0x100`, `0x101`, `0x102` and supervises arrival intervals (`9–11 msg/s`, abort on `1 s` loss).
3. **`Safety_&_Insulation_Monitor`:**
   - Verifies EV target/max voltage (`0x100`/`0x102`) lies within EVSE capability (`0x108`).
   - Locks connector and performs **HV insulation test** (`1 A` min test current) before closing `d2` (`⑩`); suspends ground-fault monitoring for `500 ms` once `d2 == 1`, `VehicleStatus == 0`, and `PresentOutputVoltage >= 50 V`.
   - Continuously supervises over-voltage, over-current, ground fault, cable over-temperature (`v1.2+`), `DCP ④` drop-out, and **post-charge welding detection** (`State G` via `0x108` B0).
4. **`Charger_ChargeControl_FSM`:** Drives `State A–I` transitions (`STANDBY → HANDSHAKE → INSULATION_TEST → CHARGING → STOP / WELD_CHECK → UNLOCK`).

### III.3 Vehicle side
  In production AUTOSAR BMS design (as implemented in **`vCanCcCdm`**), the Vehicle side intentionally **splits communication from charging control**:
- **Communication CDD (`vCanCcCdm`):** runs on a **`10 ms` `MainFunction`** directly over `CanIf`:
  - **Staggered `100 ms` TX:** sends `0x100`, `0x101`, `0x102` sequentially on successive `10 ms` ticks after each `TxConfirmation` (once `ComM` confirms `COMM_FULL_COMMUNICATION`).
  - **Strict RX Watchdog:** checks every `100 ms` and `1 s` that `0x108`/`0x109` arrive at **`9–11 msg/s`** (`MESSAGES_APERIODIC` if outside bounds) and latches **`RECEPTION_STOPPED`** after **`1 s`** without reception. The SWC–CDD interface exposes `CanCHAdeMO_Update*`/`CanCHAdeMO_Get*` service APIs, 1 initial-values callout (`CanCHAdeMO_GetInitialValues`), and 8 notification callbacks (`CanCHAdeMO_NoDataReception`, `CanCHAdeMO_H108WeldingDetected`, `CanCHAdeMO_H109StatusFaultFlags`, etc.).
  - **Explicitly excluded from CDD:** discrete connector pin I/O (`PP`, `SS1`, `DCP`, `SS2`) and the `State A–I` state machine are **not** inside `vCanCcCdm`—they belong to the BMS Application SWC!
- **BMS Application SWC (`Vehicle_ChargeControl_FSM` & Hardware I/O):**
  1. **`HW_IO_&_Contactor_Ctrl`:** reads `PP ⑦` (`h`, traction inhibit), `SS1 ②` (`f`), and `SS2 ⑩` (`g`); drives `DCP ④` (`k`) and HV `DCFC` contactors (whose coils are physically gated by `d1`/`d2`).
  2. **`BMS_Target_Calculator`:** updates `CanCHAdeMO_UpdateChargingCurrentRequest()` from cell limits clamped to `min(BMS_Max_I, AvailableOutputCurrent)`, keeping `0 A` until `DCFC` closes and ramping down before opening `k (④)`.
  3. **Plausibility Cross-Check:** ensures discrete pin states and CAN flags stay consistent every `10 ms`:

```c
void EvChademo_SafetyCrossCheck_10ms(Chademo_EvCtx *ctx)
{
    boolean pin_pp  = IoHwAb_ReadPin_PP();    /* Pin 7: Proximity */
    boolean pin_ss1 = IoHwAb_ReadPin_SS1();   /* Pin 2: Charger d1 */
    boolean pin_ss2 = IoHwAb_ReadPin_SS2();   /* Pin 10: Charger d2 */

    /* 1. Drivetrain interlock while plug connected */
    if (pin_pp == TRUE) {
        Vcu_SetTractionInhibit(TRUE);
    }

    /* 2. Plausibility check during active charging (State E) */
    if (ctx->state == CHADEMO_STATE_E_CHARGING) {
        CanCHAdeMO_FlagType charger_status = FALSE;
        CanCHAdeMO_ReveiveStatusType rx_sts = CanCHAdeMO_GetChargerStatusFlag(&charger_status);
        boolean can_ok = (rx_sts == CanCHAdeMO_RUNNING) && (charger_status == TRUE);

        /* Both discrete lines (SS1, SS2) and 100ms CAN watchdog must remain valid */
        if ((pin_pp == FALSE) || (pin_ss1 == FALSE) ||
            (pin_ss2 == FALSE) || (can_ok == FALSE)) {
            IoHwAb_SetPin_DCP(FALSE);                 /* open switch k (Pin 4) immediately */
            CanCHAdeMO_UpdateChargingCurrentRequest(0u);
            CanCHAdeMO_UpdateVehicleChargingEnabledFlag(FALSE);
            ctx->state = CHADEMO_STATE_F_EMERGENCY_STOP;
        }
    }
}
```

## IV. CANoe Simulation & HIL Test Setup
  Vector's CANoe CHAdeMO test environment demonstrates how both SIL and HIL verification are structured across three configurations (`CHAdeMOBasicEV.cfg`, `CHAdeMOBasicEVSE.cfg`, and `CHAdeMOBasicDO.cfg`):
- **Single-ECU vs. End-to-End Dual-Bus Setup:**
  - `CHAdeMOBasicEV` / `EVSE` isolate one side on `CAN1` (`500 kbps`) to test a real DUT; `CHAdeMOBasicDO` runs both `EVsimDO.can` (`CAN1`) and `EVSEsimDO.can` (`CAN2`) bridged by **`Gateway.can`** (forwarding CAN frames) and **`Monitor.can`** (bridging virtual wire sysvars `CP`, `CP2`, `CP3`, `CS`, `CC1`, `CC2`).
- **Discrete Pin & ChaoJi Resistor HIL (`VT2816` + `VT2004`):**
  - In pure software simulation (`isSimulated()`), `EVsimDO.can` and `EVSEsimDO.can` model pin settling with a `50 ms` `cHardwareDelay` timer; in HIL mode, `CHAdeMO_HW_Interface_EV.can` / `CHAdeMO_HW_Interface_EVSE.can` drive VT System relays immediately (`d1`, `d2`, `k` on `VT2004`, plus `S0`/`S1`/`S2`/`Sv` resistor ladders on `VT2004_ChaoJi`) and read `VT2816` `AvgVoltage`.
- **Fault Injection & Protocol Coverage:**
  - Panels (`Panel_EV.xvp`, `Panel_EVSE.xvp`, `Panel_Protocol.xvp`) monitor `State A`–`State I`, test **`0.9`–`3.0` + `Dynamic` + `V2H Discharge` (`0x200`/`0x208`)**, and inject faults via `ID102`/`ID109` error bits (`ChargingSystemError`, `ChargerError`, `BatteryVoltageDeviationError`, `ConnectorLatchStatus`).

⟹ CHAdeMO's reliability comes from **defense in depth**: **deterministic `100 ms` (`9–11 Hz`) CAN supervision** inside a lightweight `CanIf`-level driver paired with **hardwired discrete interlocks (`PP`, `SS1`, `DCP`, `SS2`)** and a strict `State A–I` cross-check in the application layer.