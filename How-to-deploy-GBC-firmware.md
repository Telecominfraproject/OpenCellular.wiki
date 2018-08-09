# Overview

Open Cellular platforms use coreboot to initialize hardware and LinuxBoot to boot the target OS.

coreboot (https://www.coreboot.org (http://coreboot.org/)) is a small firmware core that is used to initialize critical hardware components, such as processor and DRAM. After hardware is sufficiently initialized, coreboot will load an embedded “payload” into memory and execute it. The payload used in Open Cellular is LinuxBoot (https://www.linuxboot.org (https://www.linuxboot.org/)) which consists of a Linux kernel and an initramfs (an embedded environment) that serves to load the final OS target from either local storage or via network.

Coreboot is duplicated in the Open Cellular github repository under firmware/coreboot: https://github.com/Telecominfraproject/OpenCellular/tree/master/firmware/coreboot


## How To's
- [How to coreboot](https://github.com/Telecominfraproject/OpenCellular/wiki/How-to-coreboot)
- [How to LinuxBoot](https://github.com/Telecominfraproject/OpenCellular/wiki/How-to-LinuxBoot)
- [How to systemboot](https://github.com/Telecominfraproject/OpenCellular/wiki/How-to-systemboot-(verifiedboot))

## Build a Rotundu image
In order to build the image follow the setup instructions in - [How to coreboot](https://github.com/Telecominfraproject/OpenCellular/wiki/How-to-coreboot)

### Put the binaries in the right place
You will need binaries which should be stored under 3rdparty/blobs/mainboard/opencellular/<board>
in the coreboot root directory.

### Set the config
Choose one of the matching configs in release/dev mode depending on the SPI flash size.

##### dev config 8MB
```
CONFIG_VENDOR_OPENCELLULAR=y
CONFIG_FSP_FILE="3rdparty/blobs/mainboard/$(MAINBOARDDIR)/fsp/baytrail/BAYTRAIL_FSP.fd"
CONFIG_HAVE_IFD_BIN=y
CONFIG_HAVE_ME_BIN=y
CONFIG_VBOOT=y
CONFIG_IFD_BIN_PATH="3rdparty/blobs/mainboard/$(MAINBOARDDIR)/fd_8M.bin"
CONFIG_NO_POST=y
CONFIG_CPU_MICROCODE_HEADER_FILES="3rdparty/blobs/mainboard/opencellular/rotundu/cpu/baytrail/microcode/M013067222D.h 3rdparty/blobs/mainboard/opencellular/rotundu/cpu/baytrail/microcode/M0130678815.h 3rdparty/blobs/mainboard/opencellular/rotundu/cpu/baytrail/microcode/M0130673321.h 3rdparty/blobs/mainboard/opencellular/rotundu/cpu/baytrail/microcode/M0130679901.h"
CONFIG_HAVE_FSP_BIN=y
CONFIG_NO_GFX_INIT=y
# CONFIG_DRIVERS_INTEL_WIFI is not set
CONFIG_DEFAULT_CONSOLE_LOGLEVEL_8=y
CONFIG_PAYLOAD_NONE=y
```

##### release config 8MB
```CONFIG_VENDOR_OPENCELLULAR=y
CONFIG_FSP_FILE="3rdparty/blobs/mainboard/$(MAINBOARDDIR)/fsp/baytrail/BAYTRAIL_FSP.fd"
CONFIG_HAVE_IFD_BIN=y
CONFIG_HAVE_ME_BIN=y
# CONFIG_DRIVERS_UART_8250IO is not set
CONFIG_VBOOT=y
CONFIG_IFD_BIN_PATH="3rdparty/blobs/mainboard/$(MAINBOARDDIR)/fd_8M.bin"
CONFIG_NO_POST=y
CONFIG_CPU_MICROCODE_HEADER_FILES="3rdparty/blobs/mainboard/opencellular/rotundu/cpu/baytrail/microcode/M013067222D.h 3rdparty/blobs/mainboard/opencellular/rotundu/cpu/baytrail/microcode/M0130678815.h 3rdparty/blobs/mainboard/opencellular/rotundu/cpu/baytrail/microcode/M0130673321.h 3rdparty/blobs/mainboard/opencellular/rotundu/cpu/baytrail/microcode/M0130679901.h"                                                                                                            
CONFIG_LOCK_MANAGEMENT_ENGINE=y
CONFIG_HAVE_FSP_BIN=y
CONFIG_NO_GFX_INIT=y
# CONFIG_DRIVERS_INTEL_WIFI is not set
CONFIG_DEFAULT_CONSOLE_LOGLEVEL_6=y
CONFIG_PAYLOAD_NONE=y
```

##### dev config 16MB
```
CONFIG_VENDOR_OPENCELLULAR=y
CONFIG_FSP_FILE="3rdparty/blobs/mainboard/$(MAINBOARDDIR)/fsp/baytrail/BAYTRAIL_FSP.fd"
CONFIG_CBFS_SIZE=0x003effc0
CONFIG_HAVE_IFD_BIN=y
CONFIG_HAVE_ME_BIN=y
CONFIG_FMDFILE="src/mainboard/$(CONFIG_MAINBOARD_DIR)/vboot-16M.fmd"
CONFIG_VBOOT=y
CONFIG_IFD_BIN_PATH="3rdparty/blobs/mainboard/$(MAINBOARDDIR)/fd_16M.bin"
CONFIG_NO_POST=y
CONFIG_COREBOOT_ROMSIZE_KB_16384=y
CONFIG_CPU_MICROCODE_HEADER_FILES="3rdparty/blobs/mainboard/opencellular/rotundu/cpu/baytrail/microcode/M013067222D.h 3rdparty/blobs/mainboard/opencellular/rotundu/cpu/baytrail/microcode/M0130678815.h 3rdparty/blobs/mainboard/opencellular/rotundu/cpu/baytrail/microcode/M0130673321.h 3rdparty/blobs/mainboard/opencellular/rotundu/cpu/baytrail/microcode/M0130679901.h"
CONFIG_HAVE_FSP_BIN=y
CONFIG_NO_GFX_INIT=y
# CONFIG_DRIVERS_INTEL_WIFI is not set
CONFIG_DEFAULT_CONSOLE_LOGLEVEL_8=y
CONFIG_PAYLOAD_NONE=y
```

##### release config 16MB
```
CONFIG_VENDOR_OPENCELLULAR=y                                                                                                                                                                                                                 
CONFIG_FSP_FILE="3rdparty/blobs/mainboard/$(MAINBOARDDIR)/fsp/baytrail/BAYTRAIL_FSP.fd"
CONFIG_CBFS_SIZE=0x003effc0
CONFIG_HAVE_IFD_BIN=y
CONFIG_HAVE_ME_BIN=y
CONFIG_FMDFILE="src/mainboard/$(CONFIG_MAINBOARD_DIR)/vboot-16M.fmd"
# CONFIG_DRIVERS_UART_8250IO is not set
CONFIG_VBOOT=y
CONFIG_IFD_BIN_PATH="3rdparty/blobs/mainboard/$(MAINBOARDDIR)/fd_16M.bin"
CONFIG_NO_POST=y
CONFIG_COREBOOT_ROMSIZE_KB_16384=y
CONFIG_CPU_MICROCODE_HEADER_FILES="3rdparty/blobs/mainboard/opencellular/rotundu/cpu/baytrail/microcode/M013067222D.h 3rdparty/blobs/mainboard/opencellular/rotundu/cpu/baytrail/microcode/M0130678815.h 3rdparty/blobs/mainboard/opencellular/rotundu/cpu/baytrail/microcode/M0130673321.h 3rdparty/blobs/mainboard/opencellular/rotundu/cpu/baytrail/microcode/M0130679901.h"
CONFIG_LOCK_MANAGEMENT_ENGINE=y
CONFIG_HAVE_FSP_BIN=y
CONFIG_NO_GFX_INIT=y
# CONFIG_DRIVERS_INTEL_WIFI is not set
CONFIG_DEFAULT_CONSOLE_LOGLEVEL_6=y
CONFIG_PAYLOAD_NONE=y
```

Write the configuration to the .config file in the coreboot root directory and run:
```bash
make menuconfig
```

### Choose a payload
Payload can be choosen via menuconfig.

#### SeaBIOS payload
Can be enabled via Payload -> Seabios in the coreboot menuconfig:

![](https://github.com/Telecominfraproject/OpenCellular/wiki/seabios_payload.png)

#### LinuxBoot payload
Can be enabled via Payload -> LinuxBoot in the coreboot menuconfig:

![](https://github.com/Telecominfraproject/OpenCellular/wiki/linuxboot_payload.png)

#### Systemboots VerifiedBoot payload

The process is complex, see the [verified boot documentation.](https://github.com/Telecominfraproject/OpenCellular/wiki/How-to-systemboot-(verifiedboot))

### Build the Image

##### Non LinuxBoot payload
```bash
make
```

##### LinuxBoot payload
```bash
LINUXBOOT_COMPILE=/absolute/path/to/your/arch-gcc-compiler- make
```

Afterwards you can create production keys, sign the image and flash it on the SPI flash. More information can be found at the [coreboot howto.](https://github.com/Telecominfraproject/OpenCellular/wiki/How-to-coreboot)

## Build a Elgon image

TBD