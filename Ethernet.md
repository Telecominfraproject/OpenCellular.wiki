# ETHERNET SUBSYSTEM DESIGN  
**Hardware Connection:**  
In Opencellular OC-SDR platform, Ethernet SW subsystem consists of one 5-port Marvell switch (88E6071H). Purpose of this Marvell switch is to connect Intel & Tiva to external ethernet network over two RJ-45 ports.  

Total of 5 MDI ports of 88E6071H is connected to:  

Port - 0: Tiva TM4C1294NCPDT  
Port - 1: PSE: RJ-45  
Port - 2: PD: RJ-45   
Port - 3: Intel through Springville MDI to PCI-E Bridge  
Port - 4: Not connected  


[[images/Eth01.png]]   


**Ethernet Interface & Subsystem**  

**Brief definition:**  

**Ethernet Interface:**  
Ethernet Interface is the actual interface (data path) from Tiva to external RJ-45 port through Marvell switch.  

**Ethernet SW Subsystem:**   
Ethernet subsystem is the module (task) written in TI RTOS which handles the command response queries for Marvell switch from the Intel(over UART/Ethernet/USB2.0 interface) or other Master (Over Ethernet connected to RJ-45)  

**Initialization sequence:**  
* **1.	EMAC initialization:**  
		Before the individual tasks are spawned (GPP, BMS, RF, Ethernet etc), EMAC module internal to TIVA will be initialized first. That is done in main() function itself. Board_initEMAC() will do EMAC module initialization. Internal EMAC module initialization & link check will be done by library function call Board_initEMAC () and subsequent calls internal to EMAC lib. Tiva Emac module functionalities like Tiva-Marvell SW link check, and initialization etc are defined in emac.c.  
