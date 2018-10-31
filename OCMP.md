**1. Introduction:**  
OCMP stands for OpenCellular Management Protocol. This protocol is defined for all the communications regarding housekeeping activities done by microcontroller(MCU) in OpenCellular platforms. Any host entity, currently Intel Baytrail processor on Connect-1 platform, can communicate with MCU(Tiva) using this OCMP protocol and manage the base station.  

This protocol allows to handle all the configuration, status and alert processing through a ‘Request-Response’ mechanism between host and MCU.  Below sections will give details about physical interface and protocol details:  

**2. HW Interface:**  
Currently, on Connect-1 HW platform, the medium of interface for the communication can be any of the below:  
* UART (Universal Asynchronous Receiver/Transmitter) – This is with Intel Processor
* Ethernet– This is with Intel Processor, but this interface will be applicable on any external host processor connected 
  through Ethernet
* SBD (Short Bus Data)- This is planned for communication with Iridium module
* USB (Universal Serial Bus) – This is USB2.0 with Intel Processor

**3. OCMP Message Format:**  
The length of the total OCMP message frame is fixed to 64 bytes and the message frame consists of 2 major parts.
* Header
* Payload  
<table>
  <tr>
    <th colspan="5">Header</th>
  </tr>
  <tr>
    <td>SOF</td>
    <td>Length</td>
    <td>Interface</td>
    <td>Sequence Number</td>
    <td>Timestamp</td>
  </tr>
  <tr>
    <td>1 Byte</td>
    <td>1 Byte</td>
    <td>1 Byte</td>
    <td>4 Bytes</td>
    <td>4 Bytes</td>
  </tr>
</table>  
<table>
  <tr>
    <th colspan="6">Payload</th>
  </tr>
  <tr>
    <td>Subsystem</td>
    <td>Component ID</td>
    <td>Message Type</td>
    <td>Action Type</td>
    <td>Parameter Info</td>
    <td>Message Data</td>
  </tr>
  <tr>
    <td>1 Byte</td>
    <td>1 Byte</td>
    <td>1 Byte</td>
    <td>1 Byte</td>
    <td>2 Bytes</td>
    <td>0 to 47 Bytes</td>
  </tr>
</table>  

**3.1 Header:**  
OCMP Header contains the below 5 fields:  
* _SOF_: SOF (Start of Frame) is the first field of OCMP message frame and tells Microcontroller that the data followed by 
  SOF is valid. The size of the SOF is one byte and should have value of 0x55.  
* _Length_: This field tells the length of the message data array. The size of this field is one byte and the value can 
  range from 0 to 47 bytes.  
* _Interface_: It is also one byte of length and indicates that the medium of interface is used to transfer the message 
  from Microprocessor or external entity to Microcontroller or Vice versa. Enumeration values for the interface field is 
  given in Appendix I.
* _Sequence Number_: This is planned for future use, currently kept as NULL.  
* _Timestamp_: This is planned for future use, currently kept as NULL.    

**3.2 Payload:**  
OCMP Payload contains significant information of the message frame and consists of below fields.
* **Subsystem:** In OpenCellular connect-1 platform, the hardware devices/components are grouped together as subsystems to 
  make it modular and pluggable. So there are different subsystems for power handling all power functionalities, RF for 
  Radio component, GPP for General purpose processor etc. These subsystems include all the sensors associated with the 
  devices to make it complete.  

  For example, In OC-Connect1 platform, TIVA is the Microcontroller and responsible for monitoring all on-board devices. 
  In other words, it acts as a housekeeping controller by staying active at all the times and taking care of all 
  configuration/status/alerts. So, this is named as BMS (Board Management System) comprising of the TIVA Microcontroller, 
  a temperature sensor and current monitoring sensor located near TIVA.  
  
  Similarly, below is the complete list of various subsystems in the OC-Connect1 system. The size of the subsystem field 
  is one byte and enumeration values for the subsystem field is given in Appendix II.  
  * _System_: It represents the overall OpenCellular Connect-1 platform.  
  * _Power_: It is responsible for monitoring and configuring power related devices such as Lead-Acid battery, Li-on 
    battery, Solar, PSE and PD.  
  * _BMS_: BMS stands for Board Management System and has a major component Microcontroller(Tiva) which acts as a 
    Housekeeping device controlling and monitoring majority of the devices on OC-CONNECT1 board.   
  * _HCI_: HCI controls LED and buzzer based on the states of the system.  
  * _Ethernet_: It has a Switch(Marvell) which is responsible to transfer data between Microcontroller, Microprocessor 
    and two external ports.  
  * _OBC_: It has an Iridium module mostly used to debug OC-CONNECT1 if any issue has happened on back-haul. This will 
    provide a minimal info about the state of the system for helping operator to debug the issue.  
  * _GPP_: GPP Stands for General Purpose Processor which is a Microprocessor(ATOM) used to run OC-MW, OC-CLI and 2G 
    stack. 
  * _SDR_: Software Defined Radio subsystem has an FPGA and transceiver to handle transmit/receive operations. This FPGA 
    interacts with GSM stack in Atom processors to receive configurations and data transfer.  
  * _RFFE_: RF Front End consist of the various RF components like PA, LNA, band pass filters which are controlled by the 
    switches. RF FE take cares of the band configuration, power controlling and enabling/disabling of the Power 
    amplifiers. 
  * _SYNC_: It has a LTE-Lite module which takes GPS clock as reference clock and provides it to SDR.  
  * _Test Module_: This is gsm UE simulator and used for testing base-band functionality.  
  * _Watchdog_: It acts as a health monitoring module which keeps sending status of OC processes running on processors on 
    periodic interval to OC-WARE. If there is no proper communication happens at a predefined time, Microcontroller issues 
    a restart to resume normal operation.  
  * _AlertManager_: It is used to monitor and report alerts of various components of OC-CONNECT1 board.  

