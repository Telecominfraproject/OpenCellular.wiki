# Introduction 
 
This document describes about the details of the setup required for building and installing OpenCellular images.
There are four basic things which need to be programmed in OpenCellular
1. [EEPROM with Version Information](#eeprom-programming)
2. [Coreboot in SPI NOR flash](#building-and-flashing-coreboot)
3. [Firmware in Tiva MCU](#building-and-installing-tiva-firmware)
4. [X86 with host software and GSM Stack](#msata-os-preparation-steps)

# EEPROM Programming
## Prerequisite
    1. Aardvark I2C/SPI Host Adapter.
    2. Data to be written will be provided to you in the form of one batch file and a xml file. 
    3. A system with Ubuntu 14.04.5 installed to execute batch files.

## Preparing Setup
1. Download Control Center Serial Software v3.84 (Linux)for the Aadvark.

   https://www.totalphase.com/products/control-center-serial-376/
   

   [[images/eeprom/oc_cc_download.png]]


2. Install the dependencies for the Aardvark software.

     sudo apt-get libusb-dev

     sudo dpkg --add-architecture i386

     sudo apt-get update 

     sudo apt-get install libncurses5:i386 libc6:i386 zlib1g:386 libstdc++6:i386 libgtk2.0-0:i386 libpango1.0-0:i386 libxxf86vm1:i386 libsm6:i386
  
3. Download USB driver for the Aardvark.

   https://www.totalphase.com/products/usb-drivers-linux
   
   [[images/eeprom/oc_usbdriver_download.png]]

4. Unpack control-ctr-serial-linux-i686-v3.84_linux.zip
5. Unpack USB driver tp-usb-drivers-v2.14.zip

   [[images/eeprom/oc_unpack_usb.png]]
   
6. Copy 99-totalphase.rules to /etc/udev/rules.d
7. chmod 644 /etc/udev/rules.d/99-totalphase.rules
8. Copy aardvark.usermap to /etc/hotplug/usb
9. chmod 755 /etc/hotplug/usb/aardvark
10. chmod 644 /etc/hotplug/usb/aardvark.usermap
11. Set the environment variable,export USB_DEVFS_PATH=/proc/bus/usb

    
## Steps for programming EEPROM
1. Run terminal and go to the installation directory where controlctr is.
     
[[images/eeprom/oc_cc_folder.png]]

2. Copy the provided batch file <oc_eeprom.batch> and <oc_eeprom.xml> to connect folder.

3. Run controlctr -b <connect/oc_eeprom.batch>

[[images/eeprom/oc_eeprom_program.png]]

# Building and Flashing Coreboot 

## Building Coreboot
### Prerequisite

    Ubuntu 14.04.5 LTS

### Dependency

Kindly install the below packages before starting the coreboot compilation procedure,

    $ sudo apt-get install git m4 bison flex clang zlib1g-dev

Below steps are used to compile the coreboot with the changes of Opencellular OC-SDR platform

### Downloading the Opencellular Coreboot patch from github

Create a directory with name of gbc_app

    $ mkdir gbc_app

    $ cd gbc_app

Clone the required patch files from the Opencellular github

Kindly check the login credential before cloning the Opencellular source from github.

    $ git clone https://github.com/markhor/OpenCellular

This will create a directory called OpenCellular/ in the directory that the command was run.

The below patch files are required for the Opencellular coreboot changes,

    1. opencellular-coreboot-3rdparty-blobs.patch
    2. opencellular-coreboot.patch

The file location is:
               **gbc_app/OpenCellular/software/patches/coreboot**

### Downloading the Coreboot master Source from github

The coreboot source download may take a few minutes.

Create a directory with name of gbc_coreboot

    $ mkdir gbc_coreboot

    $ cd gbc_coreboot

    $ git clone http://review.coreboot.org/coreboot

    Cloning into 'coreboot'...

    remote: Counting objects: 35863, done

    remote: Finding sources: 100% (24537/24537)

    remote: Total 167717 (delta 11917), reused 163083 (delta 11917)

    Receiving objects: 100% (167717/167717), 47.14 MiB | 2.60 MiB/s, done.

    Resolving deltas: 100% (121812/121812), done.

    Checking connectivity... done

This will create a directory called coreboot/ in the directory where those above commands were run.

    $ cd coreboot

    $ git submodule update --init --checkout

Copy the opencellular OC-SDR patch files into coreboot directory.

    $ cp -r ~/gbc_app/OpenCellular/software/patches/coreboot/opencellular-coreboot* ~/gbc_coreboot/coreboot/

Below are the two steps for configuring the github sign-off settings,

    $ git config --global user.email "you@example.com"

    $ git config --global user.name "Your Name"

Kindly follow the below steps to upload the patches and compile the coreboot for Opencellular OC-SDR device

    $ git checkout 49f7dd9

    $ git apply --stat opencellular-coreboot.patch

    $ git apply --check opencellular-coreboot.patch

    $ git am --signoff < opencellular-coreboot.patch

    $ mv opencellular-coreboot-3rdparty-blobs.patch 3rdparty/blobs/

    $ cd 3rdparty/blobs

    $ git checkout cca0337

    $ git apply --stat opencellular-coreboot-3rdparty-blobs.patch

    $ git apply --check opencellular-coreboot-3rdparty-blobs.patch

    $ git am --signoff < opencellular-coreboot-3rdparty-blobs.patch

Make the coreboot with the below commands

    $ make crossgcc-i386

    $ cp config.connect1 .config

    $ make

After successful compilation, the **coreboot.rom** file will be created on the **build** folder.

## Flashing Coreboot

### Prerequisite

1. Host Machine should have windows 7/8 operating system.
        
2.  DediProg USB interface software and Programming are available in the below link. 
	
    http://www.dediprog.com/download?u=42&l=SF100+ISP+IC+Programmer
     
3. Kindly download and install the WinUSB_Driver and SF100 Flash programmer tool on the Host machine from the above link.
	
4. Kindly make sure the hardware connectivity between the OpenCellular OC-SDR GBC board and SF100 flash programmer is  proper.

[[images/manual/sf_img_001.png]]

### Flashing Procedure

1. Open the installed SF100 Flash programmer application called **DediProg Engineering**. It will automatically find and display the available flashes connected with the mother board.

[[images/manual/sf_img_002.png]]

2. Select the appropriate Flash device (W25Q64DW for Rev C GBC) and Click **OK** to proceed the next step.

3. We need to configure the voltage level by selecting the **Config** option in the Tool bar.

Then Select the **Miscellaneous Settings** from the **Advanced Settings** window and follow the below steps. 

1. Configure the required voltage level (3.5) in the Vcc option by selecting the **Manual select Vcc** check box option.

2. Select **Using Fixed Vcc** radio button and **3.5V** option.

[[images/manual/sf_img_003.png]]

4. Then Select **OK** to proceed the next step.

5. Select the **File** option in the Tool bar, the below dialog box will pop-up

[[images/manual/sf_img_004.png]]

6. Select the required **coreboot.rom** file to program then click **OK**.

7. After selecting the coreboot.rom file, Select the **Prog** option in the Tool bar.

8. It will try to program the **coreboot.rom** file into the SF100 Flash Memory. Once programming is success, we can see **Programming OK** message on the GUI console.

	Also the green color LED (Pass indication LED) will glow on the Debugger.

[[images/manual/sf_img_005.png]]

9. After this, we need to press the start button on the SF100 programmer in order to start the Flash chip (SPI Flash) programming. It will write the coreboot.rom file into SPI Flash.

[[images/manual/sf_img_006.png]]

10. We can see **Identify Chip Ok**, **Programming OK** and **Checksum Identical** messages in sequence on the GUI console. After successful programming, remove the programmer and boot the system.


### References
1. SF100 Serial Flash Programmer.


# mSATA OS Preparation Steps: 

## Prerequisite

    Ubuntu 14.04.5 64 bit LTS ISO.
    Below images are having 14.04.4 Ubuntu, but preferred OS for OC-SDR is 14.04.5 64 bit.

### Method 1 (Using image file)

1.	Use Ubuntu desktop machine to program the mSATA. 
2.	Copy “oc.dd.gz” in to Ubuntu machine. This is for currently available msata image on FTP site.
3.	Connect mSATA programmer with device and check the mSATA device node name(sda or sdb)
4.	Run the below commands in the console,
5.	$ cd ~/Desktop/
6.	$ cat oc.dd.gz | gunzip | sudo dd of=/dev/sdX   - Check the device node name before running this command.

It will take ~40mns(Tested on intel-i5, 2.4GHz, with 8GB RAM) to program the mSATA device. We can use the device once the disk copy completes. 

### Method 2
1. Boot the machine with Ubuntu 14.04.5.

2. Try Ubuntu 
 
 [[images/OS01.png]]  

3. Run the Install Ubuntu 14.04.5 application on the desktop
 
[[images/OS02.png]]  

4. Select user Language

[[images/OS03.png]]  

5. Select Time zone

[[images/OS04.png]]  
 
5. Select Keyboard layout

[[images/OS05.png]]  

6. Select Continue button to proceed
 
[[images/OS06.png]]  
 
7. Select the option 'Something else' and press Continue button to proceed.

[[images/OS07.png]]  

8.Use '+','-' or 'Change' buttons to partition the mSATA storage for OS installation

[[images/OS08.png]]  

9.Partition the mSATA as detailed below. 2 15GB partition sda2 and sda3 are for Normal and Recovery partition, named as OpenCellular OS- A and OpenCellular OS-B, respectively.

Below device partition names - 'dev/sdax' may vary system to system. But the size, partition type, and the mount section need to remain same.

 a. Device    Type         Mount    Size
/dev/sda1 Primary/ext4 256MB
 
 [[images/OS09-1.png]]  
 
 
 b. /dev/sda2 Primary/ext4 15000MB

 [[images/OS09-2.png]]  
 
 
 c. /dev/sda3 Primary/ext4 15000MB 
 
  [[images/OS09-3.png]]  

 d. /dev/sda4 Logical/ext4 /home 10000MB
 
  [[images/OS09-4.png]]
  
 e. /dev/sda5 Logical/ext4 /tmp 3000MB
 
   [[images/OS09-5.png]]
   
 f. /dev/sda6 Logical/ext4 /var 10000MB
 
   [[images/OS09-6.png]]
 
 g. /dev/sda7 Logical/ext4 /backup 6000MB
 
  [[images/OS09-7.png]]

 h. /dev/sda8 Logical/swap 3000MB
 
  [[images/OS09-8.png]]
  
10. Select the 'Device for boot loader installation' to '/dev/sda2';

[[images/OS10.png]]  

11. Press Continue; to the pop-ups shown beside to proceed in installation.

[[images/OS11-1.png]]  
[[images/OS11-2.png]]  
[[images/OS11-3.png]]  
[[images/OS11-4.png]]  

12. User details
Username: oc Password: 123 
Computer name: connect1

Press Continue and wait for installation to complete.
 
[[images/OS12.png]]  

13. Press Continue Testing; button when the pop-up beside comes after OS installation completes.

[[images/OS13.png]]  

14. Open Terminal window

[[images/OS14.png]]  

15. Run the commands from oc_post_os_install.sh script on the terminal with root privilege. Or run the commands in the script manually as root user. This script is available at https://github.com/markhor/OpenCellular/tree/master/software/OC_SetUpScripts

This scripts need to be modified appropriately for 'dev/sdax' names as per the partitioning.

ubuntu@ubuntu:~# sudo -i

root@ubuntu:~# sh oc_post_os_install.sh

Reference grub.cfg is also available at above github link.

After completing above steps, grub.cfg need to be same as the reference one for proper functioning.
 
16. Reboot the target and press SHIFT key continuously until the screen show the GRUB loader.
(It is loading the GRUB installed in the /boot directory of /dev/sda2). 

[[images/OS16.png]]  

17. When Opencellular OS – A; is pressed, and booted in, then from the terminal, check the mounted partitions with 
'cat /proc/mounts' command, /dev/sda2 is mounted as in READ-ONLY mode

[[images/OS17.png]]  

18. When Opencellular OS – B is pressed, and booted in, then from the terminal check the mounted partitions with 'cat /proc/mounts' command, /dev/sda3 is mounted as in READ-ONLY mode

[[images/OS18.png]]  


## Directory structure for OC-SDR hardware:

Copy the below mentioned scripts into the /home/oc in folder of the target system and run the same with the below sequence,

	1.    oc_packages_install.sh
	2.    oc_osmo-install.sh 

These scripts are available at https://github.com/markhor/OpenCellular/tree/master/software/OC_SetUpScripts

 
1. Run oc_packages_install.sh script. It is used to create the folder structure and install the dependency packages on the base partition.

2. Run oc_osmo-install.sh script. It is used to install the osmo related packages into the system. 

The following directory structure will be created for OC-SDR host software after the successful execution of the above scripts.

Assumption: user name is 'oc' for OC-SDR hardware.

i) /home/oc/host/ocmw--- This will contain all installables for ocmw host application

ii) /home/oc/host/backup -- This will contain current executables and database file and respective checksums for ocmw in a file. 
							This is planned for any future recovery mechanism implementation.

iii) /home/oc/gsmstack --This will contain all installables for uhd driver and osmo stack

iv) /home/oc/utils -- This will contain required drivers, utilities for OC-SDR hardware. Initially, it will contain springville ethernet driver installation files.

