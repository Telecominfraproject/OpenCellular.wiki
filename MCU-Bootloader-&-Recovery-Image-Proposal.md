# Overview

The goal of the bootloader is to support OTA FW updates to units in the field

# Bootloader features

Note: not all these features are necessarily required by all users. For security, we will provide a mechanism to allow the feature set to be selected to suit needs of user

* Upgrade bootloader (self-upgrade)
 * Bootloader will run from SRAM
* Upgrade recovery image
* Upgrade firmware
* Flexible recovery & firmware locations in flash
 * Bootloader will store start location & size of each app, so that it can be adjusted as part of the upgrade procedure
* Code signing
 * Store trusted public key from publisher & require signature with each update
* Detect upgrade/runtime failures and recover as best as possible
 * Tiva provides reset cause register to help determine if reset was a SW reset (fault) or power failure

# Bootloader responsibility (re: update procedure)

1. **Bootloader in charge of entire update procedure**
    1. Tiva performs safe shutdown & resets into bootloader
    2. Bootloader writes new FW directly into internal flash as it’s downloaded, overwriting each block of existing FW as it is received
    3. If download fails (or any other error that causes incorrect checksum), bootloader switches to recovery image, as regular FW is now invalid
2. **Bootloader only in charge of copying already downloaded image**
    1. Main FW downloads update to external flash (or reserved internal flash location, if room) in the background
    2. When ready, reboot & have bootloader copy in new FW
    3. Requires update download handler to be included in regular FW

We are proposing using option 2 for the bootloader as it should result in a more stable unit – we don’t blow away the existing firmware before we’ve successfully received & validated the upgrade.

# Code Signing (Security)

We’ll enable the use of standard code signing procedures to ensure code integrity – SHA256 hash encrypted with RSA-3072 (up for discussion, could probably get away with 2048 or 4096 as well, mostly space tradeoff). Once the bootloader has installed and verified the firmware, it will store the unencrypted hash in EEPROM. This saves space and startup time (since the trusted public key must be stored in EEPROM anyway, there is no point in storing the encrypted hash).

The Tiva provides SHA acceleration hardware. We can combine this with [LibTomCrypt](https://github.com/libtom/libtomcrypt) to provide fast and robust code signing.

# Allocation Proposals
[[MCU-Bootloader-Flash-Partitioning]]

[[MCU-Bootloader-EEPROM-Allocation]]
