
OC-POST is power on self-test perform by Connect-1 everytime it is powered on. The result of the this POST is stored in the local EEPROM which is then send over, using various comm medium,  as requested. 

Connect-1 monitor is only activated when x86 is enabled hence, there will not have any display. To mitigate this, we make use of sytem LEDs, buzzer, and various board level LEDs. 

OpenCellular starts up with the boot up of the TIVA microcontroller. TIVA microcontroller is booted up by the custom boot loader designed for the OpenCellular base station. 

OpenCellular Application Start-Up

OC RTOS application starts with the hardware specific initializations like enabling TIVA peripherals, GPIO and I2C initializations. After hardware specific initlization application start up move to creation of the Big brother controller Task and starting of the RTOS scheduler. 
**** ****

**Big Brother**

Big brother controller task takes care of the overall OpenCellular housekeeping activities from the boot up till shutdown.  
Big Brother begins with the POST of the few important components like flash and EEPROM. It reads some basic information regarding OpenCellular serial number, versioning and classification. Based on this input it starts spawning tasks for various activities handled by TIVA MCU. All these tasks are logically divided into the sub-system based on their functionalities.
Below are list of subsystem manged by TIVA:
* Power
* BMS
* HCI
* LED
* Buzzer
* Communication Interface
* UART                   
* Ethernet
* Iridium
* USB
* GPP
* RF SDR
* RF 
* FE
* Power Monitoring
* Sync
* Test module

Once all the tasks are spawned they initializes the communication medium and waits for the further instruction.
Big Brother than start with the POST test. This test serves two purpose for the Open cellular.
 * Checks the available devices and does the electrical check-up.
 * Takes care of power on sequencing.

Each sub-system is responsible for updating its power on health status to the Flash derive so that it can be reported to OC operator on a failure. 
**** ****
**POST** 

POST test is started by Big brother with the power on of TIVA micro controller. It begins by spawning of the task intended to get devices available under each subsystem and their status.

[[images/SubSystems.png]] 

**Figure 1: OpenCellular Subsystems**


**Note:** S* refer to the sequence in which each subsystem is powered on and initialized. S1, S2, S3 refer to subsystem which is initialized first, second, third and so on respectively.
** **

**How POST Works**:

POST task sends a message to each subsystem regarding initiating the POST. Each subsystem than finds the devices available for it and checks for the states of each device connected to it. This check-up includes reading temperature sensor, INA sensors and power good signals if present. Based on all these values state of the device and subsystem is defined. Subsystem updates the POST results to the flash drive once all the check are performed and move the state of subsystem from POST  to Initialized. After this it updates the POST task with the results so that it can start the POST test for the next subsystem. All the POST test are performed in sequences so that power sequencing of the OpenCellular can be controlled every time system boots up.

Below is the Sequence diagram which is followed while boot up of the Open cellular. 

  [[images/PostSequence.png]] 

**Figure 2: OpenCellular POST Sequence**

**POST Execute Message:**

POST execute message for subsystem executes POST routine for the subsystem. Once completed it reply back with POST execution status.  

**POST Message:**

POST message is just like any other OCMP message where message type command and action type is specified as POST. This message initiates a POST request for that particular subsystem.

| SOF | FrameLength | Interface | Seq.No. | TimeStamp | Subsystem | ComponentId | MsgType | ActionType | ParameterInfo | Return Status(Payload) |
| :--:| :----------:| :----------: | :----------: |  :----------: |  :----------: |  :----------: |  :----------:|  :----------:|  :----------: |  :----------: |
| 0xFF     | 0x00 | 0x00 | 0x00 to 0xFFFFFFFF | 0x00 to 0xFFFFFFF(epoch time) | SYSTEM | ALL | POST | ACTIVE | 0x00 | 0xFF |
                                                  
**POST Reply Message:**

POST reply message is sent by the subsystem to the big brother task so as to let him know about the POST results and subsystem state to decide on the system state. 

