# Overview: 
**Introduction:** *occli* is an interactive command line utility and part of Opencellular OC-SDR platform host software running on AP(Intel Baytrail for OC-SDR).
Procedure to build this software can be referred from section "Building OC Host Software" from Opencellular setup guide wiki page.

*occli* is used to communicate from host application processor (AP) to Embedded controller (EC-TIVA). It is developed to provide user the capability to set the configuration parameters, get the various status parameters, checking alert notifications and also sending commands to control various devices on the boards across different subsystems.   

**Pre-requisite:** Latest version of OpenCellular host sw is installed on the OC-SDR.  Currently this has been tested with Ubuntu 14.04.5 64-bit LTS. 

**Installation of Host SW Application**  
OpenCellullar host application runs on AP Intel Baytrail processor. It consists of 2 executables, i) middleWare (ocmw) and command line application(occli). 
Host application code can be downloaded from the github **https://github.com/markhor/OpenCellular.git**
	
1.  Copy OpenCellular/OCWare/host to OC-SDR GBC AP host Processor.  
2.  Install the editline library by running the command sudo apt-get install libedit-dev.   
3.  Run the command, sudo make clean;make  
4.  Navigate to the bin directory, cd OpenCellular/OCWare/host/bin  
5.  Below 5 executables will be available in bin directory:  

		1. ocmw_eth - This is ocmw application to communicate to EC through Ethernet interface 

		2. ocmw_uart - This is ocmw application to communicate to EC through UART interface  

		3. ocmw_usb - This is ocmw application to communicate to EC through USB interface  

		4. occli - This is cli application to run the commands in interactive shell mode  

		5. occmd - This is cli application to run the commands in direct commandline mode  

**Execution of Host SW Application**  

1. To start host sw, user needs to start *ocmw* first. Based on the interface to be used as uart/usb/ethernet, relevant application *ocmw_usb/ ocmw_uart/ocmw_eth* needs to be started in one command window.

Please check below image as example of ocmw start and waiting for the messages from occli.

[[images/occli_ocmw_01.PNG]]   


2. *occli* can be invoked by running *./occli* from the /home/oc/host/OCWARE/ocmw folder in msata. 
If the code is directly built on msata, this can be found in directory - OpenCellular-master/software/OCWare/host/bin/. Once invoked occli will enter into the interactive OpenCellular shell.  

*occmd* is a similar utility like occli which can be used to execute the same commands directly from the Linux shell itself.   

Example for occli:   

[[images/occli_ocmw_success.png]]  

Example for occmd:  

[[images/occmd_ocmw.png]]  
				
3. Once occli or occmd sends message, details will be printed on ocmw console indicating message request received from occli and response received from EC. 

Please check below example.

[[images/occli_ocmw.PNG]] 

4. occli has 3 possible return codes - success/ failure /timeout.
Based on the request sent by occmd, firmware responds based on the transaction status. 

Please check below examples:

[[images/occli_success_01.png]] 

[[images/occli_failure.PNG]] 

[[images/occli_timeout_01.png]] 

## Subsystems of OC-SDR:   

Communication between host and firmware is based on OCMP message protocol. Details can be found in wiki -OCMP.
Below section will give usage details of these different messages for various HW components on OC-SDR platform.

This HW platform is divided into multiple subsystems and components as logical division based on the functionality and keep the software modular.
 
