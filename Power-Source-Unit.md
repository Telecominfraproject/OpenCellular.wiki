This is a work in progress page which i am using to conclude on the design for the PSU . 

The page will be looking to address 3 things 

* PSU bootup
* PSU SW architecture
* PSU Schema

# PSU SW architecture

[[images/psu/sw-arch.png]]

## Gossiper
Gossiper is a task spawned by Bigbrother. It uses the UART driver to interact with GBC connected over UART interface .
It uses message queues for communicating with other tasks in the TIVA

## Big brother
Big brother controller task takes care of the overall OpenCellular housekeeping activities from the boot up till shutdown.  
Big Brother spawns tasks for various activities handled by TIVA MCU. Messages to and from Gossiper are sent to the lower layers by bigbrother task 

## POST
Post task maintains the status of devices connected to the TIVA. As part of initialisation sequence it will poll all the subsytems to update the status of all the devices which are present in the schema .

## Subsytem1 - n task
All the activities which are to be handled by TIVA is logically divided into the sub-system based on their functionalities and are spawned by bigbrother.

### SSRegistry
SSRegistry is a layer which is present in all subsytems, it will route the request to either the subsystem or the ocmp layers based on the msgtype . Once the request is serviced by the lower layers message queues are used to send message to bigbrother or post tasks

### Subsystem layer
All commands or activities which are required by all the components in the subystems are handled in this layer 
Usually this contains enabling all the hardware components. It will use the i2C/GPIO drivers to interact directly with the hardware. This is also the layer which can be used to spawn any other monitoring tasks which are specific to a particular task.

### OCMP wrapper
The omcp wrapper is an abstraction layer over the device layer for handling alerts, config, status and probe requests.

### Device 
This layer is used to call the read/write data or enable/disable based on the schema configuration for required drivers .
This is also the layer which contains the interrupt service routines. Currently these routines are used to handle only raise alerts

## Driver
PSU uses I2C, GPIO, IO-EXPANDERS(sx1509) and ADC to communicate with the various hardware components .

# Boot Sequence

PSU starts up with the boot up of the TIVA microcontroller. TIVA microcontroller is booted up by the custom boot loader designed for the OpenCellular base station. 

## OpenCellular Application Start-Up
OC RTOS application starts with the hardware specific initializations like enabling TIVA peripherals, GPIO and I2C initializations. After hardware specific initlization application start up move to creation of the Big brother controller Task and starting of the RTOS scheduler. 

## Big brother
Big brother controller task takes care of the overall OpenCellular housekeeping activities from the boot up till shutdown.  
Big Brother begins with the POST of the few important components like flash and EEPROM. It reads some basic information regarding OpenCellular serial number, versioning and classification. Based on this input it starts spawning tasks for various activities handled by TIVA MCU. All these tasks are logically divided into the sub-system based on their functionalities.

Once all the tasks are spawned they initializes the communication medium and waits for the further instruction.
Big Brother than start with the POST test. This test serves two purpose for the Open cellular.

* Checks the available devices and does the electrical check-up.
* Takes care of power on sequencing.

Each sub-system is responsible for updating its power on health status to the Flash derive so that it can be reported to OC operator on a failure. 

## POST 
POST test is started by Big brother with the power on of TIVA micro controller. It begins by spawning of the task intended to get devices available under each subsystem and their status.

## How POST Works:
POST task sends a message to each subsystem regarding initiating the POST. Each subsystem than finds the devices available for it and checks for the states of each device connected to it. This check-up includes reading temperature sensor, INA sensors and power good signals if present. Based on all these values state of the device and subsystem is defined. Subsystem updates the POST results to the flash drive once all the check are performed and move the state of subsystem from POST  to Initialized. After this it updates the POST task with the results so that it can start the POST test for the next subsystem. All the POST test are performed in sequences so that power sequencing of the OpenCellular can be controlled every time system boots up.
Below is the Sequence diagram which is followed while boot up of the Open cellular. 

[[images/psu/msg_flow.png]]

## PSU Components

Below are list of subsystem manged by TIVA

1. psuCore
    powerSource
    eeprom1
    eeprom2
    lion(ltc4015)
    pse (ltc4274)
    pd (ltc4295)
    sensors
        temp_sensor1(se98a)
        temp_sensor2
        temp_sensor3
2. psuBms
    fe1
        current_sensor_1v(ina226)
        current_sensor_3v
        current_sensor_5v
        current_sensor_12v
    fe2
        current_sensor_24v
        current_sensor_28v
    gbc
        current_sensor_12v
    general
        current_sensor_12v
        current_sensor_24v
    bb
        current_sensor_12v
    debugI2C
        bus0-5
    debugGpio
        PA-PG
    debugIOexpander
        ioexpander(sx1509)

TO be added :

1. mcp4017
2. ISMON/IVMON
3. watchdog


[[images/psu/parameter.png]]   
