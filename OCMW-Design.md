**OpenCellular Middleware (OCMW) Design**

**1. Introduction:**

OCMW, abbreviation of OpenCellular Middleware, is the component of the host software on Intel Processor of OpenCellular   Connect-1 platform. This is the component which provides user a communication medium to interact with TIVA through a CLI application.

OCMW is designed in such a way that any entity other than CLI application, can be integrated if required interface is developed.  This component provides a path to the user to send queries, requests on command-response basis to TIVA microcontroller through hardware interface like UART/ USB/ Ethernet.

This accepts the command from OCCLI and does parsing, packetizing and sending it to TIVA in OCMP packet format. OCMP protocol and packets will be explained in separate section. This protocol is mainly defined for communication from OC middleware to TIVA microcontroller.

**The below figure illustrate the interaction among CLI, MW, DB and TIVA.**


[[images/ocmw_arch.jpg]] 

**2.  Installation:**

Present OCMW code support all the three communication interfaces as mentioned above. By default, executable binaries will be generated for all the three interfaces.

Host application code can be downloaded from the github

https://github.com/markhor/OpenCellular.git

Copy OpenCellular/OCWare/host to Connect-1 GBC Intel host Processor.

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

In the OCMW, by default whole code will be considered for UART compilation. Those part of code which are separated by either INTERFACE\_ETHERNET or INTERFACE\_USB compiler flag are not for UART interface, but for _Ethernet_ or _Serial to USB_ interface respectively.



**3. OCMW Initialization:**

OCMW initialization comprises of below configuration setup steps before it starts any communication with TIVA.

* a. Initialize the Database.

* b. Initialize the CLI to MW communication.

  This communication is handled over UDP. There are two UDP ports for the communication:

  i)For all config, status and command operations, IP address and port number is dedicated and fixed. IP-address: &quot;127.0.0.1&quot;, Port Number- 5000

  ii)For synchronous ALERT notification to CLI, coming directly from TIVA.  IP address and port number is dedicated and fixed. IP-address : &quot;127.0.0.1&quot;, Port Number- 6000.

  If PORT is not available, UDP initialization routine fails, and program exits with error log.

* c. Initialize UART for TIVA communication.

  i)UART Interface – (INTEL UART port, TIVA UART port). &quot;/dev/ttyS4&quot; port(SIO\_UART1\_RXD, SIO\_UART1\_TXD) is dedicated for this communication from INTEL side, UART port 3 (PA4/SSI0XDAT0/U3RX, PA5/SSI0XDAT1/U3TX)is used on TIVA side.

  ii)USB Interface (serial over USB, INTEL UART port, TIVA USB port). Here &quot;/dev/ttyACM\*&quot;(USB\_DP[3],  USB\_DN[3]) is the port used for this communication. USB port 0 (PL6/USB0DP, PL7/USB0DM) is used on TIVA side.

  Note: The exact port number &quot;/dev/ttyACM\*&quot; is decided based on the availability of ttyACM port on runtime. So based on actual enumeration, &#39;\*&#39; can be any non-negative number.

* d. Initialize Ethernet (TCP socket) for TIVA communication.

   This is achieved by Marvel switch, where both Intel and TIVA are connected to this switch.  This is handled through TCP protocol.

  Currently static IP is being used, this can be changed to dynamic based on the deployment.

  IP-address: &quot;192.168.1.2&quot;, Port Number- 1000

  If PORT or IP-address is not available, TCP initialization routine fails, and program exits with error log.

* e. Initialize semaphore handler to signal from UART routine about data availability.

* f. Initialize semaphore handler to signal CLI about data availability from MW.

* g. Initialize semaphore handler to control the flow of POST message between INTEL and TIVA.

* h. Initialize the watchdog.

* i. Create the message parser thread to parse the message coming from TIVA to INTEL through Ethernet (TCP socket).

* j. Create the message parser thread to parse the message coming from TIVA to INTEL through UART.




**4. OCMW Communication to Database:**

In current design, there is an embedded SQLITE3 database used to store configuration, status and alert information. Different APIs are provided to handle the transactions of retrieving and storing data from/to the database.

Example:

ocmw\_db\_retrieve\_config\_msg\_frame\_from\_paramstr() is used to parse the CONFIG data coming from CLI.

ocmw\_db\_update\_config\_value\_from\_msgframe() is used to store the configuration to database if config is success on TIVA side.

**5. OCMW Message Communication Framework:**

  Below 2 sections describe the send (OMCW-&gt; TIVA) and receive (TIVA-&gt; OCMW) communication flow in detail:

* a) **Send Message Flow:**

  i) From cli, user will enter below command:

  set config bms.tiva.tslowlimit 45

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
	paramstr    = “bms.tiva.tslowlimit”
	paramVal    = 45	
       interface    = UART/USB/ETHERNET
