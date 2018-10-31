**OpenCellular Middleware (OCMW) Design**

**1. Introduction:**

OCMW, abbreviation of OpenCellular Middleware, is the component of the host software on Intel Processor of OpenCellular   OC-SDR platform. This is the component which provides user a communication medium to interact with EC through a CLI application.

OCMW is designed in such a way that any entity other than CLI application, can be integrated if required interface is developed.  This component provides a path to the user to send queries, requests on command-response basis to TIVA microcontroller through hardware interface like UART/ USB/ Ethernet.

This accepts the command from OCCLI and does parsing, packetizing and sending it to EC in OCMP packet format. OCMP protocol and packets will be explained in separate section. This protocol is mainly defined for communication from OC middleware to TIVA microcontroller.

**The below figure illustrate the interaction among CLI, MW, Schema and EC.**


[[images/ocmw_arch_schema.PNG]] 

**2.  Installation:**

Present OCMW code support all the three communication interfaces as mentioned above. By default, executable binaries will be generated for all the three interfaces.

Host application code can be downloaded from the github

https://github.com/markhor/OpenCellular.git

Copy OpenCellular/OCWare/host to OC-SDR GBC AP host Processor.

Install the editline library by running the command:- sudo apt-get install libedit-dev.

Run the command, sudo make clean; make

Navigate to the bin directory, cd OpenCellular/OCWare/host/ocmw/bin

Below are the generated binaries related to MW:

* ocmw\_uart - Executable binary for UART interface.

* ocmw\_usb - Executable binary for Serial to USB interface.

* ocmw\_eth - Executable binary for Ethernet interface.

Below is the snippet of **Makefile** to generate those three binaries.
```C
#UART communication_
ocmw_uart:   $(OBJECTS)
	$(CC)  $(src_ocmw) -o $(output_dir)/ocmw_uart  $(LIBS) $(CFLAGS)

#UART to USB communication
ocmw_usb:   $(OBJECTS)
	$(CC)  $(src_ocmw) -o $(output_dir)/ocmw_usb  $(LIBS) $(CFLAGS) -DINTERFACE_USB

#Ethernet communication
ocmw_eth:   $(OBJECTS)
	$(CC) $(src_ocmw) -o $(output_dir)/ocmw_eth  $(LIBS) $(CFLAGS) -DINTERFACE_ETHERNET

```

**Note:**

In the OCMW, by default whole code will be considered for USB compilation. Those part of code which are separated by either INTERFACE\_ETHERNET or INTERFACE\_UART compiler flag are not for USB interface, but for _Ethernet_ or _Serial to UART_ interface respectively.



**3. OCMW Initialization:**

OCMW initialization comprises of below configuration setup steps before it starts any communication with EC.

* a. Initialize the CLI to MW communication.

  This communication is handled over UDP. There are two UDP ports for the communication:

  i)For all config, status and command operations, IP address and port number is dedicated and fixed. IP-address: &quot;127.0.0.1&quot;, Port Number- 5000

  ii)For synchronous ALERT notification to CLI, coming directly from EC.  IP address and port number is dedicated and fixed. IP-address : &quot;127.0.0.1&quot;, Port Number- 6000.

  If PORT is not available, UDP initialization routine fails, and program exits with error log.

* b. Initialize USB for EC communication.

  i)UART Interface – (AP UART port, EC UART port). &quot;/dev/ttyS4&quot; port(SIO\_UART1\_RXD, SIO\_UART1\_TXD) is dedicated for this communication from AP side, UART port 3 (PA4/SSI0XDAT0/U3RX, PA5/SSI0XDAT1/U3TX)is used on EC side.

  ii)USB Interface (serial over USB, AP UART port, EC USB port). Here &quot;/dev/ttyACM\*&quot;(USB\_DP[3],  USB\_DN[3]) is the port used for this communication. USB port 0 (PL6/USB0DP, PL7/USB0DM) is used on EC side.

  Note: The exact port number &quot;/dev/ttyACM\*&quot; is decided based on the availability of ttyACM port on runtime. So based on actual enumeration, &#39;\*&#39; can be any non-negative number.

* c. Initialize Ethernet (TCP socket) for EC communication.

   This is achieved by Marvel switch, where both AP and EC are connected to this switch.  This is handled through TCP protocol.

  Currently static IP is being used, this can be changed to dynamic based on the deployment.

  IP-address: &quot;192.168.1.2&quot;, Port Number- 1000

  If PORT or IP-address is not available, TCP initialization routine fails, and program exits with error log.

* d. Initialize semaphore handler to signal from UART routine about data availability.

* e. Initialize semaphore handler to signal CLI about data availability from MW.

* f. Initialize semaphore handler to control the flow of POST message between AP and EC.

* g. Initialize the watchdog.

* h. Create the message parser thread to parse the message coming from EC to AP through Ethernet (TCP socket).

* i. Create the message parser thread to parse the message coming from EC to AP through USB.

**4. OCMW Message Communication Framework:**

  Below 2 sections describe the send (OCMW-&gt; EC) and receive (EC-&gt; OCMW) communication flow in detail:

* a) **Send Message Flow:**

  i) From cli, user will enter below command:

  bms.ec.config.ts1.lowlimit set 45

  This command is sent to OCMW through UDP communication. Once the command packet is reached at the MiddleWare side, it  will invoke the below function:
```C
  int32_t ocmw_msg_packetize_and_send
  (
	uint8_t	actionType, uint8_t msgType, const int8_t *paramstr,
	uint8_t	interface, void *paramVal
  )
```

 Here 