* **Component ID:** Component ID field makes accessing of various parameter easier if the subsystem contains more than one 
  component. For example, Power subsystem has Temperature sensor for Lead-Acid battery, Battery charger for Lead-acid and 
  Li-on battery, PSE and POE as the components. So, component ID provides specific details of the module within a 
  subsystem to access. The size of this field is also fixed to one byte and enumeration values for component Id is given 
  in Appendix III.  

* **Message Type:**  This field indicates the type of message Microcontroller should process and respond to it. They are 
  defined as below and the size of message type field is one byte.  
  * _Config_:  This is used to configure a valid value for any device for proper operation. For example, it can be of 
    Temperature Sensor limit setting or Power monitor sensor limit setting or RF Front End Band, Attenuation setting etc.
  * _Status_: This can be used for any status monitoring parameter like reading Temperature value or Current Value or 
    Power value or Battery Voltage value etc.
  * _Alert_: This is used indicate that some undesired/alarming event has happened on the board such as temperature is too 
    high, temperature is too low, reverse power on RF channel etc.
  * _Command_: This is used to control various devices on the board. It can be reset of specific modules, or reset of full 
    module, activating/deactivating RF front End etc.
  * _Watchdog_: This is for future use, to define any specific messages for watchdog functionality.
  * _Debug_: This allows to access registers of on-board devices directly.
  * _Event_: This is used within OC-Ware firmware before confirming interrupts are real time alerts.
  * _ITC Message_: This is an Internal Task Communication message which is used to exchange information within the OC-Ware 
    firmware tasks.
  * _Post_: This is used to do power on self-test on each of the sub-systems by default initialization and activation of 
    each of the devices in each subsystem.  
  
  Enumeration values for Message type is given in Appendix IV.  

* **Action Type:** This is used to indicate the actions to be performed for the particular message type.  The size of 
  action type is one byte.  
  For example, for config message type- action type could be get or set based on the intent of operation for reading or 
  writing the configuration parameters in a device. Once the configuration request is sent, MCU will send a response by 
  changing action type to Reply.   
  The following are the different kind of actions defined for OCMP protocol:  
  * _Get_
  * _Set_
  * _Reply_
  * _Active_
  * _Clear_
  * _Reset_
  * _Enable_
  * _Disable_
  * _Register Read_
  * _Register Write_
  * _OC Echo_
  * _Disconnect Network_
  * _Connect Network_
  * _Send SMS_
  * _Dial Number_
  * _Answer_
  * _Hang up_  

  Enumeration values for Action type is given in Appendix V.  

* **Parameter Info:** This field tells Microcontroller that the actual parameter to be processed for any device within 
  each subsystem.  The size of parameter field is two bytes.  
  For Example, in BMS subsystem, for the temperature sensor and current sensor devices, possible configuration parameters 
  could be either Temperature Low limit, Temperature High Limit, Temperature Critical Limit and Current limit.  Similarly, 
  If the message type is status then parameter will be Temperature, Bus Voltage, Shunt Voltage, Current and Power.  

  Enumeration values for all parameters are given in Appendix VI, VII, VIII, IX, X and XI.  

* **Message data:** This field contains the actual value of the corresponding parameter Info field defined in section e. 
  For Example, temperature value, current value, Battery Voltage. The length of the data array varies from zero byte to 
  several bytes and the data Length from the Header indicates the length of the message data.  
  
  For example, the temperature value under BMS subsystem through UART interface can be accessed as follow:

  **_Message frame Request from Microprocessor (or External Entity) to Microcontroller_**  
  
  |  SOF | Length | Interface | Sequence Number | Timestamp | Subsystem |
  |:----:|:------:|:---------:|:---------------:|:---------:|:---------:|
  | 0x55 | 1 Byte |    UART   |        NA       |     NA    |    BMS    |
  | 0x55 |  0x01  |    0x01   |       0x00      |    0x00   |    0x02   |  

  | Component ID | Message Type | Action Type | Parameter Info | Message Data |
  |:------------:|:------------:|:-----------:|:--------------:|:------------:|
  |     Tiva     |    Status    |     Get     |   Temperature  |              |
  |     0x01     |     0x02     |     0x01    |      0x01      |              |  

  **_Message frame Response from Microcontroller to Microprocessor (or External Entity)_**  

  |  SOF | Length | Interface | Sequence Number | Timestamp | Subsystem |
  |:----:|:------:|:---------:|:---------------:|:---------:|:---------:|
  | 0x55 | 1 Byte |    UART   |        NA       |     NA    |    BMS    |
  | 0x55 |  0x01  |    0x01   |       0x00      |    0x00   |    0x02   |  

  | Component ID | Message Type | Action Type | Parameter Info |       Message Data      |
  |:------------:|:------------:|:-----------:|:--------------:|:-----------------------:|
  |     Tiva     |    Status    |    Reply    |   Temperature  |    Temperature Value    |
  |     0x01     |     0x02     |     0x03    |      0x01      | 0x19(25 Degree Celsius) |  

  To support multiple parameters to be accessed at a time, the value in message data array should be filled at a position 
  as mentioned in Appendix tables. According to data types for parameter field, the position in message data array varies.  

