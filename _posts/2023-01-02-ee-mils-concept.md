---
layout: post
title: Multiple Independent Levels of Security/Safety Architecture
date: 2022-12-22 00:00:00
categories: [Automotive, Architecture]
tags: [architecture, mils, functional-safety, autosar, embedded]
last_modified_at: 2026-11-15
---

> Mixed-criticality safety and security architecture for consolidated automotive E&E systems.

## I. Background: Automotive E&E Consolidation
  Modern automotive E&E architecture is driven by automated driving, Car2X communication, and dynamic deployment of customer applications. Instead of dozens of single-function ECUs, functionality is consolidated into fewer, more powerful ECUs following a **Service-Oriented Architecture (SOA)**.

This trend leads to two main types of ECUs:
- **I/O control units:** close to hardware, e.g. actuators and sensors.
- **Performance or domain control units:** high-compute nodes for data fusion, trajectory computation, intra-vehicle networking, and external communication.

> **Core requirements on domain / HPC ECUs:**  
> - High computing power on heterogeneous hardware (multi-core CPUs, GPUs, HW accelerators)  
> - Fail-operational safety functionality and high assurance  
> - Strong cybersecurity (OTA updates, security by design) while hosting **mixed-criticality** software on the same SoC  

## II. Core Challenges: Resource & Time Sharing
  Running **safety-critical** functions(e.g. ASIL-D actuation/monitoring) alongside **non-safety or untrusted** applications(e.g. QM connectivity, third-party services) on shared heterogeneous hardware introduces two fundamental interference problems:

#### 1. Resource sharing
- **Shared resources:** CPUs, RAM, I/O memory, files, drivers, hardware devices, communication buses.
- **Safety concerns:**
  - Integrity and availability of safety-critical data.
  - Fault isolation (preventing an application error in one component from corrupting another) and fail-safe behavior.
- **Security concerns:**
  - Integrity, availability, and confidentiality.
  - Potential side-channel leaks via shared caches, buses, or memory.
  - Shared resources and OS APIs widen the attack surface.

#### 2. Time sharing
- **Shared timing:** CPU cycles, interrupt latency, and bus/memory access contention when multiple partitions access shared hardware simultaneously.
- **Safety concerns:**
  - Availability, deterministic timing behavior, and meeting hard real-time deadlines.
  - Finding the right balance between time-triggered and event-triggered tasks.
- **Security concerns:**
  - Availability (preventing CPU starvation / Denial-of-Service by a compromised task) and confidentiality.
  - Timing side channels via shared hardware resources.

⟹ **Needed Solution:** strict **spatial isolation** (resources), **temporal isolation** (CPU time), and **controlled communication** across criticality boundaries.

## III. Multiple Independent Levels of Security/Safety (MILS)
  **MILS** is a **high-assurance safety and security architecture** that enables the **coexistence of untrusted and trusted components** on the same hardware platform, based on **verifiable separation mechanisms** and **controlled information flow**.

<figure>
  <img src="/assets/img/blogs/2023_01_02/MILS_concept.svg" alt="MILS concept">
  <figcaption>MILS concept: isolating low-, medium-, and high-criticality partitions with controlled information flow.</figcaption>
</figure>

Instead of relying on a large, monolithic OS kernel to protect everything, MILS delegates isolation to a **Separation Kernel** with a **minimal Trusted Computing Base (TCB)**:
- **Small TCB:** keeps only memory protection, time scheduling, and IPC enforcement in privileged kernel mode so it can be formally verified and certified (e.g. ISO 26262 ASIL-D / Common Criteria EAL).
- **Least privilege:** drivers, network stacks, and OS personalities run inside unprivileged user-space partitions—if a driver or connectivity stack crashes or is compromised, the failure stays trapped inside its partition.

<figure>
  <img src="/assets/img/blogs/2023_01_02/mils_separation_pillars.svg" alt="MILS separation kernel pillars">
  <figcaption>The three MILS isolation mechanisms enforced by a separation kernel over shared hardware.</figcaption>
</figure>