| Subsystem | Components |
| :--------: | :--------: |
| SYSTEM | ALL |
| BMS | EC (TIVA) |
| GPP | AP (INTEL) |
| GPP | MSATA |
| SDR | FPGA |
| SDR | FX3 |
| SDR | ALL |
| RF | CH1 SENSOR |
| RF | CH2 SENSOR |
| RF | CH1 FRONT END |
| RF | CH2 FRONT END |
| RF | ALL |
| POWER | EXTERNAL BATTERY(LEAD ACID) |
| POWER | INTERNAL BATTERY(LION) |
| POWER | PSE |
| POWER | PD |
| POWER | ALL |
| SYNC | GPS |
| SYNC | TEMP SENSOR |
| SYNC | ALL |
| OBC | IRIDIUM |
| HCI | LED |
| HCI | BUZZER |
| TESTMODULE| 2GSIM |
| TESTMODULE| ALL |
| ETHERNET | PORT0 |
| ETHERNET | PORT1 |
| ETHERNET | PORT2 |
| ETHERNET | PORT3 |
| ETHERNET | PORT4 |
|DEBUG | I2C |
|DEBUG | EC |
|DEBUG | FE |
|DEBUG | GBC |
|DEBUG | LED |
|DEBUG | SDR |
|DEBUG | SYNC |
|DEBUG | ETHERNET |

## SYSTEM   

System represents the overall OpenCellular OC-SDR platform. Overall system level configurations like mac address, serial info are available under system for read/write.

##### Example commands:
  
	To write the configuration ->  system.comp_all.config.eeprom_mac.address.set B0-83-FE-87-4F

	To read the configuration  ->  system.comp_all.config.eeprom_mac.address.get

	To read the status         ->  system.comp_all.status.eeprom_sid.gbcboardinfo.get

	To get the alerts          ->  TBD in next release
			     	  
    To reset the System        ->  system.comp_all.reset
					 
	To post the subsystem      ->  system.comp_all.post.enable.set
                               ->  system.comp_all.post.results.get

	From the above commands,	
			set, get are action type for config/status
                    enable, reset are action type for command
			config, status, command and post are Message type  
			system is Subsystem  
			comp_all is Components
                    eeprom_mac and eeprom_sid are subcomponent    
			address, gbcboardinfo are parameters        

##### Example of retrieving Alert command
TBD in the next release

##### Below table show the details for SYSTEM components and it's respective parameters.

[[images/occli_system_01.PNG]]  

## BMS  

BMS subsystem contains only one component as EC (TIVA) microcontroller. EC has two current sensors and 1 temperature sensor connected to measure current consumption and temperature.   

##### Example commands:  

	To write the configuration      ->  bms.ec.config.temp_sensor1.lowlimit.set -20   
	It will return Success if the parameter is successfully set and 
        Failed if the parameter is not successfully set.    
	
	To read the configuration       ->  bms.ec.config.temp_sensor1.lowlimit.get  
	It will return the value configured for the parameter.  
	
	To read the status              ->  bms.ec.config.current_sensor1.currlimit.get  
	It will return the current value read from parameter.  
	
	To check the UART communication ->  system.comp_all.echo
	It will return Success if the UART link is fine and Failed if it's not.  
		
	From the above commands,	
			set, get are action type for config/status  
			config, status, command are Message type  
			bms is Subsystem  
			ec is Component 
                    temp_sensor1 and current_sensor1 are subcomponent
			lowlimit, currlimit and echo are parameters
									
##### Below table show the details for BMS components and it's respective parameters.

[[images/occli_bms_params_01.PNG]]   


## GPP    

GPP subsystem comprises of 2 components- AP (INTEL Baytrail) host processor and mSATA hard disk. There is one current sensor and three temperature sensors located near to AP host processor to measure temperature and current consumption. Similarly mSATA device has current sensor located nearby.   

##### Example commands:
  
	To write the configuration    ->  gpp.ap.config.temp_sensor1.critlimit.set 90

	To read the configuration     ->  gpp.ap.config.temp_sensor1.critlimit.get

	To read the status            ->  gpp.msata.status.current_sensor1.busvoltage.get	  

	To reset the GPP AP component ->  gpp.ap.reset 					 
	
	From the above commands,	
			set, get are action type for config/status
                    reset is action type for message type command   
			config, status, command are Message type 
			gpp is Subsystem  
			ap and msata are Components 
                    temp_sensor1 and current_sensor1 are subcomponents
			critlimit and busvoltage are parameters    