**Appendix:**  

**I. Enumeration values for Interface field**  

  | Interface Type | Enumeration Values |
  |:--------------:|:------------------:|
  |      UART      |          1         |
  |    ETHERNET    |          2         |
  |       SBD      |          3         |
  |       USB      |          4         |

**II. Enumeration values for Subsystem field**  

  |  Subsystem Type | Enumeration Values |
  |:---------------:|:------------------:|
  |      System     |          0         |
  |      Power      |          1         |
  |       BMS       |          2         |
  |       HCI       |          3         |
  | Ethernet Switch |          4         |
  |       OBC       |          5         |
  |       GPP       |          6         |
  |       SDR       |          7         |
  |        RF       |          8         |
  |       SYNC      |          9         |
  |   Test Module   |         10         |
  |     Watchdog    |         11         |
  |  Alert Manager  |         12         |  

**III. Enumeration values for component Id field for different subsystems**  

  | Subsystem Type |             Component Id            | Enumeration Values |
  |:--------------:|:-----------------------------------:|:------------------:|
  |      SYSTEM    |            All Component            |          0         |
  |      POWER     |            All Component            |          0         |
  |      POWER     | External battery Temperature Sensor |          1         |
  |      POWER     |           External battery          |          2         |
  |      POWER     |           Internal battery          |          3         |
  |      POWER     |                 PSE                 |          4         |
  |      POWER     |                  PD                 |          5         |
  |       BMS      |            All Component            |          0         |
  |       BMS      |                 Tiva                |          1         |
  |       HCI      |            All Component            |          0         |
  |       HCI      |                 LED                 |          1         |
  |       HCI      |                Buzzer               |          2         |
  |    ETHERNET    |            All Component            |          0         |
  |    ETHERNET    |                Port0                |          1         |
  |    ETHERNET    |                Port1                |          2         |
  |    ETHERNET    |                Port2                |          3         |
  |    ETHERNET    |                Port3                |          4         |
  |    ETHERNET    |                Port4                |          5         |  
  |       OBC      |            All Component            |          0         |
  |       OBC      |               Iridium               |          1         |
  |       GPP      |            All Component            |          0         |
  |       GPP      |                Intel                |          1         |
  |       GPP      |                mSATA                |          2         |
  |       SDR      |            All Component            |          0         |
  |       SDR      |                 FPGA                |          1         |
  |       SDR      |                 FX3                 |          2         |
  |      RFFE      |            All Component            |          0         |
  |      RFFE      |              CH1 Sensor             |          1         |
  |      RFFE      |              CH2 Sensor             |          2         |
  |      RFFE      |            CH1 Front End            |          3         |
  |      RFFE      |            CH2 Front End            |          4         |
  |      SYNC      |            All Component            |          0         |
  |      SYNC      |                 GPS                 |          1         |
  |      SYNC      |          Temperature Sensor         |          2         |
  |   TESTMODULE   |            All Component            |          0         |
  |   TESTMODULE   |                 G510                |          1         |

**IV. Enumeration values for Message Type**  

  | Message Type | Enumeration Values |
  |:------------:|:------------------:|
  |    Config    |          1         |
  |    Status    |          2         |
  |     Alert    |          3         |
  |    Command   |          4         |
  |   Watch Dog  |          5         |
  |     Debug    |          6         |
  |   EVENTINFO  |          7         |
  |    ITCMSG    |          8         |
  |     POST     |          9         |  

**V. Enumeration Values for Action Type**  

  |  Action Type | Enumeration Values |
  |:------------:|:------------------:|
  |      Get     |          1         |
  |      Set     |          2         |
  |     Reply    |          3         |
  |    Active    |          4         |
  |     Clear    |          5         |
  |     Reset    |          6         |
  |    Enable    |          7         |
  |    Disable   |          8         |
  |   REG_READ   |          9         |
  |   REG_WRITE  |         10         |
  |    OCECHO    |         11         |
  |  DIS_NETWORK |         12         |
  | CONN_NETWORK |         13         |
  |   SEND_SMS,  |         14         |
  |  DIAL_NUMBER |         15         |
  |    ANSWER    |         16         |
  |    HANGUP    |         17         |  

