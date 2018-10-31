# TE Common Config Info

## System IP Addresses

|Name (Windows name)             |Windows           |Linux            |DNS |
|--------------------------------|------------------|-----------------|----|
|eth2 (VirtualBox Host-Only #3)  |192.168.134.100   |192.168.134.101  |    |
|eth1 (Ethernet 2)               |192.168.1.18      |192.168.1.19     |    |
|eth0 (Ethernet)                 |172.31.50.116*    |172.31.50.117*   |8.8.8.8*|

* - Site Assigned

## Other IP Addresses
|Name                               |Addr              |
|-----------------------------------|------------------|
|UUT                                |192.168.1.36      |
|UUT                                |192.168.1.136     |
|UUT                                |192.168.1.236     |
|Synaccess                          |192.168.1.100     |
|Netgear 4 Port Switch              |192.168.1.35      |

## System Assets
|Name (aka)                         |Windows           |Linux            |
|-----------------------------------|------------------|-----------------|
|Power supply 1 (PS1)               |COMX              |/dev/dc_ps_1     |
|Power supply 2 (PS2)               |COMY              |/dev/dc_ps_2     |
|Power supply 3 (PS3, ac port 3)    |192.168.1.100*    |192.168.1.100*   |
|Power supply 4 (PS4, ac port 4)    |192.168.1.100*    |192.168.1.100*   |
|USB Fans (ac port 5)               |192.168.1.100*    |192.168.1.100*   |

* - Use telnet(1) and the Synaccess commands or on Linux: p3[on|off|stat] or p4[on|off|stat]

## Accounts
|Login Info                   |Windows       |Linux         |
|-----------------------------|--------------|--------------|
|Account                      |rdlab         |rdlab*        |
|Password                     |Development1  |Development1* |

* - Credentials typically not needed since Ubuntu is set for automatic login at startup.