The separation kernel enforces three core mechanisms:
1. **Spatial Separation (Resource Isolation):** Each partition gets strictly bounded physical memory (MMU/MPU), I/O registers, and peripheral ownership. One partition cannot read or overwrite another partition's memory.
2. **Temporal Separation (Time Partitioning):** CPU execution follows a deterministic schedule (e.g. ARINC-653 Major/Minor time frames). Even if a low-criticality partition enters an infinite loop or floods interrupts, high-criticality partitions still receive their guaranteed CPU budget.
3. **Controlled Information Flow (Non-Bypassable IPC):** Partitions are isolated by default (`deny-all`); data exchange is permitted *only* through explicit, statically configured IPC ports/channels verified against the system safety and security policy.

| Challenge | Monolithic OS Risk | MILS Separation Kernel Mechanism |
| :--- | :--- | :--- |
| **Resource sharing** | Buggy driver or compromised app corrupts shared kernel/memory | **Spatial separation** via MMU/MPU + dedicated device assignment |
| **Time sharing** | Starvation, unbounded interrupt latency, priority inversion across apps | **Temporal separation** via fixed cyclic CPU time slots |
| **Cross-component interaction** | Implicit shared state and wide kernel API attack surface | **Controlled information flow** through explicit, non-bypassable IPC ports |

## IV. Bridging MILS with Adaptive AUTOSAR & PikeOS
  Next-generation domain controllers and HPCs often combine **Adaptive AUTOSAR** with a MILS separation kernel (such as **SYSGO PikeOS**).

#### Why Adaptive AUTOSAR?
**Main drivers:**
- Highly automated driving
- Car2X applications
- Vehicle-in-the-cloud integration
- Increased connectivity and OTA updates

**Technical needs:**
- New communication technologies and service-oriented concepts (SOME/IP, DDS, Automotive Ethernet)
- Application separation
- Partial update services (multiple versions of a service supported concurrently)
- Portability and interoperability (POSIX PSE51, C++ applications)
- Safety and security compliance on high-end multi-core CPUs with hardware acceleration

#### Why Adaptive AUTOSAR Alone Is Not Enough for Mixed-Criticality
  Adaptive AUTOSAR provides service flexibility, dynamic service discovery, and C++ POSIX execution over high-performance SoCs, but a full POSIX OS stack has a large code base (large TCB) and is difficult to certify directly for highest safety/security levels alongside untrusted QM workloads.

By hosting Adaptive AUTOSAR on top of a **MILS Separation Kernel (PikeOS)**, the system gets both **dynamic SOA agility** and **hard safety/security partitioning**:

<figure>
  <img src="/assets/img/blogs/2023_01_02/mils_pikeos_adaptive_autosar.svg" alt="MILS architecture with PikeOS and Adaptive AUTOSAR">
  <figcaption>Layered mixed-criticality architecture combining PikeOS separation kernel, user-defined partitions, and Adaptive AUTOSAR.</figcaption>
</figure>

1. **PikeOS (Separation Kernel & System Software):** Runs directly on the heterogeneous SoC hardware, enforcing hard spatial/temporal partitions, virtualization, and controlled IPC across cores.
2. **User-Defined Partition (Safety / Legacy / RTOS):** Dedicated isolated partitions hosting safety-critical Classic AUTOSAR or real-time safety supervisors (e.g. ASIL-C/D) with deterministic access to dedicated CAN/I/O peripherals.
3. **Adaptive Platform (Services):** Runs POSIX PSE51 personality and Adaptive Platform Functional Clusters (`EXEC`, `COM`, `SM`, `PHM`, `UCM`, `IDS`) inside controlled MILS partitions—providing standardized SOA middleware without exposing safety partitions.
4. **Adaptive Application (AA) Containers:** User-level applications run in isolated containers/partitions on top of the Adaptive Platform, enabling **partial OTA updates** and concurrent service versions without interfering with safety-critical or guest partitions.

⟹ **MILS + PikeOS + Adaptive AUTOSAR** = high-compute SOA flexibility and OTA upgradability for automated/connected features, without sacrificing deterministic safety isolation or cybersecurity boundaries.