**VI. Power subsystem parameter Enumeration**  

A. If subsystem is power and component ID is Lead-Acid Battery Temperature Sensor, parameter info could be as below:  

| Message Type |     Action Type    |       Parameter Info      |  Data Types  | Enumeration Values | Position in Data field |
|:------------:|:------------------:|:-------------------------:|:------------:|:------------------:|:----------------------:|
|    Config    |       Get/Set      |       Temp Low Limit      |    int8_t    |        0x01        |            0           |
|    Config    |       Get/Set      |      Temp High Limit      |    int8_t    |        0x02        |            1           |
|    Config    |       Get/Set      |    Temp Critical Limit    |    int8_t    |        0x04        |            2           |
|    Status    |         Get        |        Temperature        |    int8_t    |        0x01        |            0           |
|     Alert    |    Active/Clear    |       Temp Low Limit      |    int8_t    |        0x01        |            0           |
|     Alert    |    Active/Clear    |      Temp High Limit      |    int8_t    |        0x02        |            1           |
|     Alert    |    Active/Clear    |    Temp Critical Limit    |    int8_t    |        0x04        |            2           |  

B. If subsystem is power and component ID is Lead-Acid Battery, parameter info could be as below:  

| Message Type |     Action Type    |            Parameter Info           |   Data Types   | Enumeration Values | Position in Data field |
|:------------:|:------------------:|:-----------------------------------:|:--------------:|:------------------:|:----------------------:|
|    Config    |       Get/Set      |      Battery Voltage Low Limit      |     int16_t    |        0x01        |            0           |
|    Config    |       Get/Set      |     Battery Voltage High   Limit    |     int16_t    |        0x02        |            2           |
|    Config    |       Get/Set      |      Battery Current Low Limit      |     int16_t    |        0x04        |            4           |
|    Config    |       Get/Set      |       Input Voltage Low Limit       |     int16_t    |        0x08        |            6           |
|    Config    |       Get/Set      |       Input Current High Limit      |     int16_t    |        0x10        |            8           |
|    Config    |       Get/Set      |    Input Current Limit   Setting    |    uint16_t    |        0x20        |           10           |
|    Config    |       Get/Set      |     Max Charge Current   Setting    |    uint16_t    |        0x40        |           12           |
|    Config    |       Get/Set      |        Charge Voltage Setting       |    uint16_t    |        0x80        |           14           |
|    Status    |         Get        |           Battery Voltage           |     int16_t    |        0x01        |            0           |
|    Status    |         Get        |           Battery Current           |     int16_t    |        0x02        |            2           |
|    Status    |         Get        |            Output Voltage           |     int16_t    |        0x04        |            4           |
|    Status    |         Get        |            Input Voltage            |     int16_t    |        0x08        |            6           |
|    Status    |         Get        |            Input Current            |     int16_t    |        0x10        |            8           |
|    Status    |         Get        |           Die Temperature           |     int16_t    |        0x20        |           10           |
|     Alert    |    Active/Clear    |      Battery Voltage Low Limit      |     int16_t    |        0x01        |            0           |
|     Alert    |    Active/Clear    |     Battery Voltage High   Limit    |     int16_t    |        0x02        |            2           |
|     Alert    |    Active/Clear    |      Battery Current Low Limit      |     int16_t    |        0x04        |            4           |
|     Alert    |    Active/Clear    |       Input Voltage Low Limit       |     int16_t    |        0x08        |            6           |
|     Alert    |    Active/Clear    |       Input Current High Limit      |     int16_t    |        0x10        |            8           |  

C. If subsystem is power and component ID is Li-on Battery, parameter info could be as below:  

| Message Type |     Action Type    |              Parameter Info              |   Data Types   | Enumeration Values | Position in Data field |
|:------------:|:------------------:|:----------------------------------------:|:--------------:|:------------------:|:----------------------:|
|    Config    |       Get/Set      |         Battery Voltage Low Limit        |     int16_t    |        0x01        |            0           |
|    Config    |       Get/Set      |       Battery Voltage High   Limit       |     int16_t    |        0x02        |            2           |
|    Config    |       Get/Set      |         Battery Current Low Limit        |     int16_t    |        0x04        |            4           |
|    Config    |       Get/Set      |          Input Voltage Low Limit         |     int16_t    |        0x08        |            6           |
|    Config    |       Get/Set      |         Input Current High Limit         |     int16_t    |        0x10        |            8           |
|    Config    |       Get/Set      |       Input Current Limit   Setting      |    uint16_t    |        0x20        |           10           |
|    Status    |         Get        |              Battery Voltage             |     int16_t    |        0x01        |            0           |
|    Status    |         Get        |              Battery Current             |     int16_t    |        0x02        |            2           |
|    Status    |         Get        |              Output Voltage              |     int16_t    |        0x04        |            4           |
|    Status    |         Get        |               Input Voltage              |     int16_t    |        0x08        |            6           |
|    Status    |         Get        |               Input Current              |     int16_t    |        0x10        |            8           |
|    Status    |         Get        |              Die Temperature             |     int16_t    |        0x20        |           10           |
|     Alert    |    Active/Clear    |         Battery Voltage Low Limit        |     int16_t    |        0x01        |            0           |
|     Alert    |    Active/Clear    |       Battery Voltage High   Limit       |     int16_t    |        0x02        |            2           |
|     Alert    |    Active/Clear    |         Battery Current Low Limit        |     int16_t    |        0x04        |            4           |
|     Alert    |    Active/Clear    |          Input Voltage Low Limit         |     int16_t    |        0x08        |            6           |
|     Alert    |    Active/Clear    |         Input Current High Limit         |     int16_t    |        0x10        |            8           |  