```

  Now below database API is used to retrieve the information from paramstr:

  ocmw\_db\_ret **ocmw\_db\_retrieve\_config\_msg\_frame\_from\_paramstr** ( **char** \*paramstr, db\_tbl\_msgframe \*msgframe, **void** \*param\_value)



  db\_tbl\_msgframe \*msgframe provides below information to OCMW to form the packets in a format decodable at TIVA side:
```C
        Subsystem        = BMS(0x2)
        component        = 0x1
        param_id        = 0x1
```

  ii) Since OCMW has all the data needed to send it to TIVA, next stage is to packetize the message frame.

  From the param\_id, OCMW calculates the position of data and its datatype. This is based on the concept of lookup table.

Example:

Since the subsystem is BMS and message type is config, below lookup table is selected.

_int32\_t BMS\_ConfigParamSizebuf[] = {CHAR, CHAR, CHAR, SHORT};_

        Definition of element used in the lookup table
```C
typedef enum {
	VOID = 0,
	CHAR = 1,
	UCHAR = 1,
	SHORT = 2,
	USHORT = 2,
	INT = 4,
	UINT = 4,
	FLOAT = 4
} DATA_TYPE;
```
From this config lookup table, it can be seen that:

        position          = 0;
        datatype        = CHAR

**Data with the position inside packet frame**

| pos0 | pos1 | pos2 | pos3 | pos4 | pos5 | pos6 | pos7 |
|------|------|------|------|------|------|------|------|
| 45   |      |      |      |      |      |      |      |


Suppose we have the following info:
```C
        Subsystem        = BMS(0x2)
        component        = 0x1
        param_id        = 0x4
        paramValue  = 0xABCD
```
BMS\_StatusParamSizebuf[] = {_CHAR_, _SHORT_, _SHORT_, _SHORT_, _SHORT_};

In this case
        position        = CHAR + SHORT = 3
        datatype        = SHORT

**Data with the position inside packet frame**

| pos0 | pos1 | pos2 | pos3 | pos4 | pos5 | pos6 | pos7 | pos8 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
|   |   |   | **CD** | **AB** |   |   |   |   |



  iii) Next stage is to send the packet to TIVA. Here based on interface selected, packets will be sent to TIVA.

```C

switch (interface){
	case UART:
	case USB:
	/* Send the packetize data to tiva through uart*/
	ret = send_uart_msg_to_tiva((uint8_t *)&tivaMsgFrame, OC_TIVA_MSG_SIZE);
	break;	                            				
		
	case ETHERNET:
	/* Send the packetize data to tiva through ethernet*/
	ret = send_eth_msgto_tiva((int8_t *)&tivaMsgFrame, OC_TIVA_MSG_SIZE);
	break;

	default:
	break;
	}
```
* b) **Receive Message Flow:**

During OCMW initialization, below two threads are created to handle all incoming message communication from TIVA to INTEL.

 * ocmw\_thread\_ethmsgparser()  -   It handles incoming Ethernet packets
 * ccmw\_thread\_uartmsgparser() -   It handles incoming UART/(Serial to USB) packets.

 ocmw\_tiva\_msgparser() is the core function that handles all types of incoming message from TIVA to INTEL.

Here each incoming packet is broken into separate parameters like subsystem, componentId, actiontype, etc.

   Example: For command, set config bms.tiva.inacurrlimit 280

 i) From TIVA the reply message, following below information can easily be extracted:
```C
        actionType  = set
        msgType     = config
        Subsystem   = BMS(0x2)
        component   = 0x1
```

 ii) In this case, position and datatype of stored data is filtered. Here first thing is to check if paramId is valid or not.

        If param_id     = 0x08, then configuration is set correctly
else if param_id        = 0x00, then configuration is failed at TIVA side.

In case of successful configuration, exact data is filtered out using position and datatype based on below lookup table.

int32\_t BMS\_ConfigParamSizebuf[] = {_CHAR_, _CHAR_, _CHAR_, _SHORT_};

        position        = CHAR + SHORT = 3
        datatype        = SHORT

**Received data from TIVA with the position inside packet frame**

| pos0 | pos1 | pos2 | pos3 | pos4 | pos5 | pos6 | pos7 | pos8 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
|   |   |   | **CD** | **AB** |   |   |   |   |

Since the position is 3rd and datatype is short, we have the data field as

paramVal = 0xABCD

iii) If the configuration is successful, OCMW calls the following db API to update this configuration in database.

**ocmw\_db\_ret**  **ocmw\_db\_update\_config\_value\_from\_msgframe** (db\_tbl\_msgframe \*msgframe, void \*param\_value)

**       **

iv) If the configuration is stored successfully in the database, OCCLI is given the positive response about the command. Otherwise negative response is given to CLI.



**6. OCMW Packet flow diagram**

[[images/ocmw_msgflow.JPG]]
 
**Example Usage:**

Above send and receive part can be summarize by below example.

From CLI, user gives the below command on CLI console.

_opencellular# set config bms.tiva.tslowlimit 45_

If the configuration is successful from TIVA, then user get the below message.

_bms.tiva.tslowlimit: Success_

If the configuration fails on TIVA side, then user get the below message.

_bms.tiva.tslowlimit: Failed_

