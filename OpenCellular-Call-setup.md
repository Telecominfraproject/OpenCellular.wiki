# Objective

This document describes about the details of the setup required to send and receive SMS messages, make voice calls, and use basic data connectivity using 2G implementation on OC_SDR platform.

In order to connect base station with remote host, need to configure ssh server, static or dynamic ip allocation. 

There are eight basic things which need to be programmed in OC_SDR.

1. [Firmware setup](#firmware-setup)
2. [Base station connectivity](#base-station-connectivity)
3. [Host setup](#host-setup)
4. [Checking the Base Station status](#checking-the-base-station-status)
5. [Front End Attenuation Control](#front-end-attenuation-control)
6. [Power Amplifier setting](#power-amplifier-setting)
7. [Osmo Stack](#osmo-stack)
7. [Call Setup](#call-setup)
 

# Firmware setup
Initially Tiva comes with some code flashed in it but if we want to flash latest /modified code then below procedures need to follow.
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
	
# Base station connectivity
## Prerequisite
    1. Ethernet should be configured on base station.
    2. SSH server should be running on base station.

## IP allocation using DHCP server

DHCP server is used to assign IP address to base station. Basically we need Ipaddress, Subnet mask, Gateway and DNS for network settings . We need to define these values in the DHCP server, so that the base station connected to that network gets values automatically from DHCP server.

Setup DHCP server on ubuntu 14.04

Issue the below command to update repository.

    $ sudo apt-get update

Now install isc-dhcp-server package and dependencies.

     $ sudo apt-get install isc-dhcp-server -y

After installing, open /etc/default/isc-dhcp-server file and assign interface.

     $ sudo nano /etc/default/isc-dhcp-server

     INTERFACES="eth0"

We need to define below values in dhcpd.conf file located in /etc/dhcp/ directory.


Example scenario:

Network : 192.168.100.0/24

Range : 192.168.100.20 ( Starting IP ) – 192.168.100.100 ( Ending IP )

Gateway : 192.168.100.1

Primary DNS : 192.168.100.5

Sec DNS : 8.8.8.8


    $ sudo nano /etc/dhcp/dhcpd.conf

Open file and add the below code after making changes as per your network values.

    # option definitions common to all supported networks...
    default-lease-time 600;
    max-lease-time 7200;
    # If this DHCP server is the official DHCP server for the local
    # network, the authoritative directive should be uncommented.
    authoritative;
    # Use this to send dhcp log messages to a different log file (you also
    # have to hack syslog.conf to complete the redirection).
    log-facility local7;
 
    subnet 192.168.100.0 netmask 255.255.255.0 {  #network
    range 192.168.100.20 192.168.100.100; # Range
    option domain-name-servers 192.168.100.5, 8.8.8.8; #Pri DNS , Sec DNS
    option domain-name "opencellular.com"; #Domain name 
    option routers 192.168.100.1; #Gateway
    option broadcast-address 192.168.100.255; #Broadcast
    default-lease-time 600;
    max-lease-time 7200;
    }

Now start/restart dhcp service using the below command.

    $ sudo service isc-dhcp-server restart

IP address will be assigned sequentially in order to connect with base station. 
Now ping the base station from any Linux machine with device IP like

    $ ping 192.168.100.21

Once ping will successfully connect with base station over ssh using assigned IP address.

# Host setup
Initially host code comes on Intel Baytrail processor but if we want to work on latest/modified code below procedures need to follow.

*occli* is an interactive command line utility and part of Opencellular OC-SDR platform host software running on AP(Intel Baytrail for OC-SDR).
Procedure to build this software can be referred from section "Building OC Host Software" from Opencellular setup guide wiki page.

*occli* is used to communicate from host application processor (AP) to Embedded controller (EC-TIVA). It is developed to provide user the capability to set the configuration parameters, get the various status parameters, checking alert notifications and also sending commands to control various devices on the boards across different subsystems.   

**Pre-requisite:** Latest version of OpenCellular host sw is installed on the OC-SDR.  Currently this has been tested with Ubuntu 14.04.5 64-bit LTS. 

**Installation of Host SW Application**  

OpenCellullar host application runs on AP Intel Baytrail processor. It consists of 2 executables, i) middleWare (ocmw) and command line application(occli). 
Host application code can be downloaded from the github **https://github.com/markhor/OpenCellular.git**
	
1.  Copy host to OC-SDR GBC AP host Processor into /home/oc/host/backup diectory.
2.  Copy host code from backup directory to /home/oc/host/OCWARE/ocmw .
3.  Install the editline library by running the command sudo apt-get install libedit-dev.   
4.  Run the command, sudo make clean;make  
5.  Navigate to the bin directory, cd host/OCWARE/ocmw/bin  
6.  Below 5 executables will be available in bin directory:  

		1. ocmw_eth - This is ocmw application to communicate to EC through Ethernet interface 

		2. ocmw_uart - This is ocmw application to communicate to EC through UART interface  

		3. ocmw_usb - This is ocmw application to communicate to EC through USB interface  

		4. occli - This is cli application to run the commands in interactive shell mode  

		5. occmd - This is cli application to run the commands in direct commandline mode  

**Execution of Host SW Application**  

1. To start host sw, user needs to start *ocmw* first. Based on the interface to be used as uart/usb/ethernet, relevant application *ocmw_usb/ ocmw_uart/ocmw_eth* needs to be started in one command window.

Please check below image as example of ocmw start and waiting for the messages from occli.

[[images/occli_ocmw_01.PNG]]   


2. *occli* can be invoked by running *./occli* from the /home/oc/host/ocmw folder in msata. 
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

# Checking the base station status

For checking Base station status run below post command.

    $ system.comp_all.post.enable.set
    $ system.comp_all.post.results.get

Output of the post will be like:

[[images/occli_post_01.png]] 

[[images/occli_post_02.png]] 

Output of the post result contains three fields: Subsystem, Device Name and POST status.

Example: Post status for power subsystem PD device is device found and configuration done.

Below are the post status description:

    POST_DEV_NOSTATUS stands as No status available for this device

    POST_DEV_MISSING stands as this device is missing

    POST_DEV_ID_MISMATCH stands as Device id mismatch

    POST_DEV_FOUND stands as Device found but configuration not done

    POST_DEV_CFG_DONE stands as Device found and configuration is done

    POST_DEV_NO_CFG_REQ stands as Device found but no configuration is required

    POST_DEV_CFG_FAIL stands as Device found but configuration is failed

    POST_DEV_FAULTY stands as faulty device

    POST_DEV_CRITICAL_FAULT stands as critical faulty device

    POST_DEV_NO_DRIVER_EXIST stands as no driver exists for this device

# Front End Attenuation Control

To control attenuation run below command on occli

Now Change attenuation to 40.

    opencellular# rffe.ch1_fe.config.tx.atten.set 40

    opencellular# rffe.ch2_fe.config.tx.atten.set 40

Run below commands before and after set the attenuation to confirm its value.

    opencellular# rffe.ch1_fe.config.tx.atten.get

    opencellular# rffe.ch2_fe.config.tx.atten.get

TX attenuation range is 0-31.5 but because of float issue value need to set double of the value actually need to set for attenuation. For example if value need for tx attenuation is 20 then need to set its value as 40.

Similarly RX attenuation range is 0-15.5 and value can be set is between 0-31.

# Power Amplifier setting

To Switching on/off of the power amplifier run below commands on occli

## For switching on the power amplifier.

For enable both FE using below command.

    opencellular# rffe.ch1_fe.enable

    opencellular# rffe.ch2_fe.enable

## For switching off the power amplifier.

For disable both FE using below command. 

    opencellular# rffe.ch1_fe.disable

    opencellular# rffe.ch2_fe.disable

Run below commands before and after enable/disable power amplifier to check status of power and current are changed for both FE.

    opencellular# rffe.ch1_fe.status.power.forward.get

    opencellular# rffe.ch2_fe.status.power.forward.get

    opencellular# rffe.ch1_sensor.status.current_sensor1.current.get

    opencellular# rffe.ch2_sensor.status.current_sensor1.current.get

power become zero while power amplifier is disabled for FE.

# Osmo Stack

Below procedures need to be followed when user login for the first time in either Normal or Recovery partition to copy the required installations.

1. Please copy osmo_built.tar.xz, install_dependency.sh.

   Copy osmo-built files to OpenCellular hardware under directory in backup drive /home/oc/host/backup/gsmstack.

    https://github.com/markhor/OpenCellular/software/Osmo_API

2. Copy /home/oc/host/backup/gsmstack into /home/oc/

As these partitions are created read-only, we need to change this to read-write only when required to copy this.

3. sudo -i and enter into root mode
4. Change the filesystem from readonly to read write 
   mount -o remount, rw / mount -o remount, rw /backup
5. Copy osmo_built.tar.xz, install_dependency.sh and copy-osmo-built to /home/oc/gsmstack.

## For installing and configuring osmo-stack, 

1. sudo -i and enter into root mode

2. Run install_dependency.sh -------This will install all the dependencies for ocmw and uhd, osmo stack.

3. Run copy-osmo-built.sh -- This will extract /home/oc/gsmstack/osmo_built.tar.xz to /usr/local.

4. Change the filesystem back to readonly

   mount -o remount, ro / mount -o remount ro /backup

5. Reboot the system

## Copy OSMO-STACK Software configuration.

Copy osmo_cfg and osmo-run-script directory from the below location into /home/oc/gsmstack.

[[images/osmo_script.png]] 

## Modify configuration using telnet

Configuration can be modified using telnet with port 4242 for BSC and 4241 for BTS.

For BSC configuration commands please refer below document.

    https://ftp.osmocom.org/docs/latest/osmonitb-vty-reference.pdf

For BTS configuration commands please refer below document.

    https://ftp.osmocom.org/docs/latest/osmobts-vty-reference.pdf

We can change the frequency by changing parameter value into out /home/oc/gsmstack/osmo_cfg bsc/bts configuration files.

## Modify configuration using gedit

osmo_cfg configuration also can be modify using gedit.

### For changing the transmit band.

change the band parameter in <osmo-nitb-cfg>.

Open new terminal and run below commands.

    $ cd /home/oc/gsmstack/osmo_cfg

    $ gedit <osmo-nitb-cfg>

    $ Modified band with GSM900

    Example : band GSM900  

    Save and close the file.

   Receive band can be changed in the <osmobts_config_file> by changing the band parameter

    $ gedit <osmobts_config_file>

    $ Modified band with 900

    Example : band 900  

    Save the config files and repeat the software configuration steps 1, 2 and 3 in the same order.

### For changing the osmo transmit attenuation.

    $ gedit <osmobts_config_file>

    $ Modified osmotrx tx-attenuation with 9

    Example : osmotrx tx-attenuation 9

    Save the config files and repeat the software configuration steps 1, 2 and 3 in the same order.
 
### For changing the transmit arfcn

Change the arfcn parameter in <osmo-nitb-cfg>

    $ gedit <osmobsc_config_file>

    $ Modify arfcn as 63

    Example arfcn 63

    Save the config file and repeat software configuration steps 1, 2 and 3 in the same order.

# Call Setup

## Configuration for single/two chain BSC/BTS/TRX

Network can be make using single or two chain.

### Openbsc

For single chain BSC osmo-nitb.cfg file is used as openbsc_config_file.

To run single chain BSC modify /home/oc/gsmstack/osmo-run-script/startosmobsc.sh as below.

    osmo-nitb -c ./../osmo_cfg/osmo-nitb.cfg -l ./../osmo_cfg/hlr.sqlite3 -P -C --debug=DRLL:DCC:DMM:DRR:DRSL:DNM

For two chain BSC osmo-nitb_2trx.cfg file is used as openbsc_config_file.

To run two chain BSC modify /home/oc/gsmstack/osmo-run-script/startosmobsc.sh as below.

    osmo-nitb -c ./../osmo_cfg/osmo-nitb_2trx.cfg -l ./../osmo_cfg/hlr.sqlite3 -P -C --debug=DRLL:DCC:DMM:DRR:DRSL:DNM

### Osmo-bts

For single chain BTS osmo-bts.cfg file is used as openbts_config_file.

To run single chain BTS modify /home/oc/gsmstack/osmo-run-script/startosmobts.sh as below.

    osmo-bts-trx -c ./../osmo_cfg/osmo-bts.cfg -t 1

For two chain BTS osmo-bts_2trx.cfg file is used as openbts_config_file.

To run two chain BTS modify /home/oc/gsmstack/osmo-run-script/startosmobts.sh as below.

    osmo-bts-trx -c ./../osmo_cfg/osmo-bts_2trx.cfg -t 2 

### Osmo-trx

To run single chain TRX modify /home/oc/gsmstack/osmo-run-script/startosmoTRX.sh as below.

    osmo-trx -c 1

To run two chain TRX modify /home/oc/gsmstack/osmo-run-script/startosmoTRX.sh as below.

    osmo-trx -c 2 

## Start BSC  BTS and TRX

Open three terminal with root user and go to /home/oc/gsmstack/osmo-run-script.

Now run openbsc into new terminal by giving below command

    $ ./startosmobsc.sh

Now run osmo-bts into new terminal by giving below command 

    $ ./startosmobts.sh

Also run osmo-trx into new terminal by giving below command

    $ ./startosmoTRX.sh

## Run Call

After running bsc, bts and TRX connect mobile with openBSC network and authorize subscriber.

To perform subscriber releated operation refer below document:

    https://ftp.osmocom.org/docs/latest/osmonitb-vty-reference.pdf

After authorization call/SMS can be done between Mobiles using OpenBsc network.