D. If subsystem is power and component ID is PSE, parameter info could be as below:  

| Message Type |     Action Type    |        Parameter Info        |   Data Types  | Enumeration Values | Position in Data field |
|:------------:|:------------------:|:----------------------------:|:-------------:|:------------------:|:----------------------:|
|    Config    |       Get/Set      |        Operating Mode        |    uint8_t    |        0x01        |            0           |
|    Config    |       Get/Set      |         Detect Enable        |    uint8_t    |        0x02        |            1           |
|    Config    |       Get/Set      |        Interrupt Mask        |    uint8_t    |        0x04        |            2           |
|    Config    |       Get/Set      |       Interrupt Enable       |    uint8_t    |        0x08        |            3           |
|    Config    |       Get/Set      |       High Power Enable      |    uint8_t    |        0x10        |            4           |
|    Status    |         Get        |            Detect            |    uint8_t    |        0x01        |            0           |
|    Status    |         Get        |             Class            |    uint8_t    |        0x02        |            1           |
|    Status    |         Get        |             Power            |    uint8_t    |        0x04        |            2           |
|     Alert    |    Active/Clear    |       Supply Interrupt       |    uint8_t    |        0x01        |            0           |
|     Alert    |    Active/Clear    |            T start           |    uint8_t    |        0x02        |            1           |
|     Alert    |    Active/Clear    |             T cut            |    uint8_t    |        0x04        |            2           |
|     Alert    |    Active/Clear    |    Power Enable Interrupt    |    uint8_t    |        0x08        |            3           |
|     Alert    |    Active/Clear    |     Power Good Interrupt     |    uint8_t    |        0x10        |            4           |
|     Alert    |    Active/Clear    |     Disconnect Interrupt     |    uint8_t    |        0x20        |            5           |
|     Alert    |    Active/Clear    |           Detection          |    uint8_t    |        0x40        |            6           |  

E. If subsystem is power and component ID is PD, parameter info could be as below:  

| Message Type | Action Type |  Parameter Info  |   Data Types  | Enumeration Values | Position in Data field |
|:------------:|:-----------:|:----------------:|:-------------:|:------------------:|:----------------------:|
|    Status    |     Get     |       Class      |    uint8_t    |        0x01        |            0           |
|    Status    |     Get     |    Power Good    |    uint8_t    |        0x02        |            1           |  

F. If subsystem is power and component ID is all component, parameter info could be as below:  

| Message Type | Action Type |     Parameter Info     |   Data Types  | Enumeration Values | Position in Data field |
|:------------:|:-----------:|:----------------------:|:-------------:|:------------------:|:----------------------:|
|    Status    |     Get     |           POE          |    uint8_t    |        0x01        |            0           |
|    Status    |     Get     |        Solar/Aux       |    uint8_t    |        0x02        |            1           |
|    Status    |     Get     |    External Battery    |    uint8_t    |        0x04        |            2           |
|    Status    |     Get     |    Internal Battery    |    uint8_t    |        0x08        |            3           |  

**VII. BMS subsystem parameter Enumeration**  

  A. If subsystem is BMS and component ID is Tiva, parameter info could be as below:  

| Message Type |  Action Type |    Parameter Info   | Data Types | Enumeration Values | Position in Data field |
|:------------:|:------------:|:-------------------:|:----------:|:------------------:|:----------------------:|
|    Config    |    Get/Set   |    Temp Low Limit   |   int8_t   |        0x01        |            0           |
|    Config    |    Get/Set   |   Temp High Limit   |   int8_t   |        0x02        |            1           |
|    Config    |    Get/Set   | Temp Critical Limit |   int8_t   |        0x04        |            2           |
|    Config    |    Get/Set   |   Current Limit 1   |  uint16_t  |        0x08        |            3           |
|    Config    |    Get/Set   |   Current Limit 2   |  uint16_t  |        0x08        |            5           |
|    Status    |      Get     |     Temperature     |   int8_t   |        0x01        |            0           |
|    Status    |      Get     |    Bus Voltage 1    |  uint16_t  |        0x02        |            1           |
|    Status    |      Get     |   Shunt Voltage 1   |  uint16_t  |        0x04        |            3           |
|    Status    |      Get     |      Current 1      |  uint16_t  |        0x08        |            5           |
|    Status    |      Get     |       Power 1       |  uint16_t  |        0x10        |            7           |
|    Status    |      Get     |    Bus Voltage 2    |  uint16_t  |        0x20        |            9           |
|    Status    |      Get     |   Shunt Voltage 2   |  uint16_t  |        0x40        |           11           |
|    Status    |      Get     |      Current 2      |  uint16_t  |        0x80        |           13           |
|    Status    |      Get     |       Power 2       |  uint16_t  |        0x100       |           15           |
|     Alert    | Active/Clear |    Temp Low Limit   |   int8_t   |        0x01        |            0           |
|     Alert    | Active/Clear |   Temp High Limit   |   int8_t   |        0x02        |            1           |
|     Alert    | Active/Clear | Temp Critical Limit |   int8_t   |        0x04        |            2           |
|     Alert    | Active/Clear |   Current Limit 1   |  uint16_t  |        0x08        |            3           |
|     Alert    | Active/Clear |   Current Limit 2   |  uint16_t  |        0x10        |            5           |  

