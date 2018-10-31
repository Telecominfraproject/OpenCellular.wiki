# Manufacturing Low Volume Test

## Introduction
This document describes the test procedures for the manufacturing line low volume production. These tests are used to verify the various hardware components on the OpenCellular.
We have grouped theses test cases according to the various hardware components for OC-SDR platform. Few of these groups are listed below.     
1. GBC Test Cases.
2. SDR Test Cases.
3. RF Test Cases.	
3. LED Test Cases.
4. Sync Test cases

## Help Menu
occli supports a help menu and tab completion.  To invoke the menu, run occli and specify a subsystem:

`<subsystem> --help` or `<subsystem.component> --help`

Available subsystems are: bms, gpp, sdr, rffe, power, ethernet, sync, testmodule, obc, hci, system, debug.

## Prerequisite for all the tests:
1. OC-SDR is powered ON by any one of applicable and available power source- Aux, Poe, Internal Battery, External Battery, Solar
2. OC-SDR is up and running.
3. Login to OC-SDR using the credentials [ username: oc , password: 123 ]
4. Open a terminal on the Ubuntu OS.
5. Switch to root user [ sudo -s ] , [ password: 123 ]
6. Tests can be executed as ‘root’ user or as ‘oc’ user with sudo prefixing all the commands.
7. Build binaries and place in known location, e.g. **cd ~/oc/host/bin**
8. Execute ocmw_uart, **sudo ./ocmw_uart**
9. Open another terminal using above steps 3 to 5.This terminal will be used for executing Manufacturing Line Test cases.

## GBC Test Cases:
**Test Case ID:** TC_GBC_01  

**Test Name:** Check Coreboot version  

**Prerequisite:**  
None  

**Description:**         
This test case is used to check the Coreboot version flashed in the SPI NOR flash of the OC-SDR Intel Baytrail processor. Coreboot version has to be logged as a part of the Manufacturing test to confirm we are using the right version of the coreboot.
  
**Test Steps**  
1. Run the command, **dmidecode -t BIOS**         
[[images/manual/TC_GBC_01_01.png]]           
From the result of the above command, coreboot version is coreboot-4.4-577-g533e6ca-dirty       

**Test Result**  
Coreboot version is successfully verified. If the version shown is different than the mentioned, the coreboot file may not be the latest and proper one. This needs to be verified. 
	
*** ***	

**Test Case ID:** TC_GBC_02  

**Test Name:** Check mSATA storage capacity, vendor, speed  

**Prerequisite:**  
None  

**Description:**                 
This test case is used to confirm the memory part used by the OpenCellular.
Logs the info like device model, serial number, user capacity and SATA version. 

**Test Steps**  
1. Run the command, **smartctl -i /dev/sda**
2. Optionally run the command, **smartctl -i /dev/sda -P showall**

[[images/manual/TC_GBC_Msata.png]]       


**Test Result**  
mSATA storage capacity, speed successfully verified.  

*** ***

**Test Case ID:** TC_GBC_03  

**Test Name:** Check UART link between Intel- TIVA  

**Prerequisite:**  
None  

**Description:**                                      
This test case tests the UART link between Intel host and TIVA MCU by just sending a OCMP packet over an UART HW interface and receiving the reply back from TIVA MCU. If reply is received for the OCMP packet it considers UART link to be fine and display as a success. 

**Test Steps**   
1. Navigate to the directory, **cd ~/oc/host/bin**  
2. Run the command, **./occmd system.comp_all.echo**            
[[images/manual/TC_GBC_05_01.png]]       
From the result of the above command, echo.system : Success signifies UART link between Intel- TIVA is up.  

Here possible return codes from occmd are success, failure or timeout. If there is no response from TIVA within 10 sec, OCCMD displays timed out message indicating some error in communication.


**Test Result**  
UART link between Intel- TIVA verified successfully.  If any failure or timeout is observed, please check HW UART link connection.

*** ***	
  
**Test Case ID:** TC_GBC_04  

**Test Name:** PSE Port (Port B RJ45): Link Status, Speed  

**Prerequisite:**  
Ethernet should have configured in the board with a valid network address.

**Description:**                          
This test case is required to test the ethernet link status for the PSE port connected to switch on GBC.
This is connected to one external RJ45 (Port 2) of the marvel switch. 