```C
	actionType  = set
	msgType	    = config
	paramstr    = “bms.ec.config.ts1.lowlimit”
	paramVal    = 45	
       interface    = USB/UART/ETHERNET
```

   Now schema is used to retrieve the information from paramstr:

   Now below database API is used to retrieve the information from paramstr:

  int32\_t **ocmw\_parse\_msgframe** ( **const** Component \*compBase, stMsgFrame \*msgframe, **uint8_t** \*actiontype , ocmwSchemaSendBuf \*ecSendBuf)



  stMsgFrame \*msgframe provides below information to OCMW to form the packets in a format decodable at EC side:
```C
        Subsystem        = BMS(0x2)
        component        = 0x1
        msgtype          = Config
        paramId          = 0x1
```

  ii) Since OCMW has all the data needed to send it to EC, next stage is to packetize the message frame.

  From the paramId, OCMW calculates the position of data and its datatype. This is based on parameter position and data type defined in schema.

Example:

Since the subsystem is BMS and message type is config, below .
```C
static const Driver SE98A = {
    .name = "SE98A",
    .status = (Parameter[]){
        { .name = "temperature", .type = TYPE_INT8 },
        {}
    },
    .config = (Parameter[]){
        { .name = "lowlimit", .type = TYPE_INT8 },
        { .name = "highlimit", .type = TYPE_INT8 },
        { .name = "critlimit", .type = TYPE_INT8 },
        {}
    },
    .alerts = (Parameter[]){
        { .name = "AAW", .type = TYPE_INT8 },
        { .name = "ACW", .type = TYPE_INT8 },
        {}
    },
};

```
        Definition of element used in schema driver
```C

static const char DATA_TYPE_MAP[] = {
    [TYPE_INT8]   = "int8",
    [TYPE_UINT8]  = "uint8",
    [TYPE_INT16]  = "int16",
    [TYPE_UINT16] = "uint16",
    [TYPE_UINT32] = "uint32",
    [TYPE_UINT64] = "uint64",
    [TYPE_STR]    = "string",
    [TYPE_BOOL]   = "bool",
    [TYPE_ENUM]   = "enum",
};



```
From this schema, it can be seen that:

        position          = 0;
        datatype          = int8

**Data with the position inside packet frame**

| pos0 | pos1 | pos2 | pos3 | pos4 | pos5 | pos6 | pos7 |
|------|------|------|------|------|------|------|------|
| 45   |      |      |      |      |      |      |      |


Suppose we have the following info:
```C
        Subsystem        = BMS(0x2)
        component        = 0x1
        param_id         = 0x4
        paramValue       = 0xABCD
```
```C
static const Driver INA226 = {
    .name = "INA226",
    .status = (Parameter[]){
        { .name = "busvoltage", .type = TYPE_UINT16 },
        { .name = "shuntvoltage", .type = TYPE_UINT16 },
        { .name = "current", .type = TYPE_UINT16 },
        { .name = "power", .type = TYPE_UINT16 },
        {}
    },
    .config = (Parameter[]){
        { .name = "currlimit", .type = TYPE_UINT16 },
        {}
    },
    .alerts = (Parameter[]){
        { .name = "Trip_High_Limit", .type = TYPE_UINT16 },
        { .name = "Trip_Critical_Limit", .type = TYPE_UINT16 },
        {}
    },
};
```

In this case
        position        = 6
        datatype        = TYPE_UINT16 

**Data with the position inside packet frame**

| pos0 | pos1 | pos2 | pos3 | pos4 | pos5 | pos6 | pos7 | pos8 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
|   |   |   |  |  |   |   **CD** |  **AB** |   |



  iii) Next stage is to send the packet to EC. Here based on interface selected, packets will be sent to EC.

```

switch (interface){
	case UART:
	case USB:
	/* Send the packetize data to EC through usb*/
	ret = send_uart_msg_to_ec((uint8_t *)&ecMsgFrame, OC_EC_MSG_SIZE);
	break;	                            				
		
	case ETHERNET:
	/* Send the packetize data to EC through ethernet*/
	ret = send_eth_msgto_ec((int8_t *)&ecMsgFrame, OC_EC_MSG_SIZE);
	break;

	default:
	break;
	}
```
* b) **Receive Message Flow:**

During OCMW initialization, below two threads are created to handle all incoming message communication from EC to AP.

 * ocmw\_thread\_ethmsgparser()  -   It handles incoming Ethernet packets
 * ocmw\_thread\_uartmsgparser() -   It handles incoming USB/(UART) packets.

 ocmw\_ec\_msgparser() is the core function that handles all types of incoming message from EC to AP.

Here each incoming packet is broken into separate parameters like subsystem, componentId, actiontype, etc.

   Example: For command, bms.ec.config.ts1.critlimit set 80

 i) From EC the reply message, following below information can easily be extracted:
```C
        actionType  = set
        msgType     = config
        Subsystem   = BMS(0x2)
        component   = 0x1
```

 ii) In this case, position and datatype of stored data is filtered. Here first thing is to check if paramId is valid or not.

        If param_id     = 0x04, then configuration is set correctly
else if param_id        = 0x00, then configuration is failed at EC side.

iii) If the configuration is successful, OCCLI is given the positive response about the command. Otherwise negative response is given to CLI.



**5. OCMW Packet flow diagram**

[[images/ocmw_msgflow_schema.PNG]]
 
**Example Usage:**

Above send and receive part can be summarize by below example.

From CLI, user gives the below command on CLI console.

opencellular# bms.ec.config.ts1.lowlimit set 45

If the configuration is successful from EC, then user get the below message.

bms.ec.config.ts1.lowlimit: Success

If the configuration fails on EC side, then user get the below message.

bms.ec.config.ts1.lowlimit: Failed

