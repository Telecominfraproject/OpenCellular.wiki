#OpenCellular System States
This is a draft version which describes about the OpenCellular system states. These states tells about the various transitions through which our base station will through it's lifetime.
We are representing OpenCellular base station states using application software and the platform software. 
Application software mostly executes on the x86 and platform software executes on both x86 and TIVA micro controller. 

OpenCellular base station software constitutes of the two major components:

    1. Application Software
    2. Platform Software
        i.  Firmware
        ii. Host Software
	
##Application Software
Application software consists of the GSM stack related application listed below:

    openbsc
    osmobts
    osmotrx
 
List of the states OC application has:

	1. APP_STATE_INIT
	2. APP_STATE_CONFIG
	3. APP_STATE_ACTIVE
	4. APP_STATE_UPGRADE
	5. APP_STATE_FAULTY
	6. APP_STATE_TERMINATE
	7. APP_STATE_RESET
	
###Application State Diagram

[[images/systemstates/appstatediagram.png]]
	
#### APP_STATE_INIT:
		Application enters into APP_STATE_INIT with the execution of the openbsc and osmobts application. 
		This state mainly initializes the application and make them ready to accept the configuration parameters through vty terminal.   

#### APP_STATE_CONFIG:
		Configuration for GSM network parameters and base station are done in this state.
		GSM configuration is stored in openbsc.cfg and base station config is stored in osmobts.cfg
		These configurations can be done statically using cfg files as listed above or  through vty terminal on run time. This state is followed by the RF front end configuration command for OpenCellular.

### APP_STATE_ACTIVE:
		This state mainly represents transmission state for the base station. Transition to this state from application config state will only happen when we start osmoTRX.  
		This state is followed by the CLI power amplifier enable command for the front end. Once PA are enabled user will be able to camp on to OpenCellular base station.
		
			
#### APP_STATE_UPGRADE:
		TBU

#### APP_STATE_FAULTY:
		This state represents if OpenCellular has faced any kind of the failure and faults in application software. 
		This state might represent config errors too.

#### APP_STATE_TERMINATE:
		When system is trying to reset it's application all the application will be safely terminated by the admin first.

#### APP_STATE_RESET:
		After the safe shutdown application can be restarted or shutdown can be done by admin.
	
##Platform Software
Platform software consist of below applications
    
    1. OC-CLI running on x86
    2. OC-MW running on x86
    3. Firmware running on TIVA C.
 
From list of above application OC-CLI and OC-MW can be part of the OpenCellular base station or an external entity connected to OpenCellular over ethernet or SBD. So Firmware is the major component which control the state of the OpenCellular platform software.
     
States maintained by the Firmware are:

    1. HW_STATE_PWR_ON
    2. HW_STATE_POST
    3. HW_STATE_ACTIVE
    4. HW_STATE_UPGRADE
    5. HW_STATE_FAULTY
    6. HW_STATE_DEGRADED
    7. HW_STATE_FATAL
    8. HW_STATE_RESET

###Firmware State Diagram

[[images/systemstates/firmwarestatediagram.png]]	

#### HW_STATE_PWR_ON:
		Firmware enter into HW_STATE_PWR_ON as soon as it get power from any of the power sources. 
		This states spawn and initiates all the tasks for the firmware.

#### HW_STATE_POST:
		Once all the tasks are spawned OC enters into the HW_STATE_POST. Under this state OC hardware goes under various POST test and then gets initialized to desired configuration required by Operator.
		POST is performed on all the subsystem in sequence. POST logs its  results to EEPROM so that operator can access these logs any time he wants to get result.
		If POST finds a critical failure it might restart your OC system on need basis.

#### HW_STATE_ACTIVE:
		After POST is completed for all the subsystem. BigBrother will move the system state to the active where it can accepts messages from all the interfaces like Ethernet, UART,USB and SBD.
		Operator can choose to do any kind of configuartion for various sensor, RFFE and other devices. 

#### HW_STATE_UPGRADE:
		TBU

#### HW_STATE_DEGRADED:
		As mentioned above fault severity decides what can be the state of OC base station. If OC recevies fault of the minor severity OC moves its state to HW_STATE_DEGRADED.
		Under this state your OC system might still be working but might not with all available features.

#### HW_STATE_FATAL:
		OC enters into this state if it misses the "Keep alive message" from the x86 or form the HW watch dog integrated to MCU. There is no recovery from this state.
		OC will to do a safe shutdown for all the application and firmware resources. 

#### HW_STATE_RESET:
		OC can enter into this state due to number of reasons. These might be failure, firmware upgrade request or User request. 
		System will trigger a reset for individual modules and then for then for the MCU. 	

####NOTE:
We might need to have a layer on top of the application and platform software which will sequence the various commands and will gather status form them to decide further sequence of action.   	