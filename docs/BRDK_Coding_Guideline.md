**BRDK Architecture**

Programming guidelines

# Requirements

Development tool: Automation Studio 4.12 and newer  
Hardware: All CPU's

# Table of Contents

1. [Motivation](#motivation)  
2. [Architecture](#architecture)  
	 2.1. [Hierarchy and service modules](#hierarchy-and-service-modules)  
	 2.2. [Equipment modules](#equipment-modules)  
	 2.3. [Use of control modules](#use-of-control-modules)  
	 2.4. [Program structure](#program-structure)  
3. [Naming conventions](#naming-conventions)  
	 3.1. [Variable naming](#variable-naming)  
	 3.2. [Structure / type naming](#structure--type-naming)  
	 3.3. [Constants naming](#constants-naming)  
	 3.4. [Global structures and variables naming](#global-structures-and-variables-naming)  
	 3.5. [Pointer variable naming](#pointer-variable-naming)  
	 3.6. [IO variable naming](#io-variable-naming)  
	 3.7. [Enumerator naming](#enumerator-naming)  
	 3.8. [Function block naming](#function-block-naming)  
4. [Descriptions in .var and .typ files](#descriptions-in-var-and-typ-files)  
5. [Alarm system](#alarm-system)  
6. [General coding guidelines](#general-coding-guidelines)  
7. [Handling non-indexed code in indexed modules](#handling-non-indexed-code-in-indexed-modules)  

# Motivation

The purpose of this document is to describe the architecture of Automation Studio projects in BRDK, as well as setting out fixed rules for naming conventions, structures, etc.

# Architecture

All projects must be set up in the framework and architecture described in this document. All machines are divided into equipment modules in a hierarchical state machine, following the PackML standard and based on the BrdkPackML library.

## Hierarchy and service modules

BRDK uses templates for equipment modules (with and without servo axis), indexed equipment modules, and a selection of services which can be connected in a hierarchical structure. Individual modules can be named according to machine requirements.

Figure 1 shows a `Main` module, which is the parent of the child modules `Infeed`, `Roundtable` and `Fillers`. Take note that `Fillers` is an indexed module, meaning that one task will handle multiple instances of the same equipment module.

**Figure 1:** Example module hierarchy

```mermaid
flowchart TB
  Main([Main])
  Infeed([Infeed])
  Roundtable([Roundtable])
  Fillers(["Fillers (indexed)"])
  Main --> Infeed
  Main --> Roundtable
  Main --> Fillers
  style Fillers stroke-dasharray:5 5
```

Services provide standard solutions for a wide range of features that most projects will need:

- Alarm handling
- File handling
- Config and recipe handling
- Language selection
- Logger
- IO handling for simulation

The templates allow advanced process-related code to be added freely. The only restriction is to always keep the naming conventions, structure, PackML state model and hierarchy.

## Equipment modules

All electromechanical parts of the machine must be divided into individual equipment modules, which must be interconnected in a hierarchy, as shown previously. How this should be done requires an understanding of the machine and its processes.

There will always be a `Main` module at the top of the hierarchy. This module handles the normal start/stop functionality of the machine, and the underlying modules in the parent/child relation follow the states of the `Main` module, according to the PackML standard.

Equipment modules are implemented as function blocks of type `EquipmentModule` from the `BrdkPackML` library.

**Figure 2:** EquipmentModule interface (detailed)

```mermaid
%%{init: {"flowchart": {"nodeSpacing": 10, "padding": 4}}}%%
flowchart LR
  in1["#nbsp;#nbsp;#nbsp;#nbsp;EMSetupType"] --- p1
  in2["EMInterfaceType"] --- p2
  in3["#nbsp;#nbsp;#nbsp;#nbsp;#nbsp;#nbsp;#nbsp;#nbsp;#nbsp;#nbsp;#nbsp;DINT"] --- p3
  in4["#nbsp;#nbsp;#nbsp;#nbsp;STRING[255]"] --- p4
  in5["#nbsp;#nbsp;EMCommandType"] --- p5
  in6["#nbsp;#nbsp;#nbsp;#nbsp;#nbsp;#nbsp;#nbsp;#nbsp;#nbsp;#nbsp;#nbsp;DINT"] --- p6

  subgraph EquipmentModule
    %% Invisible links and empty nodes keep inputs in the left column and outputs in the right.
    %% Labels are padded with #nbsp; in a monospace font so that each column is aligned towards the box.
    p1["Setup#nbsp;#nbsp;#nbsp;#nbsp;"] ~~~ q1["StateCurrent"]
    p2["Interface"] ~~~ q2["#nbsp;#nbsp;#nbsp;#nbsp;#nbsp;#nbsp;ModeID"]
    p3["SetModeID"] ~~~ q3["#nbsp;#nbsp;#nbsp;#nbsp;#nbsp;#nbsp;#nbsp;#nbsp;Info"]
    p4["StateInfo"] ~~~ q4[" "]
    p5["Command#nbsp;#nbsp;"] ~~~ q5[" "]
    p6["SubState#nbsp;"] ~~~ q6[" "]
  end

  q1 --- out1["EMPackMLStateEnum"]
  q2 --- out2["EMPackMLModeEnum#nbsp;"]
  q3 --- out3["EMInfoType#nbsp;#nbsp;#nbsp;#nbsp;#nbsp;#nbsp;#nbsp;"]

  classDef plain fill:none,stroke:none,font-family:monospace
  class p1,p2,p3,p4,p5,p6,q1,q2,q3,q4,q5,q6,in1,in2,in3,in4,in5,in6,out1,out2,out3 plain
```

An equipment module must always have its own separate task. If the machine must support several instances of the same equipment module, it is implemented as an array of `EquipmentModule` function blocks, which are then called in a loop in the task. The template for indexed modules handles all instances of the module, so that the application programmer can program the process in exactly the same way as for a single-instance equipment module.

## Use of control modules

Control modules can be used at the lowest level, to encapsulate hardware-near logic in a convenient way. Control modules may be implemented as a function block, or as a standalone task using the `ControlModule` function block.

**Figure 3:** ControlModule interface (detailed)

```mermaid
%%{init: {"flowchart": {"nodeSpacing": 10, "padding": 4}}}%%
flowchart LR
  in1["#nbsp;#nbsp;#nbsp;#nbsp;CMSetupType"] --- p1
  in2["CMInterfaceType"] --- p2
  in3["#nbsp;#nbsp;#nbsp;#nbsp;STRING[255]"] --- p3
  in4["#nbsp;#nbsp;#nbsp;#nbsp;#nbsp;#nbsp;#nbsp;#nbsp;#nbsp;#nbsp;#nbsp;DINT"] --- p4
  in5["#nbsp;#nbsp;#nbsp;#nbsp;#nbsp;#nbsp;#nbsp;#nbsp;#nbsp;#nbsp;#nbsp;DINT"] --- p5

  subgraph ControlModule
    %% Invisible links and empty nodes keep inputs in the left column and outputs in the right.
    %% Labels are padded with #nbsp; in a monospace font so that each column is aligned towards the box.
    p1["Setup#nbsp;#nbsp;#nbsp;#nbsp;"] ~~~ q1["Info"]
    p2["Interface"] ~~~ q2[" "]
    p3["StateInfo"] ~~~ q3[" "]
    p4["State#nbsp;#nbsp;#nbsp;#nbsp;"] ~~~ q4[" "]
    p5["SubState#nbsp;"] ~~~ q5[" "]
  end

  q1 --- out1["CMInfoType"]

  classDef plain fill:none,stroke:none,font-family:monospace
  class p1,p2,p3,p4,p5,q1,q2,q3,q4,q5,in1,in2,in3,in4,in5,out1 plain
```

If a control module is implemented as a function block, it should be done as a local function block in the task. Avoid implementing the control module in a user library. The reason is that a user library is not download-safe: any code change in the control module will require a reboot of the PLC, which is not desirable.

In either case, the interface of the control module should add a useful abstraction layer over the code or function blocks inside it. If the control module has largely the same interface as the function block(s) used inside it, this is usually a clear indicator that a control module was not required.

If using a single servo axis, it will often not make sense to implement it as a control module, since the `MpAxisBasic` function block already encapsulates all basic axis functionality. This usually just leads to an unnecessary layer, which does not add to the readability of the code.


## Program structure

**Figure 4:** Project structure

```
ProjectName/
├─ Documentation/
├─ Global.typ
├─ Global.var
├─ Libraries/
├─ Main/                   # Parent equipment module
│  ├─ MainAlarms.tmx       # Alarm texts
│  ├─ global.typ           # Global data types
│  ├─ global.var           # Global variables
│  ├─ Main/                # Task folder
│  │  ├─ local.st          # Init, cyclic, exit
│  │  ├─ production.st     # Production mode implementation
│  │  ├─ maintenance.st    # Maintenance mode implementation
│  │  ├─ manual.st         # Manual mode implementation
│  │  ├─ alarm.st          # Alarm handling
│  │  ├─ local.typ         # Local data types
│  │  ├─ local.var         # Local variables
│  ├─ Infeed/              # Child equipment module
│  ├─ Roundtable/          # Child equipment module
│  ├─ Fillers/             # Indexed equipment module
├─ Services/
│  ├─ Config/
│  ├─ FileHandling/
│  ├─ SimIoDelete/         # IO simulation / delete service
│  └─ (other services)
```
Each equipment module (e.g. Infeed) has its own package, with the contents listed here:

`ModuleNameAlarms.tmx`

This file contains texts for all alarms related to the module. The texts can be stored in all relevant languages. The actual implementation of alarms is covered later in this document.

### Global Types

`global.typ`: Type declaration file for global interface structures and config/recipe structures.
Global structures are used for interfacing between modules. Indexed modules have an array of their global structures, so that each instance can be addressed individually.
Ideally everything would be local and contained within each module and all interfacing would be done with PV mapping. The implementation and practical use of PV mapping is useless and thereby benched for now.

```
gModuleNameIfType
	├─ status (gModuleNameStatusType)
	├─ cmd    (gModuleNameCmdType)
	├─ par    (gModuleNameParType)      # optional

gModuleNameConfigType
	├─ configPar1 

gModuleNameRecipeType
	├─ recipePar1 

```

`gModuleNameIfType`: The global interface type. Every module's global interface structure has these substructures:

- `gModuleNameStatusType`: Contains all status variables from the module that are relevant for others. Only the module itself updates these variables.

- `gModuleNameCmdType`: Contains all commands that the module can receive from other modules.
To avoid timing issues and race conditions between modules running in different cycle times, commands must always be implemented in the following way: the external module sets the command TRUE. The module receiving the command then resets the command to FALSE and starts executing the command. In that way, only a rising edge on the command input triggers execution.
Level-sensitive commands and status outputs are not timing critical. For example, the `MpAxisBasic` function block has a `Power` input, which powers on the axis. This input is level-sensitive and not sensitive to timing.

- `gModuleNameParType`: (optional) Contains any parameters that can be given to the module from other modules. If the module needs parameters for executing the commands, these can be placed in this structure.

`gModuleNameConfigType`: Contains configuration parameters for the local module.

`gModuleNameRecipeType`: Same as above, but for recipe parameters, and registered with the recipe service.

### Global Variables

`global.var`: Variable declaration file for global variables. If the module is indexed (an array of identical modules), the variables will be arrays.
```
gModuleNameInterface  (gModuleNameIfType)
gModuleNameConfig     (gModuleNameConfigType) # Retain
gModuleNameRecipe     (gModuleNameRecipeType) # Retain

```

`gModuleNameInterface`: Instance of `gModuleNameIfType`.

`gModuleNameConfig/Recipe`: Instances of `gModuleNameConfigType/RecipeType`.
These variables are retained, meaning that the data is preserved through a warm restart of the target (which also includes power cycling the target).
The reason these are individual variables, and not just part of `gModuleNameIfType`, is that it is not possible to make just part of a structure retained – only a complete structure can be set up as retained.

Config and recipe are global to avoid extra mapping through the global interface from one module to another.

These variables are automatically registered with the config/recipe service, which can store the values in .xml/.csv files on a file device (USB or internal flash, see brdkFile).

### Local Task Files

`local.st`: Init, Cyclic and Exit parts of the task for the module. All predefined PackML modes are called here, and references for dynamic variables are configured. Code that must be executed in all modes should be located here. Function block calls are typically done here.

`production.st`: Implementation of the production mode of the equipment module. This is typically where the majority of the module's functionality is implemented.

`maintenance.st`: Implementation of the maintenance mode of the equipment module. If the module has a maintenance or cleaning routine, it is implemented here. The mode is optional, and if not needed, the mode and file can be deleted.

`manual.st`: Implementation of the manual mode. Manual functions of the module can be implemented here. This mode is also optional.

`alarm.st`: Implementation of the alarm handling using the `BrdkAlarmControl` function block.

### Local Task Types

`local.typ`: Definition of all local types.

```
localType
	├─ em                       (EquipmentModule)
	├─ hw                       (hwType)
	├─ configName               (STRING[80])
	├─ recipeName               (STRING[80])
	├─ MpRecipeRegPar_Config    (MpRecipeRegPar)
	├─ MpRecipeRegPar_Recipe    (MpRecipeRegPar)
	├─ hmi                      (hmiType)
	├─ alarm                    (alarmType)

hmiType
	├─ example                  (BOOL)

hwType
	├─ aiExample                (INT)

alarmType
	├─ MpAlarmXCore_0           (MpAlarmXCore)
	├─ BrdkAlarmControl_        (BrdkAlarmControl[N])
```
`localType`: Contains all local variables, function blocks and sub-structures. `em` and `cm` function blocks are pre-declared here, as well as instances of the types below.

`hmiType`: Contains all variables that have bindings to the HMI. All variables that are connected to the HMI must be part of an `hmiType` structure. The only exceptions are the recipe, config, 2-way bindings, hw and global `interface.status` structures, which may also be connected directly to the HMI.

`hwType`: Contains all IO-mapped variables for the local module.

`alarmType`: Contains the `MpAlarmXCore` associated with the module and an array of `BrdkAlarmControl` function blocks. Increase the size of the array if more alarms are needed.

The types directly under `localType` (`hwType`, `hmiType`, `alarmType`) have no `local` prefix. See the exception in [Structure / type naming](#structure--type-naming).

### Local Task Variables

`local.var`: Declaration of local variables.

```

local           (localType)
this            (localType)                 # Reference
hmi             (hmiType)                   # Reference
em              (EquipmentModule)           # Reference
interface       (gModuleNameIfType)         # Reference
recipe          (gModuleNameRecipeType)     # Reference
config          (gModuleNameConfigType)     # Reference

```
`local`: Instance of `localType`. If the module is indexed (an array of identical modules), `local` is an array of `localType`.

`this`: Dynamic reference to `localType`. If the module is indexed, `this` always accesses the memory location of the current index of the local structure. When programming, always use `this`. `local` should only be used in very specific cases, e.g. when scanning through all instances of the module in a `FOR` loop.

`hmi`: Dynamic reference to `local.hmi`. This gives easier access to the HMI structure of the module. When accessing HMI variables in the code, always use the `hmi` reference.

`em`: Dynamic reference to the `local.em` function block.

`interface`: Dynamic reference to the global interface of the module (`gModuleNameInterface`). If the module is indexed, `interface` accesses the current index of the `gModuleNameInterface` array.

`recipe`: Dynamic reference to `gModuleNameRecipe`. If the module is indexed, `recipe` always accesses the current index of `gModuleNameRecipe`.

`config`: Dynamic reference to `gModuleNameConfig`. If the module is indexed, `config` always accesses the current index of `gModuleNameConfig`.


# Naming conventions

Choosing meaningful names for variables and data types is a key factor in creating clear program code. All names should be descriptive and easy to read.

## Variable naming

To increase readability, variables start with a lowercase letter, and capital letters are used when combining words (lowerCamelCase). For example:
```
actPressure := actForce / pistonArea;
commandCount := commandCount + 1;
```

The only exception to this rule is counter variables. Single letters can be used for these, e.g. `i`, `j` and `k`.

Variable names can include both letters and numbers, but they must start with a letter. Reserved keywords are not allowed.

## Structure / type naming

User data types start with a lowercase letter, and capital letters are used when combining words. All data types end with `Type`.

A substructure / sub type is named with the name of the parent structure, followed by the new name, and ends with `Type`: `<parent><NewName>Type`.

**Exception:** The types directly under `localType` (e.g. `hwType`, `hmiType`, `alarmType`) do not get the `local` prefix. Everything in `local.typ` is local to the task by definition, so the prefix would add no information.

Example:

```
recipeType
	├─ name              (STRING[80])
	├─ ingredient1       (STRING[80])
	├─ activateLight     (BOOL)
	├─ time              (recipeTimeType)

recipeTimeType
	├─ hour              (USINT)
	├─ min               (USINT)
	├─ sec               (USINT)

```

## Constants naming

Constants are written in CAPITAL LETTERS. Underscore characters are used to separate words written together more clearly (SCREAMING_SNAKE_CASE).

Example:
```
VAR CONSTANT
	MAX_MEM          : USINT := 50;
	MAX_RETRY_COUNT  : USINT := 5;
	DEFAULT_TIMEOUT  : TIME := T#2s;
	CFG_FILENAME     : STRING[80] := 'config.xml';
END_VAR
```

## Global structures and variables naming

Structures and variables that are global start with the prefix `g` followed by a capital letter.

The exception is the members of a global structure: they don't start with `g`, because the structure itself is already marked as global. Example:
```
(* .var *)
gMainInterface : gMainIfType;
gMainConfig    : gMainConfigType;
gStatus        : USINT;

(* .typ *)
gMainIfType : STRUCT
	status : gMainStatusType; (* Member: no g prefix *)
	cmd    : gMainCmdType;
END_STRUCT;
```

## Pointer variable naming

All variables that are used as a pointer start with the prefix `p`, followed by a capital letter and a name describing what the pointer is for. For example:
```
pDevice     : UDINT; (* Address of the device name, from ADR() *)
pRecipeData : UDINT; (* Address of the recipe data *)
```

## IO variable naming

Variables assigned to hardware inputs or outputs start with a prefix that identifies the type of I/O point, followed by the variable name:

| Prefix | Type             | Example            |
|--------|------------------|--------------------|
| di     | Digital input    | diStartButton : BOOL |
| do     | Digital output   | doLampGreen : BOOL   |
| ai     | Analog input     | aiTankLevel : REAL   |
| ao     | Analog output    | aoValveSetpoint : REAL |
| at     | Temperature input | atOvenTemp : REAL    |
| si     | Safety input     | siGuardClosed : BOOL |

As an alternative, substructures can be made inside the `hwType` structure for each type of IO, e.g. all digital inputs of the module combined in a `hwDiType` substructure. This removes the need for the `di` prefix on each variable, because the substructure name already holds this information (e.g. `hw.di.startButton`).

## Enumerator naming

The enumeration name ends with `Enum`. Members are written in CAPITAL LETTERS (SCREAMING_SNAKE_CASE) and start with a reference to the enumeration: `ENUMNAME_VALUE`. All enumeration values should have their numeric values explicitly assigned.
Example:
```

alarmReactionEnum : (
	ALARMREACTION_NONE  := 0,
	ALARMREACTION_STOP  := 1,
	ALARMREACTION_ABORT := 2
);
```

## Function block naming

An instance of a function block must always be named so that the first part of the instance name is the function block type. This makes the data type directly visible when debugging. For example, an instance of `TON` could be called `TON_delay`. It should never be named something like `delayTimer`, because then it isn't immediately clear that it is an instance of the `TON` function block.

An instance can also be named with the suffix `_0`, like `TON_0`. For an array of function blocks, the number is omitted, because the array index replaces it, e.g. `TON_[4]`.
```
TON_delay  : TON;
TON_0      : TON;                 (* single instance *)
TON_       : ARRAY[0..3] OF TON;  (* omit suffix numbers in arrays *)
```

# Descriptions in .var and .typ files

All entries in `.typ` and `.var` files should have a description. The description is shown when you hover the mouse over the variable in the code editor, which adds to the readability of the code.

If variables or structure members have a physical engineering unit, the unit should be given in the description as `[unit]`.
Example snippet:
```
actPressure : REAL; (* Actual hydraulic pressure [bar] *)
cmdStart    : BOOL; (* Rising-edge start command *)
```

# Alarm system

The alarm system is implemented using MpAlarmX, in the same hierarchy as is used for the equipment modules in the framework.

Each module has its own MpAlarmX configuration (`.mpalarmxcore`) in the Configuration View, as well as an MpComGroup configuration (`.mpcomgroup`), which defines the hierarchy of the alarm system. The `mappServices` folders follow the equipment-module hierarchy, so the folder named after a module (e.g. `Main`) contains that module's alarm configuration:

**Figure 10:** mpAlarmX and mpComGroup configurations for each module (Configuration View)

```
mappServices/
├─ mpAlarmH.mpalarmxhistory      # Alarm history
├─ mpRecipe.mprecipexml          # Recipe service
├─ mpLogger.mpdatarecorder       # Logger
├─ mpConfig.mprecipexml          # Config service
└─ Main/                         # Alarm configuration of Main and its children
   ├─ mpAlMain.mpalarmxcore      # MpAlarmX configuration of Main
   ├─ mpGpMain.mpcomgroup        # MpComGroup of Main
   ├─ Infeed/
   │  ├─ mpAlInf.mpalarmxcore
   │  └─ mpGpInf.mpcomgroup
   ├─ Roundtable/
   │  ├─ mpAlRou.mpalarmxcore
   │  └─ mpGpRou.mpcomgroup
   └─ Fillers/                   # Indexed module: one configuration for all instances
      ├─ mpAlFil.mpalarmxcore
      └─ mpGpFil.mpcomgroup
```

The MpComGroup component basically contains all the child objects of the current module:

**Figure 11:** mapp hierarchy structure for the Main module

```
mpMainGroup
├─ Group
│  └─ Child components
│     ├─ Child 1    mpInfeedGroup
│     ├─ Child 2    mpRoundtableGroup
│     └─ Child 3    mpFillersGroup
└─ Alarms           MpAlarmX
```

This means that the Main MpComGroup can collect alarms from its child modules, provided that the alarms are escalated from the children to their parent.

If mappAxis is used in the project, remember to include the axes in the module group as well. If needed, the axis alarms can be aggregated, so that only a generic axis error alarm from that axis is shown on the higher-level alarm system.

**Alarm hierarchy:**

```mermaid
flowchart TB
	subgraph mpMainGroup["mpMainGroup"]
		mpAlarmMainXCore[["mpAlarmMainXCore"]]
	end

	subgraph mpFillersGroup["mpFillersGroup (indexed)"]
		mpAlarmFillersXCore[["mpAlarmFillersXCore (one for all instances)"]]
	end
	subgraph mpRoundtableGroup["mpRoundtableGroup"]
		mpAlarmRoundtableXCore[["mpAlarmRoundtableXCore"]]
	end
	subgraph mpInfeedGroup["mpInfeedGroup"]
		mpAlarmInfeedXCore[["mpAlarmInfeedXCore"]]
	end

	%% Group hierarchy: child groups of mpMainGroup
	mpMainGroup --> mpInfeedGroup
	mpMainGroup --> mpRoundtableGroup
	mpMainGroup --> mpFillersGroup

	%% Children escalate their alarms to the parent
	mpAlarmInfeedXCore -. escalate .-> mpMainGroup
	mpAlarmRoundtableXCore -. escalate .-> mpMainGroup
	mpAlarmFillersXCore -. escalate .-> mpMainGroup
```

## mappAlarmX config – alarm list and mappings

One mappAlarmX config object exists for each equipment module.

**Alarm mapping.** In the *Alarm Mapping* section, the alarms must be mapped according to severity:

| Severity | Actions | Effect |
|---|---|---|
| 1 | Reaction `abort` + Escalate Alarm | Triggers an abort reaction. The alarm must also be escalated to the parent level for it to be displayed in the HMI. |
| 2 | Reaction `stop` + Escalate Alarm | Triggers a stop reaction. |
| Default | Escalate Alarm | Ensures that alarms with all other severities are still escalated. |

**Alarm list.** The actual alarms are configured in the *Alarm List* section:

| Field | Description | Example |
|---|---|---|
| Name | Unique alarm name identifier. | `roundtableNotHomed` |
| Message | Alarm text shown in the HMI. `{$Namespace/TextID}` refers to a text in the module's alarm TMX file (`ModuleNameAlarms.tmx`). | `{$RoundtableAlarms/notHomed}` |
| Code | Unique ID for the alarm, shown in the HMI. Taken from the range reserved for the module (see below). | e.g. `1101` (module range 1100?1199) |
| Severity | Determines the machine reaction to the alarm, according to the mapping above. | `1` |

Reserve a code range for each equipment module:

- Main module: 1000–1099
- Next equipment module in the hierarchy: 1100–1199
- … and so on.

For indexed modules, there are no individual codes for each instance. Only a text snippet in the message tells the operator which instance of the module raised the alarm.

**Alarm handling cyclic code.** The cyclic alarm code for the Roundtable module is shown below.

The `BrdkAlarmControl` function block is set up and cyclically checks for any Roundtable alarms with the reactions `abort` or `stop`. It then triggers the commands locally on the module. The PackML hierarchy then handles if and how the reactions are escalated, or whether only the local module itself aborts/stops.

- The alarm itself is set or reset within the function block, based on the `Condition` input.
- The `Inhibit` input can be used to mute the alarm, e.g. to avoid safety alarms during boot, when safety is not up and running yet.

```
ACTION alarm:

    // Lock alarm
    this.alarm.BrdkAlarmControl_[0].Enable    := TRUE;
    this.alarm.BrdkAlarmControl_[0].MpLink    := ADR(mpAlarmRoundtableXCore);
    this.alarm.BrdkAlarmControl_[0].Name      := 'roundtableNotHomed';
    this.alarm.BrdkAlarmControl_[0].Condition := NOT interface.status.homingOk;
    this.alarm.BrdkAlarmControl_[0].Delay     := t#0s;
    this.alarm.BrdkAlarmControl_[0].Inhibit   := FALSE;
    this.alarm.BrdkAlarmControl_[0]();

    // Alarm handling function block for local module
    this.alarm.MpAlarmXCore_0.MpLink := ADR(mpAlarmRoundtableXCore);
    this.alarm.MpAlarmXCore_0.Enable := TRUE;
    this.alarm.MpAlarmXCore_0();

    // Check for local alarm reactions (after MpAlarmXCore has updated reactions)
    IF MpAlarmXCheckReaction(mpAlarmRoundtableXCore, 'abort') THEN
        em.Command.Abort := TRUE;
    END_IF;

    IF MpAlarmXCheckReaction(mpAlarmRoundtableXCore, 'stop') THEN
        em.Command.Stop := TRUE;
    END_IF;

END_ACTION
```

# General coding guidelines

## Edge detection – EDGEPOS/EDGENEG

It is not allowed to use the `EDGEPOS`/`EDGENEG` functions to detect rising or falling edges. They implicitly declare one BOOL variable, which stores the value from the last scan. In indexed modules, that single variable is shared by all instances in the `FOR` loop, so edge detection doesn't work.

Always declare "old" variables for detecting rising/falling edges instead. Declare them in `localType`, so that each instance of an indexed module has its own:
```
(* localType member *)
oldStartButton : BOOL; (* Value of hw.diStartButton in the last scan *)

(* Code *)
IF this.hw.diStartButton AND NOT this.oldStartButton THEN
    (* Rising edge *)
END_IF;
this.oldStartButton := this.hw.diStartButton;
```

## Function block calling

Function blocks should always be called at the end of the scan. They should be called cyclically, outside any state machines, except for very special use cases (e.g. a timer that needs to count only while in a specific state).

Always set the function block inputs on separate lines, before the actual function block call:
```
this.TON_0.PT := config.delayTime;
this.TON_0.IN := TRUE;

...

this.TON_0();
```

Avoid single-line syntax, where parameters are set inside the function block call, as this is harder to read.

## Function blocks with execute input

Function blocks with execute inputs (or inputs working in an execute-style manner) must be handled in the following way:

1. To ensure that the function block always sees a rising edge on the execute input, the input must be reset as soon as the function block is done. Typically, as soon as the function block's `Done` output goes high, the signal is evaluated and the input is reset.
2. If the machine can be aborted or stopped while the function block is active, the execute input must also be reset in the corresponding PackML states (Aborting, Clearing, Stopping).
3. As a further safeguard, the execute input can also be set FALSE in the substate preceding the one where the function block is used.

# Handling non-indexed code in indexed modules

When implementing indexed equipment modules in an array, there is often a need for some parameters, variables and code that are not indexed. This has historically caused problems, because our implementation of indexed modules is designed specifically to support the indexed instances.

**The problems are typically:**

- Code needs to run in `local.st`, because all the PackML modes run inside the `FOR` loop. This looks messy and makes `local.st` harder to read.

- Config and recipe parameters can't be placed inside the local structures, since those are indexed. So they are often placed in the config and recipe structures of the parent module, often Main, and then need to be broadcast to the equipment modules through the global `interface.status` structure.

- Variables can't be declared inside the local `this` structure, since it is an array. This has often led to a bunch of local variables being declared outside any structure in the `local.var` file.

**The solution:**

To combat these problems, the following standard for handling non-indexed variables has been implemented:

- A separate action file, `.var` file and `.typ` file for non-indexed use are added to the local scope of the indexed equipment module:

```
Fillers/                       # Package
├─ global.typ
├─ global.var
└─ Fillers/                    # Task
   ├─ local.st                 # FOR loop over the instances
   ├─ production.st
   ├─ maintenance.st
   ├─ manual.st
   ├─ alarm.st
   ├─ local.typ
   ├─ local.var                # Indexed variables (arrays)
   ├─ localNonIndexed.st       # Non-indexed code, called before the FOR loop
   ├─ localNonIndexed.var      # Non-indexed variables
   └─ localNonIndexed.typ      # Non-indexed types
```
- Local config and recipe structures for non-indexed variables. These structures are registered with the global recipe and config handling system and saved in the same way as the local config/recipe structures. Since they are declared in the local scope of the equipment module, they can be accessed directly in the code, eliminating the need for mapping through the global interface of another module.

- The action is called in the `local.st` cyclic code, before entering the `FOR` loop:

```
PROGRAM _CYCLIC

    localNonIndexed;    // Run non indexed code

    FOR i := 0 TO NUM_Fillers DO

        this      ACCESS ADR(local[i]);
        em        ACCESS ADR(local[i].em);
        hmi       ACCESS ADR(local[i].hmi);
        interface ACCESS ADR(gFillersInterface[i]);
        config    ACCESS ADR(localConfig[i]);
        recipe    ACCESS ADR(localRecipe[i]);

        CASE em.ModeID OF
            MODE_PRODUCTION:   production;
            MODE_MAINTENANCE:  maintenance;
            MODE_MANUAL:       manual;
        ELSE
            em.Command.StateComplete := TRUE;
        END_CASE

        em();
        alarm;

    END_FOR;

END_PROGRAM
```

---

www.br-automation.com  
BRDK Architecture / V0.0.0.1  
©2024/04/19 by B&R. All rights reserved.  
All registered trademarks are the property of their respective owners.  
We reserve the right to make technical changes.
