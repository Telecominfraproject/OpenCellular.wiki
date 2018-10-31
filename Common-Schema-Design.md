# Objective

We are in the process of increasing the modularity of existing code base and has delivered 0.3 successfully based on the schema architecture for both firmware and host. Moving further we are looking to use common schema file so that if any changes happen in future only one place need to change. 

# Approach

To make common schema architecture work, we need firmware schema files and its dependent files at common place so that host and firmware both can access. 

There are many firmware specific configuration (ex .driver_cfg, .factory_config etc) is defined in firmware schema which are actually not necessary for host. To work with firmware schema, host need to remove firmware specific data from schema file.  

## Changes needed at Host

To use firmware schema in host, host should have parser at compile time. Which will parse firmware schema(schema.c) from the common place and generate header file (occli_coomon.h) at host to use further as schema file. 
Some dependent files also need to parse from firmware to generate host schema file like Framwork.h and driver definition files. 

### File will be created at host:
```
        1.	Framework.h (Header file will generate after parsing for structure defination)
        2.	occli_common.h (Header file will generate after parsing)
        3.	driver_schema.c (Parser code)
        4.	Schema_dummy.h (Code specific to host to define dummy logic, used by firmware)

```

Once we have complete host schema, CLI and Middleware logic need to modify to use this schema.

## Requisite from Firmware

To implement common schema logic firmware need to place schema and there dependent file into common location. Firmware need to define driver definition into ocmp_xxx.h files instead of ocmp_xxxx.c file so that host can easily access them. 

### Files needed from firmware:
```
       1.	Framework.h
       2.	Schema.c  
       3.	Header files includes driver definitions (ocmp_xxxx.h).
```
# Parser implementation

Parser has been implemented assuming that all the driver definition will be moved into respective ocmp_xxxx.h files. 
When host code will compile, parser will start parsing schema file and store all the include ocmp_XXX.h file names.

```
    while(fgets(content, sizeof(content), fp1) !=NULL) {

        if ((strstr(content, "ocmp_")) != NULL)  {
            schema_tokenizer(content,fileName);
            strcpy(driverFileName[index],fileName);
            index++;
        }
    }
```

Then parser will start parsing them one by one and copy driver definitions into host schema(occli_common.h) file.

```
    while(i < index) {
        fp3 = fopen(driverFileName[i++],"r");
        while((fgets(content, sizeof(content), fp3) !=NULL)) {
            if (strstr(content, "Driver") != NULL)  {
                strcpy(driverdefSetatic,"static ");
                strcat(driverdefSetatic,content);
                fprintf(fp2, "%s", driverdefSetatic);
                while(fgets(content, sizeof(content), fp3) !=NULL) {
                    if ((strstr(content, "};") != NULL)) {
                        fprintf(fp2, "%s", content);
                        break;
                    } else if ((strstr(content, ".config") != NULL) ||
                        (strstr(content, ".alerts") != NULL) ||
                        (strstr(content, ".status") != NULL)) {
                        fprintf(fp2, "%s", content);
                        while(fgets(content, sizeof(content), fp3) !=NULL) {
                            if ((strstr(content, "},") != NULL) &&
                                (!(strstr(content, "{,") != NULL))) {
                                fprintf(fp2, "%s", content);
                                break;
                            }
                            fprintf(fp2, "%s", content);
                        }
                    } else if ((strstr(content, ".name") != NULL) ||
                        ((strstr(content, "}") != NULL)) ||
                        (strstr(content, "{") != NULL)) {
                        fprintf(fp2, "%s", content);
                    }
                }
            }
        }
        fclose(fp3);
    }

```
Once all include files parsed, It will parse schema file and copy required data to occli_common.h file. 

```
    while(fgets(content, sizeof(content), fp1) !=NULL) {
        if ((strstr(content, "const Component sys_schema[")) != NULL) {
            strcpy(driverdefSetatic,"static ");
            strcat(driverdefSetatic,content);
            fprintf(fp2, "%s", driverdefSetatic);
            while (fgets(content, sizeof(content), fp1) !=NULL) {
                if ((strstr(content, "};") != NULL)) {
                        fprintf(fp2, "%s", content);
                        break;
                } else if ((strstr(content, "{") != NULL) &&
                    (strstr(content, "&") != NULL)) {
                    while(fgets(content, sizeof(content), fp1) !=NULL) {
                        if((strstr(content, "}") != NULL)) {
                            break;
                        }
                    }
                } else if(strstr(content, ".command") != NULL) {
                    fprintf(fp2, "%s", content);
                    while(fgets(content, sizeof(content), fp1) !=NULL) {
                        if ((strstr(content, "Command") != NULL) &&
                            (strstr(content, "}") != NULL)) {
                            fprintf(fp2, "%s", content);
                            fgets(content, sizeof(content), fp1);
                            fprintf(fp2, "%s", content);
                            break;
                        }
                        fprintf(fp2, "%s", content);
                    }
                } else if((strstr(content, ".name") != NULL) ||
                    (strstr(content, ".components") != NULL) ||
                    (strstr(content, ".driver_name") != NULL) ||
                    (strstr(content, "{") != NULL) ||
                    (strstr(content, "}") != NULL)) {
                        fprintf(fp2, "%s", content);
                }
            }
        }
    }

      
```
# Firmware and host files