The structure of oc home directory, backup directory and usr/local will be similar as shown below:

[[images/oc_fs_home_struct.png]]

[[images/oc_fs_backup_struct.png]]

[[images/oc_fs_usrlocal_struct.png]]

### Building OC Host Software
---------------------------------------------
OpenCellullar host application runs on Intel processor. It consists of middleWare in short ocmw and command line interface in short occli. Host application can be downloaded from the github https://github.com/markhor/OpenCellular.git

Below is the procedure to build host sw on any remote/local build server and take the required installables on OC-SDR hardware

    1) git clone https://github.com/markhor/OpenCellular.git

	2) Go to OpenCellular/software/OCWare/host.

    3) Install the editline library by running the command sudo apt-get install libedit-dev.

    4) Run the command, sudo make clean;make

    5) Navigate to the bin directory, cd OpenCellular/software/OCWare/host/bin

    6) Below are the items present in bin directory using ls command, which can be used for testing

		a. ocmw_eth is used when OC-SDR is connected through Ethernet  

		b. ocmw_uart is used when OC-SDR is connected through UART  

		c. ocmw_usb is used when OC-SDR is connected through USB  

		d. occli is used to run the ocmw commands in interactive shell mode  

		e. occmd is used to run ocmw commands in direct commandline mode

	  This approach will be used during initial development and testing. 

	7) Copy bin folder to OC-SDR hardware to the directory - /home/oc/host/ocmw
 