**Test Steps**  
1. Navigate to the directory, **cd ~/oc/host/bin**  
2. Run the command, **./occmd ethernet.port2.status.speed.get**  
3. Run the command **./occmd ethernet.port2.status.link_up.get**  
4. Run the command **./occmd ethernet.port2.status.duplex.get**  

**Note:**  
Please refer Appendix D for Ethernet enumeration. 
PSE port should be up with 100 Mbps in full duplex mode. 

**Test Result**  
PSE Port Link Status and Speed are verified successfully.  If the results are not as expected, please confirm HW connection. All links need to be up with 100Mbps.
	
*** ***	

**Test Case ID:** TC_GBC_05  

**Test Name:** PD Port (Port A: RJ45): Link Status, Speed  

**Prerequisite:**  
1. Ethernet should have configured in the board with a valid network address         

**Description:**                                   
This test case is required to test the ethernet link status for the PD port connected to switch on GBC.
This is connected to one external RJ45 (Port 1) of the marvel switch. 

**Test Steps**  
1. Navigate to the directory, **cd ~/oc/host/bin**  
2. Run the command, **./occmd ethernet.port1.status.link_up.get**  
3. Run the command **./occmd ethernet.port1.status.speed.get**  
4. Run the command **./occmd ethernet.port1.status.duplex.get**  

**Note:**  
Please refer Appendix D for Ethernet enumeration.  
PD port should be up with 100 Mbps in full duplex mode. 

**Test Result**  
PD Port Link Status and Speed are verified successfully. If the results are not as expected, please confirm HW connection. All links need to be up with 100Mbps.

*** ***	

**Test Case ID:** TC_GBC_06  

**Test Name:** Identify devices present on I2C bus on Intel- PMIC, Springville, Temperature sensors  

**Prerequisite:**  
Linux utility i2c-i801 is required to be installed. Run the command, **modprobe i2c-i801**  
It will load the i2c-i801 module.

**Description:**                                        
This test case is used to list the devices connected to x86 on the I2C bus. For OpenCellular, we currently have PMIC, Springville Ethernet controller i210 and Temperature sensors connected to I2C.
 
**Test Steps**  
1. Run the command, **i2cdetect -y 9**          
[[images/manual/TC_GBC_04_01.png]]           
From the result of the above command,
08 and 30 indicates the presence of GBE-PHY-1 I2C interface  
4c indicates the presence of ADT7481 temperature sensor  --(In Rev C, this will indicate SE98 temperature sensor)
50 indicates the presence of DDR3 DIMM-0 SPD memory  
3. Run the command, **i2cdetect -y -r 0**              
[[images/manual/TC_GBC_04_02.png]]  
From the result of the above command,  
5e indicates the presence of PMIC  

**Test Result**  
Devices present on I2C bus on Intel- PMIC, Springville, Temp sensors successfully verified. If any of these are not listed, please check I2C bus connection for Intel to troubleshoot. 

*** ***


**Test Case ID:** TC_GBC_07  

**Test Name:** Show list of power sources' status  

**Prerequisite:**  
None  

**Description:**                                         
This test case list all the power sources present to OpenCellular OC-SDR platform and mark the active source as a primary power source.
OpenCellular can have a number of power sources like Solar or Auxiliary, POE, External Battery and Internal Battery. If resources are available they will be marked as 'Available' otherwise 'Not Available'. If the resource is getting used it will be marked as 'Primary'. HW is having power logic module which controls the switching of the power sources based on the availability and priority defined.
   
**Test Steps**  
1. Navigate to the directory, **cd ~/oc/host/bin**  
2. Run the command, **./occmd power.pse.status.detection.get**   
3. Switch the power sources and run step 2 again to confirm if power sources switching is happening correctly as per the table defined.

**Note:**
Aux is Primary power source, External battery and Internal battery are available power source  

**Test Result**  
List of power sources' status verified successfully.  

*** ***

**Test Case ID:** TC_GBC_08  

**Test Name:** Check device presence of LED, Sync, temp sensor, current monitor connected to TIVA-I2C  

**Prerequisite:**  
None  

**Description:**                                            
This test case list the various devices present under the TIVA MCU with the POST status code. List of all devices present on the OpenCellular is added to EEPROM. Based on this list MCU executes the POST test. After execution it sends the list of device present, faulty or missing to the CLI.
 
