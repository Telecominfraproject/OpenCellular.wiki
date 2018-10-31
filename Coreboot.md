Coreboot is an open source firmware platform which provides the capability of customizing a bootloader for a variety of standard processor families like Intel, AMD etc. Core boot takes care of just bare minimum initialization of mainboard with peripherals, so this needs to be ported for every chipset and motherboard.

As OpenCellular Connect-1 platform is designed for open-source community, coreboot was one of the first choice for the bootloader.  Connect-1 platform has a General Base band and Computing Board having Intel Baytrail-I chipset.  There are couple of reference platform with Baytrail chipset available in coreboot baseline

## Coreboot Stages ##
Coreboot workflow has been divided into below 4 stages

**Boot block stage**

    * Making configuration to access the Flash
    * Allow memory-mapped PCI configuration access

**ROM stage**

	* Memory Initialization
	* Initialization of Program base addresses
	* Configuration of console devices
	* Initialization of SPI Devices
	* Initialization of the required GPIO pins

**RAM Stage**

	* CPU and PCI Bus enumeration and device initialization
	* Memory and Resource allocation for the devices

**Payload**

This is the last stage of coreboot after hardware initialization, which has additional boot logic. For OC-SDR, currently SeaBios is used as a payload for booting the Linux OS from device. Below configuration needs to be enabled at compile-time to select SeaBios payload.

		CONFIG_PAYLOAD_SEABIOS
		CONFIG_PAYLOAD_FILE=""
		CONFIG_SEABIOS_STABLE
		CONFIG_SEABIOS_BOOTLOADER_FILE
		CONFIG_PAYOAD_OPTIONS
		CONFIG_COMPRESSED_PAYLOAD_LZMA

## Intel Firmware Support Package (FSP) ##

This Intel FSP will be used as a binary package provided by Intel. This is used to initialize the CPU, memory controller, and Intel chipset.  This will be integrated in final coreboot rom package. OC-SDR device is compliant with FSP v1.0 specification.
The folder structure for the OpenCellular OC-SDR platform has been created similar to Intel/Minnowmax board. There are additional board specific configurations added as per GBC board design.  Main changes are specific to GPIO, I2C pin mappings and the peripherals connected i.e. device tree.  So OC-SDR specific changes are available in the “src/mainboard/opencellular/connect1” folder.

## OpenCellular OC-SDR Interfaces 
Below are device specific interfaces connected to Intel Baytrail-I in GBC board

| Device Interface          | Device Connected                     | Description                                                                                                           |
|---------------------------|--------------------------------------|-----------------------------------------------------------------------------------------------------------------------|
| DRAM[0],  DRAM[1]         | DIMM0 and DIMM1                      | Memory Devices are connected via DRAM interface.                                                                      |
| DDI [0]                   | DEBUG BOARD CONNECTOR                | Debug Board is connected via DDI interface.                                                                           |
| USB3                      | USB Switch                           | Debug board & Radio board connectors are connected with USB switch. This USB switch using USB3.0 interface with core. |
| USB 2.0 [0]               | RADIO BOARD CONNECTOR                | Radio board connector is connected using USB2.0[0] interface.                                                         |
| USB 2.0 [1],  USB 2.0 [2] | DEBUG BOARD CONNECTOR                | Debug board connectors are connected using USB2.0[1] & USB2.0[2] interfaces.                                          |
| USB 2.0 [3]               | TIVA IO                              | TIVA microcontroller IO is connected to the core with USB2.0[2] interface.                                            |
| SIO_I2C [0]               | PMIC                                 | PMIC device is connected to the core with I2C interface.                                                              |
| SIO_I2C [2]               | GBE PHY – 2                          | GBE Phy-2 device is connected to core with I2C interface.                                                             |
| SIO_UART [1]              | TIVA IO                              | UART interface is provided to access the TIVA Microcontroller from Intel.                                             |
| PCIE [0]                  | RADIO BOARD CONNECTOR                | Radio board connector is connected with the PCIE[0] interface.                                                        |
| PCIE [1]                  | GBE PHY – 1                          | GBE Phy-1 device is connected to the core with PCIE[1] interface.                                                     |
| PCIE [2]                  | GBE PHY – 2                          | GBE Phy-2 device is connected to the core with PCIE[2] interface.                                                     |
| SATA                      | MSATA CONNECTOR                      | mSATA connector is connected with the SATA interface.                                                                 |
| ILB_LPC                   | TPM                                  | TPM Module is connected to the core with LPC interface.                                                               |
| PMC                       | PMIC & RESET CONTROL                 | PMIC and Reset controls are connected with PMC interface.                                                             |
| PCU_SMB                   | DIMM0/1 SPD, GBE PHY1/2, TEMP SENSOR | DIMM0/1, GBE PHY ½ and Temperature sensor devices are connected with PCU SMB interface.                               |
| PCU_SPI                   | SPI BOOT FLASH                       | Boot flash device is connected with PCU SPI interface.                                                                |