##### Below tables show the details for GPP components and their respective parameters.

[[images/occli_gpp_params_01.PNG]]  

[[images/occli_gpp_params_02.PNG]]  

## SDR  

SDR subsystem is the module to do baseband processing which includes transceiver and FPGA. This subsystem is connected to GBC through FX3 interface on USB2.0 and 3.0. FPGA has one current sensor and temperature sensor located to measure current and temperature.  

##### Example commands:  
	To write the configuration ->  sdr.fpga.config.current_sensor1.currlimit.set 200
      
	To read the configuration  ->  sdr.fpga.config.current_sensor1.currlimit.get 

	To read the status         ->  sdr.fpga.status.current_sensor1.power.get	  

	To reset the SDR subsystem ->  sdr.comp_all.reset  	
	
	To reset the SDR FX3       ->  sdr.fx3 reset    
	
	From the above commands,	
		    set, get are action type for config/status
                reset is action type for message type command   
		    config, status, command are Message type 
		    sdr is Subsystem  
		    fpga, fx3 are Component  
                current_sensor1 is subcomponent  
		    currlimit and power are parameters  	 

##### Below tables show the details for SDR components and their respective parameters.

[[images/occli_sdr_params_01.PNG]]  

[[images/occli_sdr_params_02.PNG]]
  
## RF  

RF subsystem is the RF fronted which has transmit and receive chain components. This has 2 TX-RX chains to configure band switch, TX/RX digital attenuation and PA enable/disable controls. It also has directional coupler to measure forward and reverse power for each chain. Additionally, each Chain has current and temperature sensors located close to PA to measure current and temperature. 

##### Example commands:  
	To write the configuration           ->  rffe.ch1_sensor.config.temp_sensor1.highlimit.set 75     
      
	To read the configuration            ->  rffe.ch1_sensor.config.temp_sensor1.lowlimit.get

	To read the status                   ->  rffe.ch2_sensor.status.current_sensor1.shuntvoltage.get

	To write the front end configuration ->  rffe.ch1_fe.config.ch1_band.band.set 9 
 
	To read the front end configuration  ->  rffe.ch1_fe.config.ch1_band.band.get     

	To read the front end status         ->  rffe.ch2_fe.status.power.reverse.get  

	To reset the RF front end            ->  rffe.comp_all.reset 	
	
	To enable the front end              ->  rffe.ch1_fe.enable 
	It will enable the RF Chain-1  

	To disable the front end             ->  rffe.ch2_fe.disable   
	It will disable the RF Chain-2   
								
	
	From the above commands,	
		set, get are action type for config/status
            enable, disable and reset are action type for message type command   
		config, status, command are Message type  
		rffe is Subsystem  
		ch1_sensor, ch2_sensor, ch1_fe, ch2_fe  are Components    
            temp_sensor1, current_sensor1 and ch1_band are subcomponents
		highlimit, lowlimit, shuntvoltage, band and reverse are parameters  

##### RF Front end: 

Current OC-SDR platform is designed for GSM900, so band is default set to 8.
ARFCN value is set default to 51.
Tx Attenuation range is 0 to 61. Here value 60 means front end Tx attenuation is set at 30.
Rx Attenuation range is 0 to 31. Here value 20 means front end Rx attenuation is set at 10.

##### Below tables show the details for RF components and their respective parameters.

[[images/occli_rf_params_01.PNG]]  

[[images/occli_rf_params_02.PNG]]  

[[images/occli_rf_params_03.PNG]]  

[[images/occli_rf_params_04.PNG]]  

[[images/occli_rf_05.PNG]]  

## POWER  
There are four ways to power the OC_SDR device. They are Auxillary power cable, Internal battery (Lithium Ion battery), External battery (Lead Acid battery)and Power-Over-Ethernet (POE).   