B. If subsystem is BMS and component ID is all component, parameter info could be as below:
  
| Message Type | Action Type | Parameter Info | Data Types | Enumeration Values | Position in Data field |
|:------------:|:-----------:|:--------------:|:----------:|:------------------:|:----------------------:|
|    Command   |    Reset    |        -       |      -     |          -         |            -           |

**VIII. Ethernet subsystem parameter Enumeration**  

A. If subsystem is Ethernet and component ID is Port 0/1/2/3/4, parameter info could be as below:  

| Message Type |     Action Type    |       Parameter Info      |  Data Types  | Enumeration Values | Position in Data field |
|:------------:|:------------------:|:-------------------------:|:------------:|:------------------:|:----------------------:|
|    Config    |       Get/Set      |           Speed           |   uint8_t    |        0x01        |            0           |
|    Config    |       Get/Set      |           Duplex          |   uint8_t    |        0x02        |            1           |
|    Config    |       Get/Set      |         Power down        |   uint8_t    |        0x04        |            2           |
|    Config    |       Get/Set      |     Sleep mode Enable     |   uint8_t    |        0x08        |            3           |
|    Config    |       Get/Set      |      Interrupt Enable     |   uint8_t    |        0x10        |            4           |
|    Config    |       Get/Set      |          SW reset         |   uint8_t    |        0x20        |            5           |
|    Config    |       Get/Set      |     Restart Auto-neg      |   uint8_t    |        0x40        |            6           |
|    Status    |         Get        |           Speed           |   uint8_t    |        0x01        |            0           |
|    Status    |         Get        |           Duplex          |   uint8_t    |        0x02        |            1           |
|    Status    |         Get        |        Auto-neg on        |   uint8_t    |        0x04        |            2           |
|    Status    |         Get        |         Sleep mode        |   uint8_t    |        0x08        |            3           |
|    Status    |         Get        |    Auto-neg completion    |   uint8_t    |        0x10        |            4           |
|    Status    |         Get        |          link up          |   uint8_t    |        0x20        |            5           |
|     Alert    |    Active/Clear    |        Speed Change       |   uint8_t    |        0x01        |            0           |
|     Alert    |    Active/Clear    |       Duplex Change       |   uint8_t    |        0x02        |            1           |
|     Alert    |    Active/Clear    |     Auto neg Completed    |   uint8_t    |        0x04        |            2           |
|     Alert    |    Active/Clear    |        Link change        |   uint8_t    |        0x08        |            3           |
|     Alert    |    Active/Clear    |      Crossover detect     |   uint8_t    |        0x10        |            4           |
|     Alert    |    Active/Clear    |       Energy detect       |   uint8_t    |        0x20        |            5           |
|     Alert    |    Active/Clear    |      Polarity change      |   uint8_t    |        0x40        |            6           |
|     Alert    |    Active/Clear    |       Jabber Detect       |   uint8_t    |        0x80        |            7           |  

B. If subsystem is Ethernet and component ID is all component, parameter info could be as below:  

|  Message Type | Action Type | Parameter Info | Data Types | Enumeration Values | Position in Data field |
|:-------------:|:-----------:|:--------------:|:----------:|:------------------:|:----------------------:|
|    Command    |    Reset    |       -        |      -     |          -         |            -           |  

**IX. GPP subsystem parameter Enumeration**  

A. If subsystem is GPP and component ID is Intel, parameter info could be as below:  

