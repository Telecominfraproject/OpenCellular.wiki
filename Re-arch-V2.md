# The Problem
The majority of our codebase has been built just to process OCMP packets from external servers (Intel CPU, remote server via ethernet, etc.). Most of the `[subsystem].c` files are incredibly similar with their makeup looking something like:
```c
case GPP_AP_CONF_TEMP1_LOW_LIMIT:
{
    /* Get Temperature Low Limit of Temperature Sensor 1 */
    status = se98a_get_limit(
            gppTempSensorDev[0],
            CONF_TEMP_SE98A_LOW_LIMIT_REG,
            &(pGppApSensorConfigData->tempSensorConfig[0]
                    .tempLowLimit));
    if (status != RETURN_OK)
        LOGGER_DEBUG("GPP:ERROR:: Failed in reading Temperature Low Limit configuration of GPP AP Temperature sensor 1.\n");
    break;
}
case GPP_AP_CONF_TEMP1_HIGH_LIMIT:
    ...
case GPP_AP_CONF_TEMP1_CRIT_LIMIT:
    ...
case GPP_AP_CONF_TEMP2_LOW_LIMIT:
    ...
case GPP_AP_CONF_TEMP2_HIGH_LIMIT:
    ...
```

As shown above, each subsystem manually decodes the OCMP packet for each sensor it is responsible for. This results in a lot of redundant code across the system and does not scale. For example, we have 5 SE98A sensors * 3 config parameters each = 15 individual case statements for just one sensor type. Additionally, there is nothing shared between the firmware and host software depicting the OCMP schema. Both sides must be kept in sync, making the system sensitive to changes.

Because of this, it's difficult to add new component types or even new parameters to existing components since we need to copy a ton of boilerplate. The goal of this re-arch is to remove the need for the hard-coded processing currently provided by the subsystem modules and move towards a proper messaging framework that allows for components and even entire subsystems to be added and removed as needed.