* **2.	Network stack Initialization:**  
		NDK from TI has been used to handle all network related functionalities required.
		Default NDK library is found in the {TI Installation directory}/tirtos_tivac_2_xx_xx_xx/products/ndk_2_xx_xx_xx/.
		Once the NDK is included in the RTOS code it will take care of the Network software stack initialization. Depending on the other sub-modules like TCP, UDP, IP, ICMP etc  which are included in RTOS configuration, it will allow user to use the respective built-in library functions for those sub-modules (socket creation, binding, listening, send/receive, ping response, packet parsing and other related) functionalities.  
		As soon as scheduler starts (BIOS_start ()), global NDK stack thread will start running automatically that will call networkOpenHook () function defined in tcp_tx_rx.c file. This function spawns one task called tcpHandler.  
		tcpHandler thread listens over for socket for connection. (tcp, Port #1000). If connection is established with any client it will spawn two more threads:  
			-	tcp_Tx_worker  
			-	tcp_Rx_worker  
		tcp_Tx_worker thread will receive the data over the port #1000 from the bound socket from the client and forward the data to the Gossiper task.  
		Tcp_Rx_worker thread will receive the processed message frame as a buffer from the messageQ ethTxMsgQueue and transmits over the network by calling send() api.  
* **3.	Ethernet subsystem (Task) initialization:**  
		With BIOS_start(), Ethernet subsystem task will get spawned by the Big brother task. This task will check if Marvell Switch is functional & attached by reading PHY ID constant registers. Once this is done,  it will go in continuous loop checking for the config, status & alert Messages over UART/Ethernet/USB interface from Bigbrother task.  


**MAC and IP Address Assignment**  
By default NO MAC address is flashed in TIVA micro controller. User needs to flash it during production or development. One need to use the LMFlasher tool from Texas instruments to flash it.  
Below screenshot depicts this operation. The MAC address is user defined and will be flashed in User registers.
[[images/Eth02.png]]   
 
IP can be assigned in two ways:   
	-	Static   
	-	Dynamic (DHCP)  
By default, in RTOS code IP address is statically assigned (in .cfg file). It is 192.168.1.2.   
[[images/Eth03.png]]   
 
If it needs to be changed to dynamically (DHCP protocol) assigned, it can be done by changing options in .cfg file. This requires re-compilation of the RTOS code.  
[[images/Eth04.png]]   
   

**Ethernet HW Control**  
In Ethernet module, first initialization of Marvell switch happens by hard resetting the Marvell switch. This is done by applying negative pulse on TIVA_ETHSW_RESET pin. This initializes the Marvell switch to default state. All ports are in Auto-negotiation mode.  
Required semaphores and message queues are created in the initialization sequence of the subsystem task itself. And then it goes to wait for semaphore.

Below are HW controls provided to initialize, configure, status and alert functionalities.

Some important GPIOs of from TIVA to 88E6071H are:  
* ETH_SW_TIVA_INT (Port P.5) – Connected to 88E6071H interrupt pin (INTn)  
* ETH_SW_TIVA_MDC(Port C.6) –  Connected to 88E6071H Management Data Clock pin (MDC_CPU)  
* ETH_SW_TIVA_MDIO(Port C.7) - Connected to 88E6071H Management Data IO pin (MDIO_CPU)  
* TIVA_ETHSW_RESET(Port M.5) – Connected to 88E6071H Reset pin (RESETn)    
* TIVA_ETHSW_NOCPU(Port M.6) – Connected to 88E6071H No CPU pin (NO_CPU)    


**Ethernet subsystem Alerts:**  
Marvell switch has one interrupt pin (ETH_SW_TIVA_INT) which is connected to the TIVA microcontroller. Any of following event for any of the 5 port triggers, interrupt pin will be asserted.  
Typical events are:  
	- Auto-negotiation completed for any of the 5 ports  
	- Speed change  
	- Duplex change  
	- Jabber detection  
	- Wake up or energy detection   
	- Link status change   
	- Crossover detection  
	- Page Receive interrupt  
In case of Alert, the alert manager will post the ALERT message frame to the Ethernet subsystem whenever the (Ethernet Interrupt pin - Port P.5) is asserted.  
After reading from the Marvell Switch Interrupt status register and determining which event/events have been occurred, appropriate fields in pData, parameter id & component ID fields are filled and passed to the Gossiper and it will pass the alert info to the application over any of the interface.  
Alert manager will post the alert once any event occurs. Reading the interrupt status register will clear and de-assert the interrupt.  

**Flow of message frame parsing:**  
The command can be received over UART/USB/Ethernet. As Ethernet, UART and USB hardware interfaces are initialized before the Ethernet SW task, commands can be received over any of these interfaces.   
Once command is received by any of this interface and forwarded by gossiper and big brother tasks to ethernet task, it will be processed by the ethernet task. Gossiper and Bigbrother task will feed the actual message for processing to Ethernet task.  
[[images/Eth05.png]]   
 
In the ethernet task, it will check for appropriate message type like CONFIG/STATUS/ALERT etc and ACTION type (GET/SET/ENABLE/DISABLE etc).  
If any registers of Marvell Switch are required to be accessed by Ethernet task, this will be handled by MDC/MDIO bit-banging module. For status and configuration of Marvell switch, MDC/MDIO bit-banging read-write APIs are called to access Marvell Switch registers.  

Message frame for different scenarios like Config, Status & Alert will be added in later section of OCMP message frames for all subsystems.  


Once the Message frame is filled with the appropriate fields (In case of the STATUS request) reading Switch internal registers over MDC/MDIO, or setting the Marvell Switch registers by writing into it from appropriate fields of message frame as per param field and config request, it will be forwarded back to higher level tasks (Big brother and gossiper and then to appropriate interface Tx task.)  

  
**MDC/MDIO Bit banging driver:**  
In OC-SDR board, TM4C1294NCPDT micro controller controls the Marvell PHY over MDC/MDIO (Management Data IO). But as microcontroller does not contain dedicated module for the MDC/MDIO, two GPIOs (Port C.6 & C.7) are connected to the Marvell Switch’s 88E6071H’s MDC/MDIO pins. And MDIO is simulated on these two pins by bit-banging. Simple read/write callbacks are implemented in mdio module (mdio_bb.c).  
 


   