Note: For initial development and testing, steps 1 to 5 can be done directly on OC-SDR hardware.
 
### Building UHD Driver and GSM osmo stack
---------------------------------------------

Below procedure will discuss the building of uhd driver and gsm osmo stack on local/remote build server and then copy required files to OC-SDR hw.

1. Latest stack build scripts are available in below location in dropbox:

\Connect1 for Sanmina\Software\Latest_OsmoBuild_Scripts

There are 2 patches available which include changes for OC-SDR to identify SDR as OCR01 in this folder under input_files.

These are using vid=0x2500 and pid=0x0020 which are used for Ettus Research SDR B210 board.

Note: Once vid and pid for OC-SDR is finalized, there will be changes in uhd stack to handle this in fx3 firware hex file and uhd host sw. Those changes will be added in separate section later.

2. Run setup.sh - This will build uhd and all required osmo-stack components with changes for OC-Connect1.

While running this script, user will be asked for below option:

Select yes(Y/y) to make rootfs or no(N/n) to install directly in filesystem respectively

To build on OC-SDR HW directly, select - N/n(default install dir: /usr/local)
To build on local/remote build server, select- Y/y ( install dir: /usr/local/osmo_built)


If it is built on remote server, below procedures need to be followed when user login for the first time in either Normal or Recovery partition to copy the required installables.