| Message Type |     Action Type    |        Parameter Info       |   Data Types   | Enumeration Values | Position in Data field |
|:------------:|:------------------:|:---------------------------:|:--------------:|:------------------:|:----------------------:|
|    Config    |       Get/Set      |       Temp Low Limit 1      |     int8_t     |        0x01        |            0           |
|    Config    |       Get/Set      |      Temp High Limit 1      |     int8_t     |        0x02        |            1           |
|    Config    |       Get/Set      |    Temp Critical Limit 1    |     int8_t     |        0x04        |            2           |
|    Config    |       Get/Set      |       Temp Low Limit 2      |     int8_t     |        0x08        |            3           |
|    Config    |       Get/Set      |      Temp High Limit 2      |     int8_t     |        0x10        |            4           |
|    Config    |       Get/Set      |    Temp Critical Limit 2    |     int8_t     |        0x20        |            5           |
|    Config    |       Get/Set      |       Temp Low Limit 3      |     int8_t     |        0x40        |            6           |
|    Config    |       Get/Set      |      Temp High Limit 3      |     int8_t     |        0x80        |            7           |
|    Config    |       Get/Set      |    Temp Critical Limit 3    |     int8_t     |        0x100       |            8           |
|    Config    |       Get/Set      |        Current Limit        |    uint16_t    |        0x200       |            9           |
|    Status    |         Get        |         Temperature1        |     int8_t     |        0x01        |            0           |
|    Status    |         Get        |         Temperature2        |     int8_t     |        0x02        |            1           |
|    Status    |         Get        |         Temperature3        |     int8_t     |        0x04        |            2           |
|    Status    |         Get        |         Bus Voltage         |    uint16_t    |        0x08        |            3           |
|    Status    |         Get        |        Shunt Voltage        |    uint16_t    |        0x10        |            5           |
|    Status    |         Get        |           Current           |    uint16_t    |        0x20        |            7           |
|    Status    |         Get        |            Power            |    uint16_t    |        0x40        |            9           |
|     Alert    |    Active/Clear    |       Temp Low Limit 1      |     int8_t     |        0x01        |            0           |
|     Alert    |    Active/Clear    |      Temp High Limit 1      |     int8_t     |        0x02        |            1           |
|     Alert    |    Active/Clear    |    Temp Critical Limit 1    |     int8_t     |        0x04        |            2           |
|     Alert    |    Active/Clear    |       Temp Low Limit 2      |     int8_t     |        0x08        |            3           |
|     Alert    |    Active/Clear    |      Temp High Limit 2      |     int8_t     |        0x10        |            4           |
|     Alert    |    Active/Clear    |    Temp Critical Limit 2    |     int8_t     |        0x20        |            5           |
|     Alert    |    Active/Clear    |       Temp Low Limit 3      |     int8_t     |        0x40        |            6           |
|     Alert    |    Active/Clear    |      Temp High Limit 3      |     int8_t     |        0x80        |            7           |
|     Alert    |    Active/Clear    |    Temp Critical Limit 3    |     int8_t     |        0x100       |            8           |
|     Alert    |    Active/Clear    |        Current Limit        |    uint16_t    |        0x200       |            9           |  

B. If subsystem is GPP and component ID is mSATA, parameter info could be as below: 

| Message Type |     Action Type    |    Parameter Info   |   Data Types   | Enumeration Values | Position in Data field |
|:------------:|:------------------:|:-------------------:|:--------------:|:------------------:|:----------------------:|
|    Config    |       Get/Set      |    Current Limit    |    uint16_t    |        0x01        |            0           |
|    Status    |         Get        |     Bus Voltage     |    uint16_t    |        0x01        |            0           |
|    Status    |         Get        |    Shunt Voltage    |    uint16_t    |        0x02        |            2           |
|    Status    |         Get        |       Current       |    uint16_t    |        0x04        |            4           |
|    Status    |         Get        |        Power        |    uint16_t    |        0x08        |            6           |
|     Alert    |    Active/Clear    |    Current Limit    |    uint16_t    |        0x10        |            0           |  

C. If subsystem is GPP and component ID is all component, parameter info could be as below:  

|  Message Type | Action Type | Parameter Info | Data Types | Enumeration Values | Position in Data field |
|:-------------:|:-----------:|:--------------:|:----------:|:------------------:|:----------------------:|
|    Command    |    Reset    |       -        |      -     |          -         |            -           |  

**X. SDR subsystem parameter Enumeration**  

A. If subsystem is SDR and component ID is FPGA, parameter info could be as below:  

| Message Type |     Action Type    |       Parameter Info      |   Data Types   | Enumeration Values | Position in Data field |
|:------------:|:------------------:|:-------------------------:|:--------------:|:------------------:|:----------------------:|
|    Config    |       Get/Set      |       Temp Low Limit      |     int8_t     |        0x01        |            0           |
|    Config    |       Get/Set      |      Temp High Limit      |     int8_t     |        0x02        |            1           |
|    Config    |       Get/Set      |    Temp Critical Limit    |     int8_t     |        0x04        |            2           |
|    Config    |       Get/Set      |       Current Limit       |    uint16_t    |        0x08        |            3           |
|    Status    |         Get        |        Temperature        |     int8_t     |        0x01        |            0           |
|    Status    |         Get        |        Bus Voltage        |    uint16_t    |        0x02        |            1           |
|    Status    |         Get        |       Shunt Voltage       |    uint16_t    |        0x04        |            3           |
|    Status    |         Get        |          Current          |    uint16_t    |        0x08        |            5           |
|    Status    |         Get        |           Power           |    uint16_t    |        0x10        |            7           |
|     Alert    |    Active/Clear    |       Temp Low Limit      |     int8_t     |        0x01        |            0           |
|     Alert    |    Active/Clear    |      Temp High Limit      |     int8_t     |        0x02        |            1           |
|     Alert    |    Active/Clear    |    Temp Critical Limit    |     int8_t     |        0x04        |            2           |
|     Alert    |    Active/Clear    |       Current Limit       |    uint16_t    |        0x08        |            3           |  