There are two schema file, Firmware schema file and host schema file.
Below are driver (SE98A) and schema definition (for Gpp Subsystem) for both firmware and host.

## SE98A drive definition for firmware 

```
const Driver SE98A = {
    .name = "SE98A",
    .status = (Parameter[]){
        { .name = "temperature", .type = TYPE_UINT8 },
        {}
    },
    .config = (Parameter[]){
        { .name = "lowlimit", .type = TYPE_UINT8 },
        { .name = "highlimit", .type = TYPE_UINT8 },
        { .name = "critlimit", .type = TYPE_UINT8 },
        {}
    },
    .alerts = (Parameter[]){
        { .name = "BAW", .type = TYPE_UINT8 },
        { .name = "AAW", .type = TYPE_UINT8 },
        { .name = "ACW", .type = TYPE_UINT8 },
        {}
    },

    /* Message handlers */
    .cb_probe = _probe,
    .cb_init = _init,
    .cb_get_status = _get_status,
    .cb_get_config = _get_config,
    .cb_set_config = _set_config,
};

```

## SE98A drive definition for host after parsing

```
static const Driver SE98A = {
    .name = "SE98A",
    .status = (Parameter[]){
        { .name = "temperature", .type = TYPE_UINT8 },
        {}
    },
    .config = (Parameter[]){
        { .name = "lowlimit", .type = TYPE_UINT8 },
        { .name = "highlimit", .type = TYPE_UINT8 },
        { .name = "critlimit", .type = TYPE_UINT8 },
        {}
    },
    .alerts = (Parameter[]){
        { .name = "BAW", .type = TYPE_UINT8 },
        { .name = "AAW", .type = TYPE_UINT8 },
        { .name = "ACW", .type = TYPE_UINT8 },
        {}
    },
};

```

## Schema definition for firmware 
```
const Component sys_schema[SUBSYSTEM_COUNT] = {
        [OC_SS_GPP] = {
        .name = "gpp",
        .ss = &ssGpp,
        .components = (Component[]){
            {
                .name = "comp_all",
            },
            {
                .name = "ap",
                .components = (Component[]){
                    {
                         .name = "ts1",
                         .driver_name = &SE98A,
                         .driver_cfg = &g_gpp_cfg.ap.temp_sensor[0],
                         .factory_config = &(SE98A_Config){
                             .lowlimit = -20,
                             .highlimit = 75,
                             .critlimit = 80,
                         },
                     },
                     {
                         .name = "ts2",
                         .driver_name = &SE98A,
                         .driver_cfg = &g_gpp_cfg.ap.temp_sensor[1],
                         .factory_config = &(SE98A_Config){
                             .lowlimit = -20,
                             .highlimit = 75,
                             .critlimit = 80,
                         },
                     },
                     {
                         .name = "ts3",
                         .driver_name = &SE98A,
                         .driver_cfg = &g_gpp_cfg.ap.temp_sensor[2],
                         .factory_config = &(SE98A_Config){
                             .lowlimit = -20,
                             .highlimit = 75,
                             .critlimit = 80,
                         },
                     },
                     {
                         .name = "3v",
                         .driver_name = &INA226,
                         .driver_cfg = &g_bms_cfg.ec_current_sensor_3p3v,
                         .factory_config = &(INA226_Config){
                             .current_lim = 1500,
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
                        .driver_name = &INA226,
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
        .ssHookSet = &(SSHookSet){
            .preInitFxn = gpp_pre_init,
            .postInitFxn = gpp_post_init,
        },
    },
};

```

## Schema definition for host after parsing

```
static const Component sys_schema[SUBSYSTEM_COUNT] = {
        [OC_SS_GPP] = {
        .name = "gpp",
        .components = (Component[]){
            {
                .name = "comp_all",
            },
            {
                .name = "ap",
                .components = (Component[]){
                    {
                         .name = "ts1",
                         .driver_name = &SE98A,
                     },
                     {
                         .name = "ts2",
                         .driver_name = &SE98A,
                     },
                     {
                         .name = "ts3",
                         .driver_name = &SE98A,
                     },
                     {
                         .name = "3v",
                         .driver_name = &INA226,
                     },
                     {}
                }
            },
            {
                .name = "msata",
                .components = (Component[]){
                    {
                        .name = "3v",
                        .driver_name = &INA226,
                    },
                    {}
                }
            },
            {}
        },
    },
 };

```

# Possible options

     1.   Schema file can be json instead of c.

     2.   Json standard api's can be used to parse json schema for host as well as firmware.

     3.   Script to execute parser at compile time can be python or shell.

# Exceptions

Below are some exceptions listed from firmware schema.

     1.   Some of the driver definitions are defined into the schema file itself. 
          To make schema uniform, this needs to be move into ocmp_xxx.h driver file.

     2.   All the driver definitions need to move into ocmp_xxx.h instead of ocmp_xxx.c/subsystem.c(testmodule.c/obc.c/sys.c).
          Also ocmp_xxx.h should be included in schema file. 

     3.   Need unique name for .driver/.driver_cfg into structure to parse the schema.

     4.   Need to put { } instead of NULL for status/config/alert in driver definitions.

     5.   Command implementation is not decided yet.
