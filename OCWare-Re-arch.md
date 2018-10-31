# Motivation
The existing codebase is functional, however has a great deal of almost-identical code and poor modularity. The goal of this document is to document the desired system architecture to help drive development in the right direction. We will start with general system architecture and drive toward more detailed implementation details as things get fleshed out - allowing us to take a step back and look at the system as a whole. This will also allow us to decouple modules and break the cleanup into manageable pieces.

Each module should be approached as if it were to be a standalone library. Think about the code as if it were going to be incorporated into another project. The module should be easy to drop in with minimal changes to the project, and certainly only config changes to the module (i.e. .c files shouldn't need to be touched to make the module work).

# Areas of focus
To make architecture efforts more manageable, we can look at the system from a number of different angles. These categories have relatively little overlap, so we can focus on one without worrying too much about the others.
* [Subsystem management](#subsystem-management)
* [OCMP message routing & decoding](#ocmp-routing-and-decoding)
* [IPC](#ipc)
* [Shared hardware resources](#shared-hardware-resources) (eg. i<sup>2</sup>c buses)
* [HAL / HW config](#hal--hw-config)

# Subsystem Management
See [[Subsystem-Registry-Proposal]]

# OCMP Routing and Decoding
_TODO_

# IPC
_TODO_

# HAL / HW config
## Simple HW Config
The codebase should be portable enough to easily run on multiple board configurations. For example, the pin mapping differences between two boards should be contained in a single place in order to ease migration to different hardware builds. Only the lowest layers of software should be concerned with direct pin mapping.

TI provides a solution to this problem through its driver interface. Using TI's examples as a starting point, each different board or platform should be provided with its own `board.h` and `platform.c` files (NOTE: sample naming, need to decide what to call them and whether or not we need both a board.h and platform.h file). The `platform.c` file serves as the lowest layer of hardware initialization. It performs pin mapping and driver selection for a given board with generic names (eg. `OC_CONNECT1_I2C0`). The `board.h` file provides the next layer of abstraction by mapping specific features to the generic names. For example `#define Board_UART_2G_MODEM OC_CONNECT1_UART4`. This flow allows for devices to be re-mapped to different buses from a single location. Upper layers need only know of their specific `#define`, but the `board.h` file can be swapped out with completely different assignments.

The HAL follows a simple directory structure:
```
|
|-- hal/
|   |-- board.h
|   |-- connect1/
|   |   |-- board.h
|   |   |-- connect1.c
|   |   |-- connect1.h
|   |-- ocpower/
|   |   |-- board.h
|   |   |...
```
The HAL is the only place in the codebase where platform-specific #define's are used (eg. `#ifdef PLATFORM_CONNECT1`). All hardware-specific configuration is placed within these files (pin mapping, driver selection, etc.). The rest of the codebase remains oblivious to this and relies on the inclusion of `"hal/board.h"` which includes the appropriate header for a given platform.

Note: down the road, it may be beneficial to perform board configuration at runtime. This would allow a single binary to be used across multiple hardware builds by providing configuration definitions written to internal flash. However, step 1 is to consolidate hardware-specific information into a single location.

## Extended HW Config (stage 2)
### Theory / Motivation
We want to make the software as modular as the hardware by having drivers to be as standalone as possible, allowing “blocks” to be configured from a single location to represent any hardware design. This will make the code highly reconfigurable and extremely easy to unit test.

The OC firmware is written with the goal of controlling an end device such as Iridium or an INA226 sensor. That is, device drivers should be written to represent the individual IC and not our specific hardware layout. For example, many devices on the system use individual I/O pins for communication. Some of these devices are connected directly to Tiva GPIO, however a significant number are connected through i2c I/O expanders. The drivers for both the expander and end-device could be combined into a single driver, however that greatly limits flexibility if another hardware build connects the device directly to a GPIO port. Instead, each IC should have its own driver that implements the interfaces for that chip. This way, the software can be easily reconfigured to represent new hardware without rewriting drivers.

The overall flow of data should look something like this:

[[images/rearch/desired-flow.png]]

The diagram below illustrates a simple hardware design:

[[images/rearch/hw-block-example.png]]

In this case, none of the end-devices (far right) should be concerned that they are connected to Tiva through an intermediate device. In the case of Iridium, its driver simply uses a UART and GPIO interface – it is up to the lower layers to perform i2c translation. Software then mirrors this hardware layout:

[[images/rearch/sw-block-example.png]]

Through standardized interfaces, one can easily reconfigure the software if bus translation between Tiva and devices changes. 

These drivers can be nested as far as required. As an extreme example, we could throw an SPI to i2c chip between Tiva and the i2c to UART chip and all we’d have to do is swap out the Tiva i2c driver block for the SPI to i2c driver (the interface from the i2c driver remains the same):

[[images/rearch/sw-block-extreme-example.png]]

### How do we actually make this work in software?

Since there are many different configurations that the firmware must support, we can extend the TI driver and OC subsystem registry concepts to define the entire system in a single configuration file. This is effectively polymorphism in C. For instance, the Iridium hardware module can be respresented by an Iridium software block – this block implements a standardized interface for upper layers, and a configuration struct containing UART and GPIO parameters (mimicking the physical hardware device’s IO ports). Just like in hardware, the software block connects to a UART port and GPIO pin.

These concepts extend from OC’s hardware design concept of swapping radio and frontend boards – we should be able to easily swap out components & subsystems as required for a given design.

Every module will follow a simple configuration pattern:
```C
struct {
    FnTable *fn_table;
    void *cfg;
    void *object_data;
}
```

* `fn_table` selects which interface implementation will be used – it is provided as a fixed table within the driver’s source (located in ROM)
* `cfg` is cast to a driver-specific struct to configure its own interfaces. It’s passed to the specific implementation, allowing hardware-specific parameters to be set (located in ROM)
* `object_data` won’t be required by many modules – it points to a RAM structure, allowing instances of the same driver to store their data separately

Below is a complete example illustrating the sample system shown previously (note: object data is omitted for simplicity, and addressing by subsystem ID probably needs some more thought put into it):
```C
SystemConfig config[] = {
    [OC_SS_OBC] = {
        .fn_table = obc_fn_table,
        .cfg = &(ObcCfg) {
            .fn_table = iridium_fn_table,
            .cfg = (Iridium_Cfg) {
                .uart = UART1,
                .pin_reset = GPIO_IRIDIUM_RESET,
            }
        }
    },
    [OC_SS_TEST_MODULE] = {
        .fn_table = test_module_fn_table,
        .cfg = &(TestModCfg) {
            .fn_table = g510_fn_table,
            .cfg = &(G510_Cfg) {
                .uart = UART3,
                .pin_sim_present = GPIO_SIM_PRESENT,
                .pin_reset = GPIO_G510_RESET,
            }
        }
    },
    [OC_SS_SYNC] = {
        .fn_table = sync_fn_table,
        .cfg = &(SyncCfg) {
            .fn_table = lte_lite_fn_table,
            .cfg = &(LteLite_Cfg) {
                .pin_reset = GPIO_LTE_LITE_RESET,
                .pin_gps_lock = GPIO_LTE_LITE_GPS_LOCK,
            }
        }
    }
}
```

### Great, but this seems like a lot of changes – do we need to rewrite the entire codebase to make this work?

Fortunately, we don’t need to reach 100% compliance with each driver before the code will work with the scheme. A great deal of the codebase can continue functioning as-is while other modules are refactored to support this configuration scheme. Non-compliant modules simply won’t be configurable – but higher layers can still make use of their existing interfaces (they just act as part of the parent as a monolithic module). A simple example is the AT Command driver – there’s no other communication scheme that the Iridium or G510 modules are capable of using, so it doesn’t make sense to make it pluggable. This layer is invisible to the configuration. We should be able to roll this out gradually without breaking overall functionality.

### Required changes
* Better interface abstractions (related to shared HW resources)
  * Need to implement layer on top of TI GPIO driver (or potentially replace driver) that supports both Tiva GPIO and IO expanders (must be flexible enough to support both individual pin setting and "parallel" output)
* Shift modules towards this model by breaking dependencies and implementing generic interfaces
* Finally change modules to process config from platform configuration file

## Open Questions
1. What's the best way to conditionally compile out unused drivers? If we do nothing, we'll get dead code warnings. We could provide a makefile per platform, but that will easily get confusing. The only reasonable thing I can think of right now is to rely on driver-specific macros that can be defined somewhere in the HAL, eg `#define HAS_INA226` to include the INA226 driver. That will get a little annoying too, but it's my best idea so far.

# Shared Hardware Resources
## i<sup>2</sup>c
The i<sup>2</sup>c buses on the unit are the most commonly shared resource. Fortunately, the TI-RTOS drivers support concurrent access to the bus. However, the drivers only allow a single handle to be open for a given bus at any given time. Unfortunately this forces the application software to come up with a mechanism to share the handle across the system.

We can approach the problem by examining both the interface TI has given us to work with, and an ideal shared interface:

| TI-RTOS Interface   | Ideal Interface   |
|:------------------- |:----------------- |
| `I2C_open` Returns a handle to i<sup>2</sup>c bus if not already opened, else NULL | Each task can open the bus and receive a handle regardless of whether or not another task has already opened the bus |
| `I2C_close` Closes the shared handle, causing bad things to happen if another task is trying to use the bus | Each task can close their handle without affecting other tasks |
| Interface can only be configured at time of opening | Each task has the freedom to use either blocking or callback mode |
| `I2C_transaction` supports concurrent access | Each task should be able to access the bus without having to worry about other tasks (i.e. no extra locking mechanism necessary) |

In general, modules should access i<sup>2</sup>c buses via 

### Proposed solutions

#### 1. Implement new interface
* Wrap the TI handle in a new struct and implement a new interface:

    ```C
    typedef struct {
        I2C_Handle ti_handle;
        I2C_TransferMode mode;
        I2C_CallbackFxn callback;
    } *NewHandle;
    ```
* Library uses `CALLBACK` mode in the background to allow handles to the same i2c bus to use different modes
* Maintain list of all open i<sup>2</sup>c buses which are either all opened during HW init, or maintains a ref. count to allow dynamic opening/closing of buses when no longer used by any task

| Pros   | Cons   |
|:------ |:------ |
| Intuitive I/F | Extra layer of code adds complexity |
| Can't accidentally close bus if in use by another task | All i<sup>2</sup>c code must use this library (restricts portability of otherwise standalone modules) |
| Very flexible interface - tasks can do whatever they want with their handle | Significant work to convert codebase |
| Easy to stub out for unit testing (i.e. can just stub the new interface and not worry about TI interface) | |

#### 2. Keep TI interface and provide shared handle
* Open all handles during HW init and access via global array or 'getter' function (modules assume handles
* Modules can simply be passed the handle to the bus they're accessing, allowing them to be relatively standalone

| Pros   | Cons   |
|:------ |:------ |
| Seems to be how TI intends their interface to be used | Easy to break system if a module calls `close` on a handle |
| Better portability (allows for modules to be used more easily in other TI-RTOS projects) | All tasks must agree on the driver mode (`BLOCKING` vs. `CALLBACK`) |
| No extra overhead of wrapper layer | Extra code to stub out for unit testing (this plus TI interface) |
| Fairly small code change | |

#### 3. Open and close interface before/after each transaction

| Pros   | Cons   |
|:------ |:------ |
| No additional wrapper functions required | It's dumb |
| Each driver has complete freedom to configure i2c params | It's slow |
| | Still relies on all modules playing nicely together |

### Questions
1. What degree of portability are we willing to sacrifice for modules? In general, the more 'pluggable' a piece of code is, the more modular and testable it is, however there are tradeoffs by restricting a module to only use TI-RTOS interfaces. Namely, these interfaces are restricting and require workarounds to be fully useful.