B. If subsystem is SDR and component ID is FX3, parameter info could be as below:  

|  Message Type | Action Type | Parameter Info | Data Types | Enumeration Values | Position in Data field |
|:-------------:|:-----------:|:--------------:|:----------:|:------------------:|:----------------------:|
|    Command    |    Reset    |       -        |      -     |          -         |            -           |  

C. If subsystem is SDR and component ID is all component, parameter info could be as below:  

|  Message Type |     Action Type    |    Parameter Info   |   Data Types   | Enumeration Values | Position in Data field |
|:-------------:|:------------------:|:-------------------:|:--------------:|:------------------:|:----------------------:|
|     Config    |       Get/Set      |    Current Limit    |    uint16_t    |        0x01        |            0           |
|     Status    |         Get        |     Bus Voltage     |    uint16_t    |        0x01        |            0           |
|     Status    |         Get        |    Shunt Voltage    |    uint16_t    |        0x02        |            2           |
|     Status    |         Get        |       Current       |    uint16_t    |        0x04        |            4           |
|     Status    |         Get        |        Power        |    uint16_t    |        0x08        |            6           |
|     Alert     |    Active/Clear    |    Current Limit    |    uint16_t    |        0x01        |            0           |
|    Command    |        Reset       |          -          |        -       |          -         |            -           |  

**XI. RFFE subsystem parameter Enumeration**  

A. If subsystem is RFFE and component ID is CH1 sensor or CH2 sensor, parameter info could be as below:

| Message Type |     Action Type    |       Parameter Info      |   Data Types   | Enumeration Values | Position in Data field |
|:------------:|:------------------:|:-------------------------:|:--------------:|:------------------:|:----------------------:|
|    Config    |       Get/Set      |       Temp Low Limit      |     int8_t     |        0x01        |            0           |
|    Config    |       Get/Set      |      Temp High Limit      |     int8_t     |        0x02        |            1           |
|    Config    |       Get/Set      |    Temp Critical Limit    |     int8_t     |        0x04        |            2           |
|    Config    |       Get/Set      |       Current Limit       |    uint16_t    |        0x08        |            3           |
|    Status    |         Get        |        Temperature        |     int8_t     |        0x01        |            0           |
|    Status    |         Get        |        Bus Voltage        |    uint16_t    |        0x02        |            1           |
|    Status    |         Get        |       Shunt Voltage       |    uint16_t    |        0x04        |            3           |
|    Status    |         Get        |          Current          |    uint16_t    |        0x08        |            5           |
|    Status    |         Get        |           Power           |    uint16_t    |        0x10        |            7           |
|     Alert    |    Active/Clear    |       Temp Low Limit      |     int8_t     |        0x01        |            0           |
|     Alert    |    Active/Clear    |      Temp High Limit      |     int8_t     |        0x02        |            1           |
|     Alert    |    Active/Clear    |    Temp Critical Limit    |     int8_t     |        0x04        |            2           |
|     Alert    |    Active/Clear    |       Current Limit       |    uint16_t    |        0x08        |            3           |  

B. If subsystem is RFFE and component ID is CH1 FE or CH2 FE, parameter info could be as below:

|  Message Type |      Action Type     |    Parameter Info    |   Data Types   | Enumeration Values | Position in Data field |
|:-------------:|:--------------------:|:--------------------:|:--------------:|:------------------:|:----------------------:|
|     Config    |        Get/Set       |         Band         |    uint16_t    |        0x01        |            0           |
|     Config    |        Get/Set       |         ARFCN        |    uint16_t    |        0x02        |            2           |
|     Config    |        Get/Set       |    TX Attenuation    |     int16_t    |        0x04        |            4           |
|     Config    |        Get/Set       |    RX Attenuation    |     int16_t    |        0x08        |            6           |
|     Status    |          Get         |     Forward Power    |    uint16_t    |        0x01        |            0           |
|     Status    |          Get         |     Reverse Power    |    uint16_t    |        0x02        |            2           |
|     Alert     |     Active/Clear     |     Forward Power    |    uint16_t    |        0x01        |            0           |
|     Alert     |     Active/Clear     |     Reverse Power    |    uint16_t    |        0x02        |            2           |
|    Command    |    Enable/disable    |           -          |        -       |          -         |            -           |  

C. If subsystem is RFFE and component ID is all component, parameter info could be as below:  

|  Message Type | Action Type | Parameter Info | Data Types | Enumeration Values | Position in Data field |
|:-------------:|:-----------:|:--------------:|:----------:|:------------------:|:----------------------:|
|    Command    |    Reset    |       -        |      -     |          -         |            -           |  
