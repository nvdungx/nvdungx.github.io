---
layout: post
title: Develop an AUTOSAR MCAL module - CAN Driver
date: 2024-04-14 08:09:23
categories: [Automotive, AUTOSAR]
tags: [autosar, mcal, can, embedded]
last_modified_at: 2026-11-15
---

> NOTE: this follow AUTOSAR Classic R22-11 release

  `Where` to start and `how` to `develop AUTOSAR MCAL modules` in general and the CAN driver to be specific.
1. Read the target `MCU technical user manual`: understand the module hardware design first
    - How many CAN controllers included in the CAN hardware module
    - General CAN hardware module and controllers configuration (type of CAN(Flexible Data Rate, Time Trigger, protocol version), baudrate, operating state, error management)
    - Tx buffer, Rx buffer, filter rule
    - DMA, interrupt configuration
    - Hardware module register structures
    - Safety related feature: module configuration protection, access, self-test, buffer RAM ECC
    - Specific hardware pre-requisite for module operations (system cfg to enable module, clock source, port config, memory)
2. Read the `AUTOSAR standard specification`: SWS, SRS of the MCAL module
    - CAN driver functionalities can be breakdown into: configuration(general module/controller setup, baudrate, filter rules, tx/rx FIFOs), mode/interrupt control, transmit/receive operation, error handling.
    - map the AUTOSAR standard functions to available/supported MCU CAN hardware driver functions or vice versa (.e.g AUTOSAR specify CAN Controller has 4 states(UNINIT, START, STOP, SLEEP) but some CAN hardware controller might only support NORMAL/SLEEP then it's up to developer to design/map the hardware state to software/AUTOSAR required states)
    - create driver functionalities design concept (.e.g group of APIs that implement a specific function, module's data structures, etc.).
3. Start `design and implementation`
    - Platform, compiler & standard abstraction, general type, stub(ECU Abstraction Interface layer) source and header define <- BSWGeneral specification
    - **Static code**: module primary header, source file, type & IO hardware definition header <- AUTOSAR_SWS_CANDriver, AUTOSAR_SWS_BSWGeneral
    - **Generated configuration code/template**: precompile, link-time, post-build <- base on Chapter "Configuration specification"  

> **Good practices to start:**  
> List out all AUTOSAR SWS description into a excel file then map those SWS description items in `specific category`(e.g. initialization, mode management and other module functions) and related `module APIs`(e.g. \<Module\>_Init, \<Module\>_MainFunction), where the SWS description is allocated to. This will help you have a overview of the modules and general approach and status of development since the AUTOSAR SWS spec requirements that related to a function maybe scatter in different sections.  
>  
> When start the implementation, start with the configuration structure definition of the module, follow the Chapter "Configuration specification" try to remap the AUTOSAR meta model block into C structure type definition(link-time and post-build parameters) and macro(pre-compiled parameters).  
>  
>  NOTE: not all AUTOSAR defined parameters must be used, depend on available hardware module functions you can use AUTOSAR defined parameters or define your own vendor specific parameters.

When doing the development of an AUTOSAR MCAL module, we need to adhere to following AUTOSAR classic document  

| Type        | Document                                                                 | Description                                                                                                                                                                                                                                                                                                                                         |
| ----------- | ------------------------------------------------------------------------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Common      | AUTOSAR_CP_SWS_BSWGeneral                                                | Most important general document. It define common rules for all BSW modules, including MCAL: coding style, error handling (development/runtime/production errors), API parameter checking, version info, file structure, MemMap usage, interrupt handling, hardware register access rules, "write-once" register handling, MISRA compliance, etc. " |
| Common      | AUTOSAR_CP_SWS_MemoryMapping                                             | Define the concept of memory mapping and allocation for module;s code and data                                                                                                                                                                                                                                                                      |
| Common      | AUTOSAR_CP_SWS_PlatformTypes, AUTOSAR_CP_StandardTypes                   | Define the generic platform abstraction                                                                                                                                                                                                                                                                                                             |
| Methodology | AUTOSAR_CP_TR_Methodology, AUTOSAR_CP_TPS_ECUConfiguration               | Concept about develop AUTOSAR classic module and its integration                                                                                                                                                                                                                                                                                    |
| Specific    | AUTOSAR_CP_SWS_\[CAN, Eth, etc..\]                                       | Module specific software specification definition - primary input for each MCAL development                                                                                                                                                                                                                                                         |
| General     | AUTOSAR_CP_SWS_DefaultErrorTracer, AUTOSAR_CP_SWS_DiagnosticEventManager | MCAL module might has interface call to DET and DEM, which we can refer information in these two spec                                                                                                                                                                                                                                               |
| General     | AUTOSAR_CP_RS_\[\]                                                       | For each SWS specification above, AUTOSAR classic also have a RS(requirement specification), which defines high-level requirements input of SWS                                                                                                                                                                                                     |

> NOTE: MCAL CAN module is in COM stack, so it also use some data type defined in AUTOSAR_CP_SWS_CommunicationStackTypes.

## I. Create skeleton file structure
For a module, to keep it clear and maintainable, primary files that should be available as below:  

- Can.h, Can.c: create public CAN module APIs base on AUTOSAR_SWS_CANDriver chapter "8.3 Function definitions".
```c
FUNC(void, CAN_CODE_SLOW) Can_Init(P2CONST(Can_ConfigType, AUTOMATIC, CAN_APPL_DATA) Config);

/*
 *  Service Name...... : Can_Init
 *  Service ID      .. : 0x00
 *  Sync/Async........ : Synchronous
 *  Reentrancy........ : Non Reentrant
 *  Parameters (IN)... : Config
 *  Parameters (INOUT) : None
 *  Parameters (OUT).. : None
 *  Return Value...... : None
 *  Register usage     :
 *  Global variable    :
 *  Description....... : This function initializes the module.
 */
/* [SWS_Can_00223] */
FUNC(void, CAN_CODE_SLOW) Can_Init (P2CONST(Can_ConfigType, AUTOMATIC, CAN_APPL_DATA) Config)
{
    // TBD: this should be follow and implemented later according to AUTOSAR SWS definition and specific information in MCU hardware technical user manual.
}
```

- Can_Types.h: implement AUTOSAR specific type definition from chapter "8.2 Type definitions".
```c
typedef enum CanHandleType_ETag
{
  CAN_OBJ_BASIC,
  CAN_OBJ_FULL
} CanHandleType;

typedef enum CanIdType_ETag
{
  CAN_ID_STANDARD,
  CAN_ID_EXTENDED,
  CAN_ID_MIXED
} CanIdType;
```

- Can_IOCommon.h: define structure corresponding to register information available in MCU hardware technical user manual. These structure later shall be mapped to corresponding hardware address, and used to access/control to hardware module.
```c
/* Master Control and Status registers */
typedef struct Can_CtrlSts_STag
{
  /* Master control register */
  union
  {
    __rw uint32 val;
    struct
    {
      /* Initialization request */
      __rw uint32 INRQ : 1;
      /* Sleep mode request */
      __rw uint32 SLEEP : 1;
      /* Transmit FIFO priority */
      __rw uint32 TXFP : 1;
      /* Receive FIFO locked mode */
      __rw uint32 RFLM : 1;
      /*  No automatic retransmission */
      __rw uint32 NART : 1;
      /* Automatic wakeup mode */
      __rw uint32 AWUM : 1;
      /* Automatic bus-off management */
      __rw uint32 ABOM : 1;
      /* Time triggered communication mode */
      __rw uint32 TTCM : 1;
      __res uint32 Reserved : 7;
      /* bxCAN software master reset */
      __rs uint32 RESET : 1;
      /* Debug freeze */
      __rw uint32 DBF : 1;
    };
  } ulMCReg;

  /* Master status register */
  union
  {
    __rw uint32 val;
    struct
    {
      /* Initialization acknowledge */
      __r uint32 INAK : 1;
      /* Sleep acknowledge */
      __r uint32 SLAK : 1;
      /* Error interrupt */
      __rc_w1 uint32 ERRI : 1;
      /* Wakeup interrupt */
      __rc_w1 uint32 WKUI : 1;
      /*  Sleep acknowledge interrupt*/
      __rc_w1 uint32 SLAKI : 1;
      __res uint32 Reserved : 3;
      /* Transmit mode */
      __r uint32 TXM : 1;
      /* Receive mode */
      __r uint32 RXM : 1;
      /* Last sample point */
      __r uint32 SAMP : 1;
      /* CAN Rx signal */
      __r uint32 RX : 1;
    };
  } ulMSReg;
} Can_CtrlSts

#define CAN1_BASEADDR 0x40006400UL
#define CAN1_CtrlSts ((volatile Can_CtrlSts *)(CAN1_BASEADDR + 0UL))
```

- Implement required stub header and source of chapter "8.1 Imported types", "8.6 Expected Interfaces", to help build and test the MCAL module.

> NOTE: these kind of macro `FUNC(void, CAN_CODE_SLOW)`, `P2CONST(Can_ConfigType, AUTOMATIC, CAN_APPL_DATA)` are for compiler abstraction, which is deprecated from AUTOSAR R21. We don't have to follow these syntax anymore.

## II. Module configuration
#### II.1 AUTOSAR configuration concept
The module parameter's **configuration classes**(i.e. at which stage configuration can be applied) are categorized as below:  
- **pre-compile time(1)**: parameter value are selected before compiling and will be effective after compilation time (i.e. any parameter change need re-compilation of module that use the parameter)  
`⟹ approach`: The **preferred and most common** approach is to generate a configuration **header file** (`<Module>_Cfg.h`) containing macros and constant definitions. The module’s core source code is then compiled together with this header (strong compiler optimizations possible).  
An alternative (less common, more complex) is to generate complete configuration-specific source code for the module.  

![alt](/assets/img/blogs/2024_04_16/MCAL_pre-compile_time_params.png)   
> Example use-cases where pre-compile time configuration can be adopted are:
> * Feature enablement.
> * Enable the macro for the development error tracing of the software modules.
> * Number of channels, buffers, or hardware objects in drivers

- **link time(2)**: object code of the BSW module receives parts of its configuration from another object code file, parameter values will be made available to the other modules during the linking process.  
`⟹ approach`: configuration generator produces a separate source/header file(`<Module>_Lcfg.c / <Module>_Lcfg.h`) containing the parameter values. These file is then compiled and linked together with the module’s static object code.  
![alt](/assets/img/blogs/2024_04_16/MCAL_link_time_params.png)  
> Example use-cases where Link time configuration can be adopted are:
> * Initial value and invalid value of signal
> * Unique channel identifier configured for the respective instance of the Network Management.
> * Logical handle of CAN network.
> * Identifier and type of Hardware Reception Handle and Hardware Transmission 

- **post-build time(3)**: Parameters that can be changed or selected **after** the software has been built into an executable. This is done either by downloading a separate configuration file to the ECU or by having multiple configuration sets compiled into the binary (post-build variants).  
`⟹ approach`: The configuration generator produces source and header files(`<Module>_PBCfg.c / <Module>_PBCfg.h`) that can be built separately or as multiple selectable sets linked into the executable. This provides high flexibility but introduces overhead in memory usage, runtime selection logic, and sometimes in module implementation.  
![alt](/assets/img/blogs/2024_04_16/MCAL_post-build_time_params.png)  
> Example use-cases where post-build time configuration can be adopted are:  
> * Identifiers of the CAN frames
> * CAN driver baudrate and propagation delay
> * COM transmission mode, transmission mode time offset and time period
> * Enabling/disabling signal transmission

| Configuration Class | Binding Time           | Flexibility | Code Size / Performance | Re-compilation Needed? | Typical Use Cases                              |
| ------------------- | ---------------------- | ----------- | ----------------------- | ---------------------- | ---------------------------------------------- |
| Pre-compile         | Before compilation     | Low         | Best (optimizations)    | Yes                    | Feature on/off, number of channels, DET enable |
| Link-time           | During linking         | Medium      | Good                    | No (only re-link)      | Symbolic names, unique IDs,  initial values    |
| Post-build          | After build (download) | High        | Some overhead           | No                     | CAN frame IDs, baudrate, COM timing            |

⟹ For **module level**, a combination of "pre-compile" and "link-time" is usually employed.  
<hr/>

The configuration uses containers and parameters. Containers are used to group corresponding parameters. Parameters hold the relevant values that configure the module. They are defined as follow in AUTOSAR specification:  
<figure>
  <img src="/assets/img/blogs/2024_04_16/MCAL_example_parameter.png" alt="Parameter">
  <figcaption>Common configuration attributes</figcaption>
</figure>

- `Multiplicity`: Number of occurrences of containers, parameters and references in the Module configuration. With the two attributes lowerMultiplicity and upperMultiplicity the minimum and maximum occurrence of the configuration element is specified.  
- `Type`: self-explanatory, could be boolean, integer, float, enum  
- `Range`: self-explanatory, value range of the parameter  
- `Default value`: default value of the parameter  
- `Post-Build Variant Multiplicity`(true/false): Indicates if a container, a parameter or a reference may have different `number of instances` in different `post-build variants`  
- `Post-Build Variant Value`(true/false): Indicates if a parameter or a reference may have different `value` in different `post-build variants`
- `Multiplicity Configuration Class`: Indicates that number of instance of this parameter/container(of the configuration classes) differ in the `configuration variant`, which is stated in this attributes(VariantPreCompile, VariantLinkTime, VariantPostBuild)  
- `Value Configuration Class`: Indicates that this parameter(of the configuration classes) has different value in the configuration variant, which is stated in this attributes.  
- `scope`: parameter might be shared with other module(ECU) or only applicable within the module(local).  

> NOTE: Post-build variants → Multiple alternative configuration sets of module could be available in one binary.  
> Link-time → One fixed configuration set per built binary.  
> 
> Post-Build Variant Multiplicity and Post-Build Variant Value are only meaningful when the module supports VARIANT-POST-BUILD and has postBuildVariantSupport = true

For above example parameter(CanFdPaddingValue):  
* When Module configured as VARIANT-PRE-COMPILE: the parameter configuration multiplicity and value can be realized in Pre-compile time
* When Module configured as VARIANT-POST-BUILD: 
  * the parameter configuration multiplicity and value can be realized in Post-build time
  * the value of CanFdPaddingValue could be different in different post-build configuration sets (i.e. padding value in configuration set A could be 0xCC and in configuration set B is 0xAA, etc..) <- for this attribute `Post-Build Variant Value`
  * the number of CanFdPaddingValue parameter instance could be different in different post-build configuration sets (i.e. number of this parameter could 0-not exist or 1-exist) <- for this attribute `Post-Build Variant Multiplicity`

Another example:  
- MultiplicityConfigurationClass.PreCompileTime = \[VARIANT-PRE-COMPILE, VARIANT-LINK-TIME\]  
- MultiplicityConfigurationClass.LinkTime = \[--\]
- MultiplicityConfigurationClass.PostBuildTime = \[--\]  
then this parameter configuration multiplicity can be only realized in Pre-compile time regard less of Module configuration variant(pre-compile or link-time)  

> **`configuration variants`**: module could support different type of configuration variant(i.e. overall Module and ECU level configuration shall be realized at which stage. configuration class is at container/parameter level).  
> * `VARIANT-PRE-COMPILE`: BSW Module implementation uses only PreCompileTime(1) configuration parameters (i.e. configuration is fixed at pre-compile time).  
> * `VARIANT-LINK-TIME`: BSW Module implementation may use PreCompileTime and LinkTime(2) configuration parameters (i.e. configuration is provided at pre-compile time or link time).  
> * `VARIANT-POST-BUILD`: BSW Module implementation may use PreCompileTime, LinkTime and PostBuildTime(3) configuration parameters (i.e. configuration can be introduced in every stages).  
> Ref: AUTOSAR_TPS_ECUConfiguration, AUTOSAR_CP_TR_Methodology  

#### II.2 CAN module configuration
Usually each Module SWS shall have a configuration section, where all module AUTOSAR configuration parameters are defined. For CAN Driver, refer to "10 Configuration specification" for all the specified container and parameter definitions  
<figure>
  <img src="/assets/img/blogs/2024_04_16/MCAL_CAN_Configuration.png" alt="CAN configuration">
  <figcaption>CAN Driver configuration</figcaption>
</figure>

1. Define the C type structure base on CAN Driver SWS configuration specification, for the usage in static code implementation and template skeleton.  
> All AUTOSAR module have a generic `<Module>_Init` API as an entry function to initialize the module, which will receive input pointer of module configuration structure root.
2. Identify pre-compile time, link time and post-build time container/parameter configuration and define the corresponding header/source file template (i.e. for code generation tool).  
  - Can_Cfg.h          → Pre-compile macros and constants
  - Can_Lcfg.c / .h    → Link-time configuration data
  - Can_PBcfg.c / .h   → Post-build configuration (if supported)

-> General approach, define the configuration structure and pre-compiled macro follow AUTOSAR parameter first, then create additional parameter which facilitate the usage of those configuration parameter and container
NOTE: facilitate here mean a sub-container might be an array of structure, then we need create an additional size variable or macro definition 

As the image `CAN Driver configuration` above, AUTOSAR classic module configuration container usually have:
<img src="/assets/img/blogs/2024_04_16/MCAL_CAN_Configuration2.png" alt="CAN configuration">

---
##### Main Configuration Containers
**`CanGeneral`**: Module-wide parameters (DET support, version info, security event reporting, polling cycles, etc.).
<img src="/assets/img/blogs/2024_04_16/MCAL_CAN_Configuration3.png" alt="CAN configuration">
-> **Mostly Pre-compile time**.

 Example: `CanEnableSecurityEventReporting` (boolean)
<img src="/assets/img/blogs/2024_04_16/MCAL_CAN_Configuration4.png" alt="CAN configuration">
-> implemented as macro (`#define CAN_ENABLE_SECURITY_EVENT_REPORTING STD_ON`) to enable/disable code sections that report to IdsM.
<img src="/assets/img/blogs/2024_04_16/MCAL_CAN_Configuration5.png" alt="CAN configuration">

**`CanConfigSet`**: Contains the actual runtime-relevant configuration.
  - Sub-containers: `CanController`, `CanControllerBaudrateConfig`, `CanHardwareObject`, `CanHwFilter`, etc.
  - Can be **Pre-compile**, **Link-time**, or **Post-build** depending on the module variant.
<img src="/assets/img/blogs/2024_04_16/MCAL_CAN_Configuration6.png" alt="CAN configuration">

```c
/* [SWS_Can_00413, ECUC_Can_00343] */
/* CanConfigSet[1] */
typedef struct Can_ConfigType_STag
{
    /* CanControllers[1:*] */
    Can_ControllerConfigType    *stCanCtrlrs;
    /* CanHardwareObject[0:*] */
    Can_HwObjectConfigType      *stCanHwObjs;
    // CanXL_HardwareObjectType     *stCanXLHwObjs; not supported
    uint8   ucNumCanController;
} Can_ConfigType;
```

To complete `CanConfigSet`, each sub-container maps into its corresponding C structure:
- **`CanController`**: hardware base address, activation flag, RX/TX/BusOff processing mode (`INTERRUPT` vs. `POLLING`), reference to supported baudrate configs.
- **`CanControllerBaudrateConfig` (+ optional `CanControllerFdBaudrateConfig`)**: bit-timing quanta (`PropSeg`, `PhaseSeg1`, `PhaseSeg2`, `SJW`, `BRP`) for arbitration phase and data phase (CAN FD).
- **`CanHardwareObject` (+ `CanHwFilter`)**: maps logical `Can_HwHandleType` (`HRH` for Receive, `HTH` for Transmit) to physical MCU mailboxes/FIFOs, `CanHandleType` (`BASIC` vs. `FULL`), and hardware acceptance filter mask/code.

```c
typedef enum {
    CAN_PROCESS_INTERRUPT = 0,
    CAN_PROCESS_POLLING
} Can_ProcessingModeType;

typedef struct {
    uint16 usBaudrateConfigId;
    uint32 ulBaudrateKbps;
    uint8  ucPropSeg;
    uint8  ucSeg1;
    uint8  ucSeg2;
    uint8  ucSyncJumpWidth;
} Can_BaudrateConfigType;

typedef struct {
    uint32 ulFilterCode;
    uint32 ulFilterMask;
} Can_HwFilterType;

typedef struct {
    Can_HwHandleType        hwObjectId;      /* HRH / HTH handle */
    CanHandleType           eHandleType;     /* CAN_OBJ_BASIC or CAN_OBJ_FULL */
    CanIdType               eIdType;         /* STANDARD / EXTENDED / MIXED */
    boolean                 bIsTx;           /* TRUE = HTH, FALSE = HRH */
    uint8                   ucControllerId;
    uint8                   ucHwMailboxIdx;  /* physical mailbox / FIFO index */
    const Can_HwFilterType *pstHwFilter;
} Can_HwObjectConfigType;

typedef struct {
    uint8                        ucControllerId;
    uint32                       ulBaseAddr;
    boolean                      bActivation;
    Can_ProcessingModeType       eTxProcessing;
    Can_ProcessingModeType       eRxProcessing;
    Can_ProcessingModeType       eBusOffProcessing;
    const Can_BaudrateConfigType *pstBaudrates;
    uint8                        ucNumBaudrates;
} Can_ControllerConfigType;
```

> **BasicCAN vs. FullCAN:**  
> - **FullCAN (`CAN_OBJ_FULL`)**: one hardware mailbox is dedicated to a single CAN ID (minimal software filtering overhead, best for high-priority frames).  
> - **BasicCAN (`CAN_OBJ_BASIC`)**: one hardware mailbox/FIFO accepts a range of CAN IDs via `CanHwFilter` mask, and `CanIf` performs final software filtering.

## III. Driver & Controller State Machine
  In AUTOSAR `SWS_Can`, state management is split into **two levels**:
1. **Driver state (`Can_DriverStateType`)**: global module state (`CAN_UNINIT` → `CAN_READY` after `Can_Init()`, back to `CAN_UNINIT` via `Can_DeInit()`).
2. **Controller state (`Can_ControllerStateType`)**: per-controller state (`CAN_CS_UNINIT`, `CAN_CS_STOPPED`, `CAN_CS_STARTED`, `CAN_CS_SLEEP`).

<figure>
  <img src="/assets/img/blogs/2024_04_16/MCAL_CAN_Controller_StateMachine.svg" alt="AUTOSAR MCAL CAN driver and controller state machine">
  <figcaption>AUTOSAR CAN Driver &amp; Controller state machine mapped to MCU hardware control/status bits.</figcaption>
</figure>

Mapping AUTOSAR states to MCU hardware registers (using `Can_CtrlSts` from Section I):
- **`Can_Init(Config)`**:
  - Verify driver is `CAN_UNINIT` (else report `CAN_E_TRANSITION` to DET).
  - Request hardware initialization mode (`INRQ = 1`, wait until `INAK == 1` with bounded timeout), configure bit timing and acceptance filters, transition each activated controller to `CAN_CS_STOPPED`, and set global driver state to `CAN_READY`.
- **`Can_SetControllerMode(Controller, Transition)`**:
  - `CAN_CS_STARTED`: valid only from `CAN_CS_STOPPED`; clear `INRQ = 0` and wait `INAK == 0` so controller joins the CAN bus.
  - `CAN_CS_STOPPED`: valid from `CAN_CS_STARTED` or `CAN_CS_SLEEP`; set `INRQ = 1` (or clear `SLEEP = 0`), abort pending Tx if needed, wait `INAK == 1`.
  - `CAN_CS_SLEEP`: valid only from `CAN_CS_STOPPED`; set `SLEEP = 1` and enable wakeup interrupt if configured.
  - Upon completion, notify upper layer via `CanIf_ControllerModeIndication(Controller, ControllerMode)`.
- **`Can_SetBaudrate(Controller, BaudRateConfigID)`**:
  - Allowed only when controller is in `CAN_CS_STOPPED` (hardware init mode) because bit-timing registers cannot be modified while actively communicating on the bus.

```c
Std_ReturnType Can_SetControllerMode(uint8 Controller, Can_ControllerStateType Transition)
{
    Std_ReturnType ret = E_NOT_OK;
    volatile Can_CtrlSts *hw = CAN_GET_CTRL_REG(Controller);

    /* [SWS_Can_00198..00200] DET checks: CAN_READY & valid Controller ID */
    if (Can_eDriverState != CAN_READY) {
        Det_ReportError(CAN_MODULE_ID, CAN_INSTANCE_ID, CAN_SID_SET_CTRL_MODE, CAN_E_UNINIT);
        return E_NOT_OK;
    }

    switch (Transition) {
        case CAN_CS_STARTED:
            if (Can_eCtrlState[Controller] == CAN_CS_STOPPED) {
                hw->ulMCReg.INRQ = 0U;                     /* leave HW init mode */
                if (Can_WaitFlag(&hw->ulMSReg.val, CAN_INAK_MASK, 0U) == E_OK) {
                    Can_eCtrlState[Controller] = CAN_CS_STARTED;
                    CanIf_ControllerModeIndication(Controller, CAN_CS_STARTED);
                    ret = E_OK;
                }
            }
            break;

        case CAN_CS_STOPPED:
            hw->ulMCReg.SLEEP = 0U;
            hw->ulMCReg.INRQ  = 1U;                        /* enter HW init mode */
            if (Can_WaitFlag(&hw->ulMSReg.val, CAN_INAK_MASK, CAN_INAK_MASK) == E_OK) {
                Can_eCtrlState[Controller] = CAN_CS_STOPPED;
                CanIf_ControllerModeIndication(Controller, CAN_CS_STOPPED);
                ret = E_OK;
            }
            break;

        case CAN_CS_SLEEP:
            if (Can_eCtrlState[Controller] == CAN_CS_STOPPED) {
                hw->ulMCReg.SLEEP = 1U;
                Can_eCtrlState[Controller] = CAN_CS_SLEEP;
                CanIf_ControllerModeIndication(Controller, CAN_CS_SLEEP);
                ret = E_OK;
            }
            break;

        default:
            Det_ReportError(CAN_MODULE_ID, CAN_INSTANCE_ID, CAN_SID_SET_CTRL_MODE, CAN_E_TRANSITION);
            break;
    }
    return ret;
}
```

> **Important hardware detail:** Never wait forever in a `while (hw->INAK == 0)` loop! Always guard register flag polling with a bounded timeout counter and report runtime/hardware fault if the peripheral clock or transceiver fails to respond.

## IV. Runtime Data Path: Tx, Rx & Interrupt/Polling Control
  Once a controller reaches `CAN_CS_STARTED`, the CAN Driver sits directly between `CanIf` and MCU mailboxes/FIFOs:

<figure>
  <img src="/assets/img/blogs/2024_04_16/MCAL_CAN_TxRx_Flow.svg" alt="AUTOSAR MCAL CAN driver transmit, receive, and Bus-Off flow">
  <figcaption>Runtime Tx, Rx, and Bus-Off interaction across CanIf, CAN Driver, and MCU hardware.</figcaption>
</figure>

#### 1. Transmission (`Can_Write` & Tx Confirmation)
- `CanIf` passes `Hth` (Hardware Transmit Handle) and `PduInfo` (`swPduHandle`, `length`, `id`, `sdu`) into `Can_Write(Hth, PduInfo)`.
- Inside a critical section (`SchM_Enter_Can_CAN_EXCLUSIVE_AREA_00()`):
  1. Check if the physical Tx mailbox mapped to `Hth` is free.
  2. If occupied (mutex/busy flag set or HW mailbox pending) ⟹ exit critical section and return **`CAN_BUSY`** (`CanIf` handles software Tx queueing if enabled).
  3. If free ⟹ save `PduInfo->swPduHandle`, write CAN ID (Standard/Extended + FD flags), DLC, and payload bytes into mailbox registers, and set the hardware transmit request bit.
- When the frame is ACKed on the CAN bus, either the **Tx ISR** (if `INTERRUPT`) or **`Can_MainFunction_Write()`** (if `POLLING`) clears the Tx completion flag, frees the HTH lock, and invokes **`CanIf_TxConfirmation(swPduHandle)`**.

```c
Std_ReturnType Can_Write(Can_HwHandleType Hth, const Can_PduType *PduInfo)
{
    /* Pre-checks: CAN_READY, PduInfo != NULL, valid Hth, controller STARTED */
    SchM_Enter_Can_CAN_EXCLUSIVE_AREA_00();

    if (Can_IsTxMailboxBusy(Hth) == TRUE) {
        SchM_Exit_Can_CAN_EXCLUSIVE_AREA_00();
        return CAN_BUSY;   /* [SWS_Can_00213] HTH already occupied */
    }

    Can_aTxSwPduHandle[Hth] = PduInfo->swPduHandle;
    Can_LoadHwTxMailbox(Hth, PduInfo);   /* write ID, DLC, payload, trigger Tx */

    SchM_Exit_Can_CAN_EXCLUSIVE_AREA_00();
    return E_OK;
}
```

#### 2. Reception (Rx ISR / `Can_MainFunction_Read`)
- Incoming frames passing the hardware `CanHwFilter` land in an Rx mailbox or Rx FIFO.
- The **Rx ISR** or **`Can_MainFunction_Read()`**:
  1. Reads ID, DLC, and payload into a temporary buffer before releasing the hardware Rx slot (FIFO pop) so new frames can arrive.
  2. Populates `Can_HwType Mailbox` (`CanId`, `Hoh = HRH`, `ControllerId`) and `PduInfoType PduInfo` (`SduDataPtr`, `SduLength`).
  3. Invokes **`CanIf_RxIndication(&Mailbox, &PduInfo)`**.
  4. If hardware reports Rx FIFO overrun (frame dropped before software read it), report runtime error `CAN_E_DATALOST` via `Det_ReportRuntimeError()`.

#### 3. Interrupt Nesting & Polling MainFunctions
- **`Can_DisableControllerInterrupts` / `Can_EnableControllerInterrupts`**: must maintain a **per-controller nesting counter** (`uint8 ucIntDisableCount[CAN_MAX_CONTROLLERS]`), because upper layers may make nested calls. Hardware interrupts are disabled on `0 → 1` and re-enabled only when the counter decrements back to `0`.
- **Scheduled `MainFunction`s** (called periodically by `SchM` / OS task):
  - `Can_MainFunction_Write()`: polls Tx completion flags for controllers/HTHs configured as `POLLING`.
  - `Can_MainFunction_Read()`: polls Rx FIFOs/mailboxes for controllers/HRHs configured as `POLLING`.
  - `Can_MainFunction_BusOff()`: polls Bus-Off status when `CanBusoffProcessing == POLLING`.
  - `Can_MainFunction_Mode()`: monitors asynchronous hardware mode transitions (e.g. `INAK` / `SLAK` settling) and triggers `CanIf_ControllerModeIndication`.

## V. Error Handling & Memory Mapping
#### 1. Development, Runtime, and Bus Errors
| Category | Mechanism / API | Examples in CAN Driver |
| :--- | :--- | :--- |
| **Development Error (DET)** | `Det_ReportError()` (enabled via `CanDevErrorDetect`) | `CAN_E_UNINIT`, `CAN_E_PARAM_POINTER`, `CAN_E_PARAM_HANDLE`, `CAN_E_TRANSITION` |
| **Runtime Error** | `Det_ReportRuntimeError()` | `CAN_E_DATALOST` (Rx hardware FIFO/buffer overrun) |
| **CAN Protocol / Bus Error** | `Can_GetControllerErrorState()` (`Can_ErrorStateType`) | `CAN_ERRORSTATE_ACTIVE` (`TEC/REC < 128`), `CAN_ERRORSTATE_PASSIVE` (`>= 128`), `CAN_ERRORSTATE_BUSOFF` (`TEC > 255`) |

- **Bus-Off recovery flow:** When hardware enters Bus-Off (`TEC > 255`), the controller disconnects from the bus, transitions software state to `CAN_CS_STOPPED`, and calls **`CanIf_ControllerBusOff(Controller)`**. Upper layer `CanSM` then manages recovery timing (e.g. L1/L2 recovery) by calling `CanIf_SetControllerMode(STARTED)` → `Can_SetControllerMode(CAN_CS_STARTED)`.

#### 2. Memory Mapping (`Can_MemMap.h`)
  Per `AUTOSAR_CP_SWS_MemoryMapping`, MCAL modules must never assume default linker placement—every function, variable, and config constant is bracketed by `MemMap` macros so the integrator can map fast RAM, flash, or safety-isolated MPU regions:
```c
#define CAN_START_SEC_VAR_CLEARED_UNSPECIFIED
#include "Can_MemMap.h"
static Can_DriverStateType Can_eDriverState = CAN_UNINIT;
#define CAN_STOP_SEC_VAR_CLEARED_UNSPECIFIED
#include "Can_MemMap.h"

#define CAN_START_SEC_CODE
#include "Can_MemMap.h"
void Can_Init(const Can_ConfigType *Config) { /* ... */ }
#define CAN_STOP_SEC_CODE
#include "Can_MemMap.h"
```

## VI. Integration & Verification Checklist
Before integrating the CAN Driver into a full BSW stack:
1. **Stub test build:** Verify clean compilation against `Can_GeneralTypes.h`, `ComStack_Types.h`, and stubs (`CanIf_Cbk.h`, `Det.h`, `SchM_Can.h`, `Can_MemMap.h`).
2. **Bit-timing & loopback self-test:** Validate `CanControllerBaudrateConfig` quanta against actual MCU peripheral clock using hardware internal loopback before attaching to a live CAN bus.
3. **Concurrency & ISR stress test:** Test rapid `Can_Write()` (`CAN_BUSY` handling), nested `Disable/EnableControllerInterrupts`, and Rx burst load (`CAN_E_DATALOST`).
4. **Bus-Off injection:** Short CAN_H/CAN_L or disturb ACK to confirm `CanIf_ControllerBusOff()` fires and `Can_SetControllerMode(CAN_CS_STARTED)` recovers cleanly.
5. **Static quality:** Run MISRA C checks and verify zero unbounded hardware wait loops or missing `MemMap` sections.