1)Please copy osmo_built.tar.xz, install_dependency.sh and copy-osmo-built files to OC-SDR hardware under directory in backup drive /backup/gsmstack.

	Reference osmo_built.tar.xz is also copied at dropbox location: \Connect1 for Sanmina\Software

	As these partitions are created read-only, we need to change this to read-write only when required to copy this.

2) sudo -i and enter into root mode
3) change the filesystem from readonly to read write 
   mount -o remount, rw / mount -o remount, rw /backup
4) Copy osmo_built.tar.xz, install_dependency.sh and copy-osmo-built to /backup/gsmstack.

For installing and configuring osmo-stack, 

1) sudo -i and enter into root mode
2) Run install_dependency.sh -------This will install all the dependencies for ocmw and uhd, osmo stack.
3) Run copy-osmo-built.sh -- This will extract /backup/gsmstack/osmo_built.tar.xz to /usr/local.
4) Change the filesystem back to readonly
   mount -o remount, ro / mount -o remount ro /backup
5) Reboot the system

# Building and Installing Tiva Firmware
## Hardware Setup
1. Connect the debug card to the GBC
2. Connect a micro-USB cable to the Tiva debug port (between the to USB-A ports)
        [[images/manual/FL_HW.jpg]]

## Flashing Tiva using CCS
Note: Use [LM Flash Programmer](#flashing-tiva-using-lm-flash-programmer) if using a pre-built binary.

### Installation of Code Composer Studio and RTOS
  
1. Download the CCS executable from the link: http://software-dl.ti.com/dsps/forms/self_cert_export.html?prod_no=CCS6.1.1.00022_win32.zip&ref_url=http://software-dl.ti.com/ccs/esd/CCSv6/CCS_6_1_1/  
2. Alternatively get the latest version from http://processors.wiki.ti.com/index.php/Download_CCS
3. Unzip the downloaded CCS6.1.1.00022 zip file  
4. Double click on the ccs_setup_6.1.1.00022 file  
	[[images/manual/CCS_01.png]]  
5. Click on the I accept of the terms of the license agreement and click next  
	[[images/manual/CCS_02.png]]  
6. In Browse, select the location in the PC where you want to install CCS6.1.1.00022 and click next  
	[[images/manual/CCS_03.png]] 
7. Select 32-bit ARM MCUs and select Tiva C Series Support, TI ARM Complier, and GCC ARM Compiler (CCSv6) or TM4C12x ARM Cortex-M4F core-based MCUs (CCSv8) and click next  
	[[images/manual/CCS_04.png]]  
8. Click Finish  
	[[images/manual/CCS_05.png]]  
9. Click Finish  
	[[images/manual/CCS_06.png]]    
10. Download the TI RTOS code from the link http://software-dl.ti.com/dsps/dsps_public_sw/sdo_sb/targetcontent/tirtos/2_16_00_08/exports/tirtos_tivac_setupwin32_2_16_00_08.exe.
Alternatively get the latest version from http://software-dl.ti.com/dsps/dsps_public_sw/sdo_sb/targetcontent/tirtos/2_16_01_14/exports/tirtos_tivac_setupwin32_2_16_01_14.exe
11. Unzip the downloaded TI RTOS zip file  
12. Double click on the tirtos_tivac_setupwin32_2_16_00_08 file  
	[[images/manual/RTOS_01.png]]  
13. Click Next in setup window  
	[[images/manual/RTOS_02.png]]  
14. Click I accept the agreement and click next  
	[[images/manual/RTOS_03.png]]  
15. Select the CCS installation directory and click next   
	[[images/manual/RTOS_04.png]] 
16. Click Next  
	[[images/manual/RTOS_05.png]]  
17. Click Finish  
	[[images/manual/RTOS_06.png]]

### Building & Installing with CCS

1. Double click on the CCS icon on the Desktop  
2. Create a workspace where you want to save the CCS projects  
	[[images/manual/FL_CCS_01.png]]  
3. Click Finish after New Products Discovered window pops up  
	[[images/manual/FL_CCS_02.png]] 
4. Restart the CCS  
	[[images/manual/FL_CCS_03.png]]  
5. Download the OpenCellular code from the github link and Unzip it. RTOS code can be found at OpenCellular-master/OCWare/firmware  
6. In CCS, in Projects tab, select Import CCS Projects...  
	[[images/manual/FL_CCS_04.png]]  
7. Select the downloaded OpenCellular code and click Finish
(Note: Using the .zip as shown in the picture below has been reported to have missing file errors.  Alternatively, try pointing to the unzipped folder in Select search-directory)  
	[[images/manual/FL_CCS_05.png]]  
8. In Project Explorer tab, Right click on the OpenCellular project and click Clean Project in the drop down box  
	[[images/manual/FL_CCS_06.png]]  
9. Right Click on the OpenCellular. Select Build Configurations->Set Active-> Release  
(Note: Release has reported issues of failing to produce a binary, but Debug produces a binary)
10. Right click on the OpenCellular project and click Build Projects  
	[[images/manual/FL_CCS_07.png]]  
11. Connect the OC-SDR BTS to the Machine/Laptop where CCS is installed with a USB cable and switch ON the OC-SDR BTS  
12. Click the Bug icon in the CCS  
	[[images/manual/FL_CCS_08.png]]  
13. TIVA flashing is completed with CCS  

## Flashing Tiva using LM Flash Programmer
Flashing Tiva should be done from a Machine/Laptop where LM Flash Programmer is installed. Please install the LM Flash Programmer if not installed.  
  
1. Connect the OC-SDR BTS to the local PC using USB cable. 
2. Open LM Flash Programmer   
3. In Configuration tab, Select the Quick Set as TM4C1294XL Launch Pad as mentioned below  
	[[images/manual/FL_LM_01.png]]  
4. In Program tab, Open the OpenCellular.bin file from the OpenCellular code downloaded from GitHub.   
	[[images/manual/FL_LM_02.png]]  
5. Click Program as shown in the bottom of the screenshot below  
	[[images/manual/FL_LM_03.png]]  
6. Update the MAC address in Other Utilities tab and click Program MAC Address after entering valid MAC Address  
	[[images/manual/FL_LM_04.png]]  
	
