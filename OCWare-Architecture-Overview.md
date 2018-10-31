[[images/arch/banner.png]]

# Intro
OCWare is an embedded device management software suite. It performs platform-level monitoring to ensure system stability across the various OpenCellular projects. OCWare is designed to run on the embedded controllers (ECs) designated for housekeeping tasks such as power sequencing, thermal management, and fault recovery. OCWare supports direct communication to external servers over various mediums to minimize loss of contact to devices in remote areas.

> Simplified OC-SDR diagram from EC perspective
[[images/arch/hw-diagram.png]]

Here are a few examples of what OCWare does for the OC platforms:
- Platform initialization and power sequencing (enable the various hardware components in the correct order)
- Thermal and power monitoring (make sure the system doesn't overheat or draw too much power)
- Out of band control (diagnose the system remotely via satellite in case other channels fail)
- (SDR) GSM self-test (run loopback tests using on-board 2G module)
- (SDR) Control analog frontend (set attenuation levels, monitor output levels)

As the firmware must support many different hardware layouts, it is designed to be modular and easily reconfigurable. From the driver model to communication, OCWare is built around a framework that allows drivers to be easily dropped into place and configured to meet the needs of a given platform.

OCWare's primary component is the firmware running on the EC; it does the bulk of the work by managing the various low-level components on the board. However, OCWare also contains middleware binaries to facilitate communication to the microcontroller:

- Firmware
    - Runs on EC (e.g. Tiva)
    - Uses TI-RTOS (provides multitasking, synchronization constructs, and driver model)
    - Performs platform initialization
    - Monitors AP (application processor), temperature sensors, current sensors
    - Controls front end (SDR models only)

- Middleware
    - Provides a communication medium to the firmware via CLI
    - Runs on AP for platform monitoring and regular operations
    - May also run remotely over ethernet or SBD out of band control in the event of backhaul failure for remote diagnostics

[[images/arch/stack.png]]

# CLI
The OCWare CLI is the primary method to query and control platform components. It communicates with the middleware application via sockets, providing users and applications a standard interface into the EC.

From a user perspective, the system is divided into logical subsystems (power, gpp, rf, etc.). Each of these subsystems houses a collection of sub-components and devices in a hierarchical manner. Each device can expose a number of parameters, further grouped into `status` and `config` parameters. Certain components and devices may also provide custom commands such as `enable` or `reset`. Putting this all together, the CLI provides access to the hierarchy in the following manner:
```
[subsystem].[components...].[class].[parameter].[action] <parameters>
gpp.ap.status.temp_sensor1.temperature.get
gpp.ap.config.temp_sensor1.highlimit.set 81
```

# Communication
OCWare can communicate over a number of channels:
- USB (EC/AP comm only)
- UART (EC/AP comm only)
- Ethernet
- Out-of-band Control (satellite SBD provided by Iridium transceiver)

The firmware and host software communicate over a proprietary protocol known as OCMP (OpenCellular Messaging Protocol). They share a common schema which dictates the logical hierarchy of system. This schema provides everything the CLI requires for parsing input and rendering output. It also tells the system how to [de]serialize packets sent over OCMP.

# Firmware Design Philosophy
The OCWare architecture is designed to allow us to mirror the physical board layout. Each individual driver represents an IC on the board. Drivers expose the various physical interfaces required for the IC (i2c, GPIO, etc.). Drivers may be chained together to accurately represent the hardware. On top of this is the CLI interfacing layer, providing logical grouping of components for streamlined management.

[[images/arch/arch-overview.png]]

As illustrated, the software is meant to model the hardware layout. Schemas provide the link between the logical domain and drivers. As data flows through the software (left to right), it becomes more consolidated; first passing from the CLI to the driver that provides the service, then (optionally) through intermediate comm drivers (eg. io expanders) and finally down to the EC's peripheral drivers. This mirrors the hardware flow, allowing new devices to be added to the system easily.

[[images/arch/schema-compilation.png]]

The current implementation of schemas has them built directly into the firmware and middleware binaries. This means that both the firmware and CLI binaries must have been built with matching schemas in order to properly communicate. In the future, we plan for the schema to be external from the CLI, allowing a single binary to talk to all the firmware builds.

# Schemas
Schemas are the connection between the CLI, logical, and driver domains. They dictate the overall hierarchy of the system, specifying the various logical devices and how they relate to the hardware. Devices may be nested in whatever logical fashion is desired to represent the system. For example, the partial hierarchy for OC-SDR looks something like:

```
{
  gpp {
    ap {
      ts1 { driver = SE98A },
      ts2 { driver = SE98A },
    },
    msata {
      3v { driver = INA226 },
    }
  },
  sdr {
    fpga {
      ts { driver = ADT7481 }
      ps { ... }
    }
    ts { ... }
  },
  ...
}
```

## Anatomy of a Schema
OCWare schemas are simply nested arrays of components that can be traversed recursively.* A `Component` is a basic container type, providing the overall structure of the schema. `Drivers` are more "end-type" devices - they define the status, config, and alert parameters, as well as callback functions for a given device. Each device that a driver exposes provides a `Driver` schema (for instance, the SE98A driver provides a schema that defines the temperature status, as well as upper and lower limit parameters). `Driver` blocks are designed to be modular - they can simply be dropped into the schema and reused.

In addition to serialization and packet routing, the schemas also provide us with valuable information regarding the user-configurable values for a given device. The system schema can provide platform-specific defaults for each device (factory settings), but the schema also tells the firmware everything it needs to store and retrieve configuration settings, allowing us to standardize this process via the framework. (note: this is a future enhancement and isn't currently scoped)

Schemas are currently written in C, however this makes it difficult to truly share schemas between the middleware and firmware. It's likely that schemas will be transitioned to a more flexible format such as JSON or Python in the near future. Below is a more complete schema written in C:

```C
Component system_schema[] = {
    {
        // Subsystem Definition
        .name = "gpp",
        .commands = {
            {
                .name = "reset",
                .cb_cmd = GPP_ap_Reset,
            },
            {}
        },

        // Sub-components
        .components = (Component[]){
            {
                .name = "ap",

                // Devices (could continue nesting if necessary)
                .components = (Component[]){
                    {
                         .name = "ts1",
                         .driver = &SE98A,
                         .driver_cfg = &g_gpp_cfg.ap.temp_sensor[0],
                         .factory_config = &(SE98A_Config){
                             .lowlimit = -20,
                             .highlimit = 75,
                             .critlimit = 80,
                         },
                     },
                     {
                         .name = "ts2",
                         .driver = &SE98A,
                         .driver_cfg = &g_gpp_cfg.ap.temp_sensor[1],
                         .factory_config = &(SE98A_Config){
                             .lowlimit = -20,
                             .highlimit = 75,
                             .critlimit = 80,
                         },
                     },
                     {}
                }
            },
            {
                .name = "msata",
                .components = (Component[]){
                    {
                        .name = "3v",
                        .driver = &INA226,
                        .driver_cfg = &g_bms_cfg.ec_current_sensor_3p3v,
                        .factory_config = &(INA226_Config){
                            .current_lim = 1500,
                        },
                    },
                    {}
                }
            },
            {}
        },
    },
    {}
}
```

* Note: due to limitations of OCMP V1, the schemas are not traversed in a recursive fashion as of OCWare 0.2. This will change in the near future (v0.4) with improvements to OCMP, allowing us to greatly simplify the code.

# Driver Model
The line between schema and hardware configuration is a bit blurry, but the basic idea is that schemas are in place primarily to define communication routing and logical power on procedures; they don't have to represent the underlying hardware. For example, a single ADT7481 device provides temperature readings for both the Iridium module and LTE-Lite GPS modules, which are divided into the OBC and Sync subsystems respectively. The goal of the driver model on the other hand **is** to faithfully represent the hardware. By mirroring the hardware, the model can automatically infer relationships and proper power on/reset procedures, greatly reducing the amount of manual coding.

The OCWare driver model has been extended from the model provided by TI-RTOS. It operates on the principle of generic interface providers, with the goal of drivers being modular enough to support any hardware layout through the use of simple configuration files. The fundamental interfaces that OC tends to use are i2c, SPI, UART, and GPIO. By providing standardized interface definitions (e.g. `I2C_Transfer` or `UART_Read`), we can allow for different implementations that can be plugged in to represent the hardware interactions (think of it as interfaces in Java, or virtual classes in C++).

[[images/arch/driver-model.png]]

An excellent example of this abstraction is the Iridium and G510 drivers. Both these devices operate using the AT command set via UART. However, the Iridium module is connected to the EC via an i2c-UART chip which is controlled through an i2c IO expander. As shown below, by using the appropriate interface providers, we can represent the system as it truly is in hardware. If any of these hardware components were to be swapped out, we would simply need to change the corresponding interface provider, and none of the other modules would know.

[[images/arch/driver-example.png]]