##### Example commands:  
	To write the configuration ->  power.leadacid.config.battery.batteryCurrentLow.set 10351

	To read the configuration  ->  power.leadacid.config.battery.batteryCurrentLow.get

	To read the status         ->  power.lion.status.battery.inputVoltage.get

    To reset the Power PSE     ->  power.pse.reset 

    From the above commands,	
		set, get are action type for config/status
            reset is action type for message type command   
		config, status, command are Message type
		power is Subsystem  
		leadacid, pse and lion are Components   
            battery is subcomponent
		batteryCurrentLow and inputVoltage are parameters 	
	
##### Below tables show the details for POWER components and their respective parameters.  

[[images/occli_power_params_01.PNG]]

[[images/occli_power_params_02.PNG]]

[[images/occli_power_03.PNG]]

## SYNC   

SYNC has a LTE-Lite module which takes GPS clock as reference clock and provides it to SDR. This also has a temp sensor attached to sync board

##### Example commands:
  
	To write the configuration  ->  sync.sensor.config.temp_sensor1.lowlimit.set -23

	To read the configuration   ->  sync.sensor.config.temp_sensor1.lowlimit.get

	To read the status          ->  sync.gps.status.gps_lock.get  

	To reset the SYNC subsystem ->  sync.comp_all.reset					 
	
	From the above commands,	
		set, get are action type for config/status
            reset is action type for message type command   
		config, status, command are Message type 
		sync is Subsystem  
		sensor and gps are Components   
            temp_sensor1 is subcomponent 
		lowlimit, gps_lock are parameters    


##### Below table show the details for SYNC components and their respective parameters. 

[[images/occli_sync_params_01.PNG]]  


## OBC 
OBC has an Iridium module mostly used to communicate wit OC-SDR if any issue has happened on back-haul. This will provide a minimal info about the state of the system for helping operator to debug the issue.

##### Example commands:
  
	To read the status         ->  obc.iridium.status.registration.get					 
	
    To reset the OBC subsystem ->  obc.iridium.reset

	From the above commands,	
		get is action type for status 
		status, command are Message type 
		obc is Subsystem  
		iridium is Component    
		registration is parameter     

##### Below table show the details for OBC components and their respective parameters.

[[images/occli_obc_01.PNG]]  

## HCI 
HCI controls LED and buzzer based on the states of the system.

##### Example commands:
  
	To read the status                       ->  hci.led.status.temp_sensor1.temperature.get  

    To set the hci led with different colour ->  hci.led.fw.set 0/1/2
					 
	From the above commands,	
		get is action type for status
            enable, disable and reset is action type for message type command   
		status, command are Message type  
		hci is Subsystem  
		led is Component    
            temp_sensor1 and fw are subComponent
		temperature is parameter
       

##### Below tables show the details for HCI component and it's respective parameters. 

[[images/occli_hci_01.PNG]]  

## TestModule
Test Module is gsm UE simulator and used for testing base-band functionality for in-house testing/debugging.

##### Example commands:
  
	To read the status                ->  testmodule.2gsim.status.cellid.get

    To disconnect the 2G network      ->  testmodule.2gsim.disconnect_nw

    To connect the 2G network         ->  testmodule.2gsim.connect_nw

    To answer the call                ->  testmodule.2gsim.answer

    To hang the call                  ->  testmodule.2gsim.hangup

    To dial mobile number             ->  testmodule.2gsim.dial 9789799425

    To snd sms                        ->  testmodule.2gsim.send 9789799425 hi

    To reset the testmodule subsystem ->  testmodule.comp_all.reset					 
	
	From the above commands,	
		get is action type for status
            disconnect_nw, connect_nw, answer, hangup, dail, send and reset is action type for message type command   
		status, command are Message type 
		testmodule is Subsystem  
		2gsim is Component    
		cellid is parameter
       

##### Below table show the details for TESTMODULE components and their respective parameters.

[[images/occli_testmodule_01.PNG]]  