## GPIO Pin Mappings ##
The General Purpose Input Output pins are configured for the below functionality. Most of these GPIOs can be used as legacy GPIOs through IO registers.

**GPIO SCORE Interface**

The GPIO South Core pins are used for the below functionality

| GPIO Number | Functionality         | Description                              |
|-------------|-----------------------|------------------------------------------|
| 15          | SPRINGVILLE_SMB_SEL   | Used to select the SPINGVILLE SMB        |
| 55          | ISO_TIVA_SOC_UART3_TX | Used for TIVA UART3 device Tx data line. |
| 57          | PCU_TXD               | Used for PCU UART Tx data line.          |
| 58          | ISO_TIVA_SOC_GPIO1    | Used for TIVA GPIO1 pin.                 |
| 59          | ISO_TIVA_SOC_GPIO2    | Used for TIVA GPIO2 pin.                 |
| 60          | ISO_TIVA_SOC_UART3_RX | Used for TIVA UART3 device Rx data line. |
| 61          | PCU_RXD               | Used for PCU UART Tx data line.          |


**GPIO SSUS Interface**

The GPIO South SUS pins are used for the below functionality.

| GPIO Number | Functionality     | Description                               |
|-------------|-------------------|-------------------------------------------|
| 0           | LAN_PCIE_CLKREQ1B | Used for PCIE Clock                       |
| 2           | SOC_TRXFE_GPIO1   | Used for TRXFE GPIO1 pin.                 |
| 3           | SOC_TRXFE_GPIO2   | Used for TRXFE GPIO2 pin.                 |
| 4           | SOC_TRXFE_GPIO3   | Used for TRXFE GPIO3 pin.                 |
| 5           | SOC_TRXFE_GPIO4   | Used for TRXFE GPIO4 pin.                 |
| 6           | TPM_GPIO_0        | Used for TPM GPIO0 pin.                   |
| 7           | TPM_GPIO_2        | Used for TPM GPIO1 pin.                   |
| 8           | SOC_USBSW_SEL     | Used to control the USB SW selection pin. |


**I2C Bus Mappings**

I2C is a two-wire bus for inter-IC communication. Data and clock signals carry information between the connected devices.
The following Pins are used for the I2C interfaces.

| Pins       | Functionality                                                                 | Description                                  |
|------------|-------------------------------------------------------------------------------|----------------------------------------------|
| PCU_SMB    | DIMM-0 SPD (0x50)                                                             | Access to the DIMM SPD device 0.             |
|            | DIMM-1 SPD (0x52)                                                             | Access to the DIMM SPD device 1.             |
|            | ADT7481 TEMP SENSOR (0x4C)                                                    | Access to the Temperature sensor.            |
|            | GBE-PHY-1 (0x??) / GBE-PHY-2 (0x??) - selectable via GPIO SPRINGVILLE_SMB_SEL | Access to the GBE Phy 1 or GBE Phy 2 device. |
| SIO-I2C[0] | PMIC                                                                          | Access to the PMIC Device.                   |
| SIO-I2C[2] | GBE-PHY-2 (0x??)                                                              | Access to the GBE-Phy 2.                     |


## Further Enhancements

Refer 'Embedded Boot Monitoring Protocol(EBMP) for boot progress mechanism.