# The Proposal
This proposal is based around the idea of providing a single configuration file that defines the subsystem hierarchy of the OC system. This is an extension of the idea of the [hardware config for v0.1](https://github.com/markhor/OpenCellular/wiki/OCWare-Re-arch#extended-hw-config-stage-2) whereby the entire hardware layout can be configured through a single file. This takes it to the next level to allow for components and whole subsystems to be added/removed in a modular fashion. It should significantly simplify our codebase. 

Think of it this way: what is OCWare at its core? A collection of drivers stitched together by a messaging framework - we can transform our codebase to reflect that 😄

## TL;DR - Invert our OCMP processing scheme
- Create schema files for each component on system (shared between FW & MW)
- Implement framework to parse schema, extrapolate subsystem hierarchy, and perform OCMP serialization/routing
- Callback driven message routing - remove need for hard-coded routing in `[subsystem].c` files
- Remove SQLite database (simplify MW)
  - [De]Serialization can be extracted easily from schema
  - Config storage causes more problems than it fixes (doesn't sync with EC - multiple sources of truth)
  - Alert storage doesn't seem necessary in DB - just re-query EC

## Component Drivers
In order to de-duplicate much of the code that resides in the subsystem modules, the parameter parsing (status, config, etc.) will move into the respective driver, possibly as a new file in order to keep OCMP handling logic separate from the main driver logic:

```c
void SE98A_handleConfigRequest(param) {
    switch (param) {
        case LOW_LIMIT:
            ...
        case HIGH_LIMIT:
            ...
        case CRIT_LIMIT:
            ...
    }
}
```

## OCMP Framework
To route OCMP packets to their respective drivers, a large portion of the codebase can be replaced with a single framework to decode OCMP messages. The aim should be to decouple the communication protocol from the handling of the data; this will make it much easier to change the protocol in the future.

Instead of manually implementing per-subsystem tasks, we can rely on the framework to spin up the tasks we need. We can then provide callbacks for the array of drivers in the system and have the framework invoke them from the appropriate task as required. If any special functionality is required (eg. power sequencing), we can provide hooks into key parts of the execution to allow for board-specific code to be provided.

Basic sequence diagram (forgive my probably incorrect use of UML):

[[images/rearch/v2-ocmp-flow.png]]

This is essentially RPC, however I'm not aware of a framework that really does what we're looking for here. I'm all ears for suggestions, but the most popular ones such as thrift and protobufs don't seem to properly fit our use case.

## Component Schema
The core of this design revolves around schemas that depict the names, datatypes and drivers for every subsystem and component within the overall system. These schemas are shared between the host (for tab-completion, data validation, and serialization) and the firmware (for routing to the correct driver). Both sides would derive unique ids for each subsystem/component/parameter in order to communicate via OCMP. This can be as simple as the index within the schema.

In order to completely represent the system through a single config file, we need to provide:
- System hierarchy (for CLI & serialization purposes)
- Firmware callback(s)
- Default/factory config parameters
- HW config (pin mapping, resistor values, etc.)
- Instance data (RAM allocation for the driver)

These schemas would need to be in the form of an iterable datatype, for example:
```c
system[] = {
    {
        .name = "power",
        .components[] = {
            {
                .name = "leadacid",
                .components[] = {
                    {
                        .name = "chrg",
                        .driver = &LTC4015
                    },
                    {
                        .name = "ts",
                        .driver = &SE98A
                    }
                }
            },
            {
                .name = "lion",
                .components[] = {
                    {
                        .name = "chrg",
                        .driver = &LTC4015
                    },
                    {
                        .name = "ts",
                        .driver = &SE98A
                    }
                }
            }
        }
    }
}

/* Sample Device Schema */
Schema Schema_SE98A = {
    .status[] = {
        {
            .name = "temperature",
            .type = int8
        }
    }
    .config[] = {
        {
            .name = "lim_low",
            .type = int8
        },
        {
            .name = "lim_high",
            .type = int8
        },
        {
            .name = "lim_crit",
            .type = int8
        }
    }
}
```

I've been working on a sample schema to prototype traversal & data extraction in the `schema-test` branch. Feel free to check out my demo in [OpenCellular/software/OCWare/schema_test/](../../tree/schema-test/software/OCWare/schema_test). This only shows the basics of the schema (mostly useful for the CLI). It's very easy to add fields to the various components and parameters, allowing us to add more advanced functionality in the future such as:
- units
- range/acceptable values (particularly useful for enum types)
- security/permissions (can be added at parameter or component level)
- "Full Name" for debugging purposes ("BMS" => "Board Management System")

To link to our real drivers (ie merge this with the HW config), we need to provide 2 pointers in the system config:
1. 'driver' pointer
  - this struct contains the driver schema plus callback functions for handling the requests
2. 'driver config'
  - this is the user configurable portion - it's a pointer to the driver's specific config struct
  - eg. for the SE98A driver, it would look something like:
    ```c
    typedef struct SE98A_Dev {
        const SE98A_Cfg cfg;
        SE98A_Obj obj;
    } SE98A_Dev;
    ```
  - We might consider providing this in a similar fashion to the gpio and uart drivers - have a generic struct that allows us to pass the function table, hw config, and object data in a standardized fashion

**Note 1:** This is just an example; there are a number of different ways schemas could be represented. We'll iterate upon this as details are further hashed out. For instance, this may be better served in a JSON-type file which gets parsed into C files by a pre-compiler.

**Note 2:** Yes, this may make some commands a bit more verbose (`gpp.ap.ts.status.temperature` vs `gpp.ap.status.temperature`). However, this method guarantees that we can access everything we need across the system in a predictable manner. If we want to simplify these commands, they can be easily aliased on the CLI side. If we really care, we could allow the devices to become transparent whereby all their parameters get attached to the parent instead, but I'm not convinced that complexity is necessary.

## Host Software
The host software is simply responsible for providing a CLI to the user to display messages from the EC. The current design calls for a SQLite database which is only partially functional and adds excess complexity to the design. Removing the database will greatly simplify the code and remove a number of problems. For example, the database can take 30+ seconds to initialize everything used for serialization. If we instead shift towards using the schema as discussed above, there will be no initialization or state to track. The code simply needs to know how to parse a schema and extract/display the various parameter datatypes.

## Host vs EC Storage
As mentioned, the current design does not persist any information on the EC. Instead, data is stored on the AP in a SQLite database. However, this data is not synchronized with the EC at any point, so after a reboot, it is simply wrong. While steps can be taken to synchronize after a reboot, a simpler solution is to store the data locally on the EC. Bandwidth is only a concern for OBC via Iridium, which is not functional at this point anyway, so let's keep it simple for now. The host software will not be responsible for remembering configuration values and alerts, but will simply be a link between the EC and user. By reducing the amount of state we have to persist between different processors, our design will be much less error-prone.

## Configuration DB
Configuration settings will instead be migrated to the EC. It will store these locally in a database (on-board EEPROM, external flash, etc). At startup, the EC will check for the presence of settings in the DB, if none found, it will load defaults from the schema, worst-case, the driver will be responsible for initializing with reasonable defaults. In order to store the config settings, the EC will extract the various config parameters from the `config` group within the component's schema.

## Alert Management
Alert handling handled within each component driver. Currently, only the USB connection to the AP receives alert notifications. This isn't overly useful if the AP is non-functional and remote debugging is taking place. Instead, each active OCMP connection should register itself on the system to receive alerts. Knowing all active connections will allow the EC to dispatch alerts to all subscribers instead of assuming a single path.

# Implementation
## Tasks:
- Design data structures & build up OC-SDR schema
- Firmware
  - Implement OCMP framework to decode msg & route based on schema
  - Update drivers to support framework (move parameter handling into drivers)
- Host
  - Generate autocomplete based on schema
  - Delete SQLite database
  - Verify CLI input based on schema
  - [De]serialize packet based on schema

## Stretch Goals:
- Store config 'locally' in EC
- Register OCMP sessions to receive alerts (remove hard-coded USB channel)

## Serialization Note
Although the current serialization strategy is a bit funny (packing multiple parameters from different components into a single bitmask), we should be able to begin implementation without touching the OCMP protocol itself. This will allow work to occur at both ends (host & firmware) while maintaining compatibility, allowing us to work in parallel by testing with older versions of the code. Fortunately, it seems that the majority of the parameter bitfield packing was done with a consistent pattern across the codebase, for example, in GPP, the status bitfield looks like:
```c
typedef enum {
    GPP_AP_STAT_TEMP_1,
    GPP_AP_STAT_TEMP_2,
    GPP_AP_STAT_TEMP_3,
    GPP_AP_STAT_BUS_VOLTAGE,
    GPP_AP_STAT_SHUNT_VOLTAGE,
    GPP_AP_STAT_CURRENT,
    GPP_AP_STAT_POWER
} eGppApStatusParamId;
```
and the config field looks like:
```c
typedef enum {
    GPP_AP_CONF_TEMP1_LOW_LIMIT,
    GPP_AP_CONF_TEMP1_HIGH_LIMIT,
    GPP_AP_CONF_TEMP1_CRIT_LIMIT,
    GPP_AP_CONF_TEMP2_LOW_LIMIT,
    GPP_AP_CONF_TEMP2_HIGH_LIMIT,
    GPP_AP_CONF_TEMP2_CRIT_LIMIT,
    GPP_AP_CONF_TEMP3_LOW_LIMIT,
    GPP_AP_CONF_TEMP3_HIGH_LIMIT,
    GPP_AP_CONF_TEMP3_CRIT_LIMIT,
    GPP_AP_CONF_CURRENT_LIMIT
} eGPPApConfigParamId;
```
Notice that the order in each case is all temp 1 params, then temp2, temp 3, and current. Thus, if we know that each temperature sensor has 3 config params, and the relative component index, we can determine which bits apply to which parameters in which component. For example, we know that temp3 (index 2) will have its 3 config parameters at bits 8..6 (`idx1_params + idx2_params + param_id = 3 + 3 + param_id`). As far as I can tell, this pattern is consistent across the codebase.

## Data Flow
### CLI
- user enters string "bms.ec..."
- socket comm
### Middleware
- Tokenize (space delimited): break into `object` `cmd` `params`
- Tokenize object (period delimited): parse `ss.comp.param`
- Walk tree to get ids for each entry
  - want to fit into `ss|comp|type|param` serialization scheme
  - dev & param are combined into the param field (param = 1 << (param_id + (dev-1).pcount + ... + dev[0].pcount))
- Validate action (make sure its valid for the object)
- Parse parameters based on given object & action
- Build packet based on serialized components
- Send via transport layer
### Firmware
- Receive over transport
- Look up subsystem & forward to task
- Look up component
- Determine the device ID: get param offset, iterate over device list & subtract param count until (dev).pcount > cur_offset
- Parameter ID is now equal to the modified offset (original offset - ((dev-1 .. 0).pcount))
- Call into driver via callback