## Ethernet  
In Opencellular OC_SDR platform, Ethernet SW subsystem consists of one 5-port Marvell switch (88E6071H). Purpose of this Marvell switch is to connect AP & EC to external ethernet network over two RJ-45 ports.  

Total of 5 MDI ports of 88E6071H is connected to:  

Port - 0: EC TM4C1294NCPDT  
Port - 1: PSE: RJ-45  
Port - 2: PD: RJ-45   
Port - 3: AP through Springville MDI to PCI-E Bridge  
Port - 4: Not connected  

##### Example commands:  
	To write the configuration     ->  ethernet.port1.config.speed.set 1   
 
	To read the configuration      ->  ethernet.port1.config.speed.get

	To read the status             ->  ethernet.port1.status.link_up.get  

    To reset the ethernet port0    ->  ethernet.port0.reset
	                               ->  ethernet.port1.reset
                                   ->  ethernet.port2.reset
                                   ->  ethernet.port3.reset 
                                   ->  ethernet.port4.reset

    To enable packet generator     ->  ethernet.port1.en_pktGen 8374

    To disable packet generator    ->  ethernet.port4.dis_pktGen

    To enable loopBack             ->  ethernet.port2.en_loopBk 0

    To disable loopBack            ->  ethernet.port3.dis_loopBk 0

    From the above commands,	
		set, get are action type for config/status
            reset is action type for message type command   
		config, status, command are Message type  
		ethernet is Subsystem  
		port0, port1, port2, port3 and port4 are Component    
		speed, link_up are parameter   	
            reset, en_loopBk, dis_loopBk, en_pktGen and dis_pktGen are commands 

##### Below table show the details for ETHERNET components and their respective parameters. 

[[images/occli_ethernet_params_01.PNG]]  

#### Ethernet Enumeration  
| Speed | Link | Duplex|
| :--:| :----------:| :---------------: | 
| 0 = 10Mbps | 0 = Down | 0 = Half Duplex | 
| 1 = 100Mbps | 1 = Up | 1 = Full Duplex |  	 

## Debug 

Debug subsystem does low-level hardware control for I2c and GPIO Ioexpender via CLI.  

##### Example commands:  

	To write the configuration ->  debug.gbc.ioexpanderx71.set 3 1   
	It will return Success if the parameter is successfully set and 
        Failed if the parameter is not successfully set.    
	
	To read the configuration  ->  debug.gbc.ioexpanderx71.get 3  
                               ->  debug.I2C.bus6.get 64 2 5
	It will return the value configured for the parameter.   
		
	From the above commands,	
			set, get are action type for command  
			command is Message type  
			debug is Subsystem  
			I2C and gbc are Component 
                    bus6 is subComponent
			ioexpanderx71 is parameters
								
##### Below tables show the details for debug components and their respective parameters.

[[images/Occli_debug_01.PNG]]  

[[images/Occli_debug_02.PNG]]  	

[[images/Occli_debug_03.PNG]] 

[[images/Occli_debug_04.PNG]] 

## Help Menu on CLI: 
 
As already described that OC-SDR HW platform is divided into multiple subsystems and components to maintain the logical division based on the functionality and keep the software modular. To see how individual subsystem or component is divided (config/status/commands/alerts/post) help manual can be used. 

Below is the usage details of help menu for HW components on OC-SDR platform.

##### Example commands:
  
	To see the subsystem detail ->  subsystem --help  
                                ->  bms --help
    It will display all the component, sub-component, config, status, command, alert and post 
    parameters and their respective action for particular subsystem into tabular format.

    To see the component detail ->  subsystem.component --help  
                                ->  gpp.ap --help
    It will display all the sub-component, config, status, command, alert and post 
    parameters and their respective action for particular component into tabular format.  
					 
    From the above commands,	
		--help is help option
		bms and gpp are Subsystem  
        	ap is Component    

Example for help: 

[[images/Occli_help_01.png]]  

[[images/Occli_help_02.png]]  	

[[images/Occli_help_03.png]] 