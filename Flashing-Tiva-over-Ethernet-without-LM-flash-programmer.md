Tiva chips come pre-programmed with a ROM bootloader that runs if the internal flash is blank (i.e. on a new board). It has the ability to be programmed over USB, UART, SSI, i2c, CAN, and Ethernet. Below outlines an experiment I did to learn how to flash these chips without the use of TI's proprietary LM flash programmer util. The Ethernet update utility uses the BOOTP and TFTP protocols to request the firmware.

Note: if the User registers are not programmed (as on a brand new chip), the system uses the default MAC address 00-1a-b6-00-64-00.

# Instructions
1. Assign static IP to your host computer (eg. 192.168.1.100)

2. Install [tftpd32](http://www.jounin.net/tftpd32_download.html) & run
- Settings
  - Global
    - Select only TFTP server
  - TFTP
    - Security: None
    - Bind to address of NIC with static IP
    - Select Allow '\' as virtual root
    - Select base directory (location of fw. bin)
   
3. Install [OpenDHCPServer](http://dhcpserver.sourceforge.net/) <br/>
**Note: You don't need to run InstallService.exe - it can run as a standalone service. If you do decide to install it as a startup service, you must uninstall it if you wish to run LM flash to program Tiva over ethernet - this service stays in the background and will prevent LM Flash from starting its BOOTP server**

4. Edit OpenDHCPServer.ini
    - Add static configuration for Tiva's MAC:
      - IP to be assigned to Tiva
      - firmware file name
      - TFTP server address (static IP of host computer in this case)
      ```	
      [00:1a:b6:00:64:00]
      IP=192.168.1.102
      BootFileName=blinky.bin
      NextServer=192.168.1.100
      ```
5. Run OpenDHCPServer (RunStandAlone.bat)

6. Power on board, Tiva should request firmware within a few seconds