**Test Steps**  
1. Navigate to the directory, **cd ~/oc/host/bin**  
2. Run the command, **./occmd system.comp_all.post.enable.set**  
3. Run the command, **./occmd system.comp_all.post.results.get**  

**Test Result:**  
I2C device presence is verified successfully.  

*** ***

**Test Case ID:** TC_GBC_09  

**Test Name:** Check UART link between TIVA-2G board  

**Prerequisite:**  
None 

**Description:**                                          
This test case tests the UART link from MCU to the 2G  Module.

**Test Steps**  
1. Navigate to the directory, **cd ~/oc/host/bin**  
2. Run the command, **./occmd testmodule.2gsim.status.mfg.get**  

**Test Result:**  
If this manufacturing id is displayed properly, it confirms 2G test module is up successfully and it is accessible through UART link.  

*** ***

**Test Case ID:** TC_GBC_10 

**Test Name:** Monitor temperature sensor on GBC board  

**Prerequisite:**  
None  

**Description:**                                          
This test case read the temperature sensor temp readings from various modules on GBC. 

**Note:**
Temperature limits for different components are tabulated in the appendix A. Values read from the sensors can be compared with the values given in Appendix A.  All temperature values are measured here in °C (degree Celsius). Temperature measuring point is given below in the table.	  

| S. No | Ref. Des. of Temp sensors | Components |
| :--:| :----------:| :---------------: |
| 1 | U211 | Tiva Controller| 
| 2 | U212 | Intel processor| 
| 3  | U215 | Intel processor| 
| 4 | U210 | Lead-Acid Battery Charger| 
| 5  | U213 | Lithium Ion Battery Charger|   
		
**Test Steps**  
1. Navigate to the directory, **cd ~/oc/host/bin**  
2. Run the command, **./occmd bms.ec.status.temp_sensor1.temperature.get**                        
3. Run the command, **./occmd gpp.ap.status.temp_sensor1.temperature.get**          
4. Run the command, **./occmd gpp.ap.status.temp_sensor2.temperature.get**  
5. Run the command, **./occmd power.leadacid_sensor.status.temp_sensor1.temperature.get**  
6. Run the command, **./occmd power.lion.status.battery.dieTemperature.get**  
                       
**Test Result**  
Temperature values of different GBC components successfully verified.  

*** ***	
	
	

**Test Case ID:** TC_GBC_11  
**Test Name:** Monitor current on GBC  
**Prerequisite:**  
None  

**Description**
This test case monitor power rails for the various modules and reports the current value for each.
 
**Note:**
Current limits and Voltage limits for different components tabulated in Appendix B and C. Current values read from the sensors can be compared with the values given in Appendix B. All current values are measured here in mA (milli Ampere).
Voltage values can be compared with the min and max voltage values in the Appendix table C.  

**Test Steps**  
1. Navigate to the directory, **cd ~/oc/host/bin**  
2. Run the command,  **./occmd bms.ec.status.current_sensor1.current.get**  
3. Run the command,  **./occmd bms.ec.status.current_sensor1.busvoltage.get**  
4. Run the command,  **./occmd bms.ec.status.current_sensor1.shuntvoltage.get**  
5. Run the command,  **./occmd gpp.ap.status.current_sensor1.current.get**  
6. Run the command,  **./occmd gpp.ap.status.current_sensor1.busvoltage.get**  
7. Run the command,  **./occmd gpp.ap.status.current_sensor1.shuntvoltage.get**  
8. Run the command,  **./occmd gpp.ap.status.current_sensor1.power.get**  
9. Run the command,  **./ occmd gpp.msata.status.current_sensor1.current.get**                       
10. Run the command,  **./ occmd gpp.msata.status.current_sensor1.busvoltage.get**  
11. Run the command,  **./ occmd gpp.msata.status.current_sensor1.shuntvoltage.get**  
12. Run the command,  **./ occmd gpp.msata.status.current_sensor1.power.get**  

**Test Result**  
Current values of different GBC components successfully verified.  

*** ***	
		
## SDR Test Cases:  

**Test Case ID:** TC_SDR_01  

**Test Name:** Write/Read FPGA EEPROM for VID and PID  

**Description**
This test case allows us to program and VID and PID for the SDR and then confirm same by reading it using lsusb command. 

**Prerequisite:**   
1. uhd driver should be present in the OC-SDR BTS.  