| SOF | FrameLength | Interface | Seq.No. | TimeStamp | Subsystem | ComponentId | MsgType | ActionType | ParameterInfo | Return Status(Payload) |
| :--:| :----------:| :----------: | :----------: |  :----------: |  :----------: |  :----------: |  :----------:|  :----------:|  :----------: |  :----------: |
| 0xFF     | 0x00 | 0x00 | 0x00 to 0xFFFFFFFF | 0x00 to 0xFFFFFFF(epoch time) | SYSTEM | ALL | POST | ACTIVE | 0x00 | Status Ok |

**** ****

**Handling Post failures:**

All the POST failures correspond the failures in a one or many subsystem. So if any subsystem fails to complete a POST or is not able to initialize the devices as mentioned in POST sequence than that subsystem will be kept under reset/power off state till any further OpenCellular operator intervention. Meanwhile POST will keep executing for all other subsystems. OpenCellular operator can send a CLI command to fetch POST logs to analyse what kind of failure has happened. 
Below is the message frame transmitted to Big brother by subsystems on any failure which happen during POST:  


| SOF | FrameLength | Interface | Seq.No. | TimeStamp | Subsystem | ComponentId | MsgType | ActionType | ParameterInfo | Return Status(Payload) |
| :--:| :----------:| :----------: | :----------: |  :----------: |  :----------: |  :----------: |  :----------:|  :----------:|  :----------: |  :----------: |
| 0xFF     | 0x00 | 0x00 | 0x00 to 0xFFFFFFFF | 0x00 to 0xFFFFFFF(epoch time) | SYSTEM | ALL | POST | ACTIVE | 0x00 | Status OK |	
										
	
**Updating POST result:**

POST result are updated by subsystem in the flash drive so these can be submitted to OpenCellular operator in case of failures. All the results are updated in csv format.
Each subsystem appends its result to POST results.
Example of the table which will be stored in flash drive after POST.

| Subsystem   | Device SNo | Bus |  Address | Device ID | Manufacture ID | Post Code | Device Name |
| :---------: | :---------:|:---:| :------: | :-------: | :------------: | :-------: |:----------: |
| SYSTEM |     1      |  7  |    NA    |    A0     |     NA    | POST_DEV_CFG_DONE | EEPROM Inventory |
| SYSTEM |  2  |  7  |	NA    |   A1     |  NA	| POST_DEV_CFG_DONE | 	EEPROM Serial No. |
| SYSTEM |  3  |  7  |	NA    |   A1     |  NA	| POST_DEV_CFG_DONE | 	SPI Flash. |
| POWER  |  1  |  0  | 0x68 |    NA      |    NA    | POST_DEV_CFG_DONE |	Lithium Ion battery | 
| POWER	 |  2  |  0  | 0x68 |	 NA      |    NA    | POST_DEV_CFG_DONE |	Lead Acid battery |
| POWER	 |  3  |  1  |	0x1C |	0x02   | 0x1131	| POST_DEV_CFG_DONE |	Lithium Ion battery Temp Sensor |
| POWER	 |  4  |  1  |	0x18 |	0x02   | 0x1131	| POST_DEV_CFG_DONE | 	Lead Acid battery Temp Sensor |
| POWER	 |  5  |  8  |	0x2F |  NA     |  NA 	| POST_DEV_CFG_DONE | 	PSE |
| POWER	 |  6  |  NA |	NA   |	NA     |  NA    | POST_DEV_CFG_DONE |	PD |
| BMS	 |  1  |  5  |  NA   |	NA     |  0x02  | POST_DEV_CFG_DONE |	TIVA Info | 
| BMS	 |  2  |   1  |	0x19 |	0x02   | 0x1131	| POST_DEV_CFG_DONE | 	TIVA Temp sensor |
| BMS	 |  3  |   6  |	0x40 |	0x0226 | 0x5449	| POST_DEV_CFG_DONE | 	TIVA INA 226 Sensor |
| GPP	 |  1  |   1  |	0x1A |	0x02   | 0x1131	| POST_DEV_CFG_DONE |	x86 Temp sensor |
| GPP	 |  2  |   1  |	0x1D |	0x02   | 0x1131	| POST_DEV_CFG_DONE |	PMIC Temp sensor |
| GPP	 |  3  |   6  |	0x44 |	0x0226 | 0x5449	| POST_DEV_CFG_DONE |	x86 INA 226 Sensor |
| GPP	 |  4  |   6  |	0x45 |	0x0226 | 0x5449	| POST_DEV_CFG_DONE |	mSATA INA 226 Sensor |
| RF SDR |  1  |   3  |	0x1A |	0x02   | 0x1131	| POST_DEV_CFG_DONE |	SDR FPGA Temp sensor |
| RF SDR |  2  |   4  |	0x44 |	0x0226 | 0x5449	| POST_DEV_CFG_DONE |	FPGA INA 226 Sensor |
| RF FE	 |  1  |   3  |	0x18 |	0x02   | 0x1131	| POST_DEV_CFG_DONE |	CH1 Temp sensor |
| RF FE	 |  2  |   4  |	0x44 |	0x0226 | 0x5449	| POST_DEV_CFG_DONE |	CH1 INA 226 Sensor |
| RF FE	 |  3  |   3  |	0x1F |	0x02   | 0x1131	| POST_DEV_CFG_DONE |	CH2 Temp sensor |
| RF FE	 |  4  |   4  |	0x44 |	0x0226 | 0x5449	| POST_DEV_CFG_DONE |	CH2 INA 226 Sensor |
| Sync	 |  1  |   7  |	0x45 |	0x0226 |0x5449	| POST_DEV_CFG_DONE |	CH2 INA 226 Sensor |
| Test Module  |   1  | NA   |	NA   | 	 NA    |   NA	| POST_DEV_CFG_DONE |	2G Module |
| OBC    | 1   |   7  |	 NA    |	 NA     |   NA     | POST_DEV_CFG_DONE | Iridium module |	 