**Test Steps**  
1. Navigate to the utils directory, **uhd/host/build/utils/**   
2. Run the command **./b2xx_fx3_utils --init-device --pid=0x0020 --vid=0x2500**        
[[images/manual/TC_SDR_01_01.png]]       
In the above screenshot, EEPROM is programmed with given vid and pid. pid=0x0020 & vid=0x2500 are programmed here. Ideally       manufacturer should provide the pid, vid.   
3. Run the command, **lsusb**                
[[images/manual/TC_SDR_01_02.png]]         

**Test Result**  
EEPROM is successfully programmed with pid=0x2500 and vid=0x0020.  

*** ***		
**Test Case ID:** TC_SDR_02  

**Test Name:** Check USB enumeration and data speed between Intel and RF

**Description**
This test case will list the product id and vendor id and confirm the USB3.0 enumeration of our SDR board.  

**Prerequisite:**  
1. uhd driver should be present in the OC-SDR BTS.
  
**Test Steps**  
1. Navigate to the utils directory, **uhd/host/build/utils/** 
2. Run the command, **uhd_find_devices**                 
[[images/manual/TC_SDR_03_01.png]]              
3. Run the command, **lsusb**                    
[[images/manual/TC_SDR_03_02.png]]                      
		
**Test Result**  
USB 3.0 enumeration for SDR board is verified successfully.  
	
*** ***
		
**Test Case ID:** TC_SDR_03   

**Test Name:** Program FPGA and run basic sanity tests.  

**Description**
This test case programs FPGA and will execute few basic sanity test cases. 
After execution of this test we need to parse the output for below test:
i. Register loopback test.
ii.Codec loopback test.
iii.Timer loopback test.
iv. Check ask clock rate and get clock rate. 

**Prerequisite:**  
1. uhd driver should be present in the OC-SDR BTS. 
 
**Test Steps**  
1. Navigate to the utils directory, **uhd/host/build/utils/** 
2. Run the command, **uhd_usrp_probe**  
It will program the FPGA and run the basic sanity tests as shown below in the screenshots.       
[[images/manual/TC_SDR_02_01.png]]           
[[images/manual/TC_SDR_02_02.png]]          
[[images/manual/TC_SDR_02_03.png]]         		

**Test Result**  
FPGA is successfully programmed and sanity tests are run.  
	
*** ***
	

**Test Case ID:** TC_SDR_04  

**Test Name:** Monitor temperature sensor on SDR  

**Description**
Monitor temperature sensors for the SDR. 

**Prerequisite:**  
None  

**Note:**
Temperature sensor in FPGA will be implemented in Rev C. However the steps for this test are shared readily here.           	

**Test Steps**  
1. Navigate to the directory, **cd ~/oc/host/bin**  
2. Run the command, **./occmd sdr.fpga.status.temp_sensor1.temperature.get**  
		
**Test Result**  
Temperature of SDR board is verified successfully with range given in Appendix.  
		
*** ***		
		
**Test Case ID:** TC_SDR_05  

**Test Name:** Monitor current, voltage, power on SDR  

**Description**
This test case monitor the power rails for SDR and provide us with the power,bus voltage, shunt voltage and current value.

**Prerequisite:**    
None  

**Test Steps:**  
1. Navigate to the directory, **cd ~/oc/host/bin**  
2. Run the command  **./occmd sdr.fpga.status.current_sensor1.current.get**  	
3. Run the command **./occmd sdr.fpga.status.current_sensor1.busvoltage.get**   
4. Run the command **./occmd sdr.fpga.status.current_sensor1.shuntvoltage.get**  
5. Run the command **./occmd sdr.fpga.status.current_sensor1.power.get**  
				
**Test Result**  
Current, voltage and power of SDR board are verified successfully with range given in Appendix.  
	
*** ***		

## RF Test Cases:  
**Test Case ID:** TC_RF_01  

**Test Name:** Monitor current, voltage, power on RF board 

**Description**
This test case monitors the power rails for RF FE and provides us with the power, bus voltage, shunt voltage and current value. 

**Prerequisite:**   
None  

**Test Steps**  
1. Navigate to the directory, **cd ~/oc/host/bin**  		
2. Run the command, **./occmd rffe.ch1_sensor.status.current_sensor1.current.get**  		
3. Run the command, **./occmd rffe.ch1_sensor.status.current_sensor1.busvoltage.get**  
4. Run the command, **./occmd rffe.ch1_sensor.status.current_sensor1.shuntvoltage.get**  
5. Run the command, **./occmd rffe.ch1_sensor.status.current_sensor1.power.get**  
6. Run the command, **./occmd rffe.ch2_sensor.status.current_sensor1.current.get**  
7. Run the command, **./occmd rffe.ch2_sensor.status.current_sensor1.busvoltage.get**  
8. Run the command, **./occmd rffe.ch2_sensor.status.current_sensor1.shuntvoltage.get**  
9. Run the command, **./occmd rffe.ch2_sensor.status.current_sensor1.power.get**  

**Test Result**  
Current, voltage, power on RF board are verified successfully with range given in Appendix.  

*** ***	

**Test Case ID:** TC_RF_02  

**Test Name:** Monitor temperature sensor on RF  

**Description**
This test case reads the temperature sensor for the RF front end chains.

**Prerequisite:**  
None  

**Test Steps**  
1. Navigate to the directory, **cd ~/oc/host/bin**  
2. Run the command, **./occmd rffe.ch1_sensor.status.temp_sensor1.temperature.get**  
3. Run the command **./occmd rffe.ch2_sensor.status.temp_sensor1.temperature.get**  

**Test Result**  
Channel 1 and Channel 2 temperature on RF board is verified successfully with range given in Appendix.  
	
*** ***	
		
**Test Case ID:** TC_RF_03  

**Test Name:** Configure RF Band, power for Ch1 and Ch2 and Activate Ch1 and Ch2  

**Description**
This test case configure the RF parameters like band, tx attenuation and rx attenuation for the OpenCellular. 

**Prerequisite:**  
None  

**Note:** 
Please refer the Appendix D for RF band, arfcn, txattenuation and rxattenuation details.     	

**Test Steps**  
1. Navigate to the directory, **cd ~/oc/host/bin**  
2. Run the command, **./occmd rffe.ch1_fe.config.ch1_band.band.set 3**  
3. Run the command **./occmd rffe.ch1_fe.config.ch1_band.arfcn.set 51**  
4. Run the command **./occmd rffe.ch1_fe.config.tx.atten.set 20**  
5. Run the command **./occmd rffe.ch1_fe.config.rx.atten.set 20**  
6. Run the command **./occmd rffe.ch1_fe.enable**  
7. Run the command, **./occmd rffe.ch2_fe.config.ch2_band.band.set 3**  
8. Run the command **./occmd rffe.ch2_fe.config.ch2_band.arfcn.set 51**  
9. Run the command **./occmd rffe.ch2_fe.config.tx.atten.set 15**  
10. Run the command **./occmd rffe.ch2_fe.config.rx.atten.set 25**  
11. Run the command **./occmd rffe.ch2_fe.enable**  
		
**Test Result**  
Channel 1 and Channel 2 RF configuration and activation are verified successfully with range given in Appendix.  

*** ***

**Test Case ID:** TC_RF_04  

**Test Name:** Monitor Forward and reverse power of RF  

**Description**
This test case is used to read forward and reverse power levels for the RF FE.

**Prerequisite:**  
TC_RF_03 should be run first and RF channel should be kept activated for this test to be done.   

**Test Steps**  
1. Navigate to the directory, **cd ~/oc/host/bin**  
2. Run the command, **./occmd rffe.ch1_fe.status.power.forward.get**  
3. Run the command **./occmd rffe.ch1_fe.status.power.reverse.get**  
4. Run the command, **./occmd rffe.ch2_fe.status.power.forward.get**  
5. Run the command **./occmd rffe.ch2_fe.status.power.reverse.get**  

**Note:** All power values are measured here in the unit dB  

**Test Result**  
Forward and reverse RF power are verified successfully.  
	
*** ***	

## LED Test Case:  
**Test Case ID:** TC_LED_01  

**Test Name:** LED board testing

**Description**
This test case is used for testing LED board on the OpenCellular. 
 
**Prerequisite:**  
None  

**Test Steps**  
1. Navigate to the directory, **cd ~/oc/host/bin**  
2. Default LED status is captured below. LED sequence 1 to 14 starts Clockwise from LED no 1 in bottom left to LED no 14 in bottom right of the screenshot below.                
[[images/manual/TC_LED_01_01.png]]             
3. Run the command, **./occmd hci.led.fw.set 1..5 red**                
[[images/manual/TC_LED_01_02.png]]                   
4. Run the command, **./occmd hci.led.fw.set 10..14 red**                  
[[images/manual/TC_LED_01_03.png]]                          
5. Run the command, **./occmd hci.led.fw.set 6..9 off**             
[[images/manual/TC_LED_01_04.png]]                 
 
**Test Result**  
LED blinking verified successfully.  
	
*** ***	
	
**Test Case ID:** TC_SYNC_01  

**Test Name:** Sync GPS lock test  

**Description**
This test case is used for test the availability of the GPS signal.
 
**Prerequisite:**  
1. Sync board should have been connected   

**Test Steps**  
1. Navigate to the directory, **cd ~/oc/host/bin**  
2. Run the command, **./occmd sync.gps.status.gps_lock.get**  
If the GPS is locked with the OC-SDR BTS, we should get Success for the test  

**Test Result**  
Sync board GPS lock test is tested successfully.  

*** ***
		
**Appendix**  

**A: Temperature limits for different components.**  

| Subsystem| Components | Parameter| Value (°C) |
| :--:| :----------:| :---------------: | :----------: |
| BMS| TIVA| Temp low limit  | -20 |
| BMS| TIVA| Temp high limit  | 75 |
| BMS| TIVA| Temp critical limit  | 80 |
| GPP| Intel| Temp1 low limit  | -20 |
| GPP| Intel| Temp1 high limit  | 80 |
| GPP| Intel| Temp1 critical limit  | 85 |
| GPP| Intel| Temp2 low limit  | -20 |
| GPP| Intel| Temp2 high limit  | 80 |
| GPP| Intel| Temp2 critical limit  | 85 |
| SDR| FPGA| Temp high limit  | 80 |
| SDR| FPGA| Temp critical limit  | 85 |
| RF| CH_1 Sensor | Temp high limit  | 80 |
| RF| CH_1 Sensor | Temp critical limit  | 85 |
| RF| CH_2 Sensor | Temp high limit  | 80 |
| RF| CH_2 Sensor | Temp critical limit  | 85 |  


**B: Current limits for different components.**  

| Subsystem| Components | Parameter| Value (mA) |
| :--:| :----------:| :---------------: | :----------: |
| BMS| TIVA| INA current limit  | 200 |
| GPP| Intel| INA current limit  | 1200 |
| GPP| mSATA| INA current limit  | 200 |
| SDR| FPGA| INA current limit  | <100 |
| RF| CH_1 Sensor | INA current limit  | <2000 |
| RF| CH_2 Sensor | INA current limit  | <1800 |  



**C: Voltage Limits**

| Subsystem| Components | Parameter| Low Limit (mV) | High Limit (mV) |
| :--:| :----------:| :---------------: | :----------: | :----------: |
| BMS| TIVA| Bus Voltage limit  | 3135 | 3465 |
| GPP| Intel| Bus Voltage limit  | 1176 | 1224 |
| GPP| mSATA| Bus Voltage limit  | 3135 | 3465 |
| SDR| FPGA| Bus Voltage limit  | 11400 | 12600 |
| RF| CH_1 Sensor | Bus Voltage limit  | 5130 | 6270 |
| RF| CH_1 Sensor | Bus Voltage limit  | 5130 |  6270 | 


**D: RF parameters.**  

| Band | Band Number | ARFCN Bottom| ARFCN Middle| ARFCN Top| Tx Attenuation | Rx Attenuation |
| :--:| :----------:| :---------------: | :----------: | :----------: | :----------: |:----------: |
| GSM 900|  8 | 975 | 63 | 124 | 0 to 31 | 25  |
| GSM 850 | 5 | 128 | 190 | 251 | 0 to 31 | 25  |
| GSM 1800| 3 | 512 | 698 | 885 | 0 to 31 | 25  |
| GSM 1900| 2 | 512 | 661 | 810 | 0 to 31 | 25  |  



**E: Ethernet enumeration.**    

| Speed | Link | Duplex|
| :--:| :----------:| :---------------: | 
| 0 = 10Mbps | 0 = Down | 0 = Half Duplex | 
| 1 = 100Mbps | 1 = Up | 1 = Full Duplex |    

		