**Table 1: POST Results**
 
**Note:** Info regarding OC serial number and RF boards still needs to be added to above table.
 
**LED codes (for all 14 LEDs on Connect-1)**

LED will be in circulating green for the boot-up process if anything fails based on the failure LED will be turned in flashing red colour. For example it there is x86 failure left side will be stable red or if there is radio failure than right side of LED board will be stable red. 
            
| # | SYSTEM STATUS | LED STATUS | LED COLOR |
| :--:| :----------:| :----------: | :----------: |
| 1	| System Boot |	ALL LED's | Circulating 	GREEN |
| 2	| Failed in   reading OC ID |	1st   LED |	RED |
| 3	| POST Failure for Power Subsystem |	2nd   LED |	RED |
| 4	| POST Failure for BMS Subsystem |	3rd   LED |	RED |
| 5	| POST Failure for Gossiper Subsystem |	4th   LED |	RED |
| 6	| POST Failure for GPP Subsystem |	5th   LED |	RED |
| 7	| POST Failure for RF SDR Subsystem	 | 6th   LED |	RED |
| 8	| POST Failure for RF FE Subsystem |	7th   LED |	RED |
| 9	| POST Failure for WD Subsystem |  8th  LED	| RED |
 
**Table 2: LED Codes**

**Beep Codes**

Beep codes are used by OpenCellular during POST to report certain system errors. If there is any failure juts reboot the OpenCellular and keep a close note on the beep counts. 

| # | Beep Code | Description |
| :--:| :----------:| :----------: |
| 1 | 1 Long tone |	Flash/EEPROM detect failure |
| 2 | 2 Long tone |	Core boot failure RAM/ROM stage |
| 3 | 3 Long tone |	Failed in loading kernel |
| 4 | 4  Long tone |	OC Application start up failed. |
| 5 | 5 Long tone  |	Intel Power Good failure. |
| 6 | 6 Long tone |	Ethernet communication failure |
| 7 | 7 Long tones |	RF initialization failure. |
| 8 | 2 Short tone |	Successful boot. POST complete |

**Table 3: Beep Codes**

Long Tone: 1 sec duty cycle
Short beep: 500 mSec duty cycle.
Note: Duty Cycle values might change.

After POST execution data retrieval
Data for the POST can retrieved by sending a simple OCMP command message which will transmit data in the form of packets of 64 bytes.
