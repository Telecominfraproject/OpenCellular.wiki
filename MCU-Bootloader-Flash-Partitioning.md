# Overview

In order to support OTA FW updates while avoiding bricking the unit, it is proposed that the MCU has three distinct modes: boot, recovery FW, regular FW.

* **Boot**
    * MCU entry location
    * Validates regular firmware and decides whether to boot into regular firmware or recovery
* **Recovery FW**
    * Stable FW build from factory (same idea as “golden image” on Intel)
    * Restores functionality in the event of corruption or a bad build being loaded onto unit to avoid bricking
* **Regular FW**
    * Under normal operation, the system will boot into this image
    * Can be upgraded over the air

# MCU Flash Partitioning

It’s looking like the firmware with its current planned functionality will be less than 256KB, so we have lots of room to play with on the 1MB internal flash. Three layouts & configurations for these modes of operation are proposed:

1. **3 Separate builds: bootloader, recovery, regular FW**
    * [[images/Bootloader-Layout1.PNG]]
    * Basic and intuitive layout
    * More to maintain – boot’s source will be completely separate from the other 2 builds
    * Boot & recovery could be bundled into single binary for MFG with post-build step
        
2. **2 Builds: Recovery, regular FW**
    * [[images/Bootloader-Layout2.PNG]]
    * Recovery image consists of RTOS with extra startup code (conditionally compiled) to validate regular image and boot to it
    * Potentially easier to maintain – boot code would be rolled in with the FW and conditionally compiled, generating a single build

3. **2 Builds: Boot, regular FW - Make use of mirror mode to allow in-place FW updates**
    * [[images/Bootloader-Layout3.PNG]]
    * Tiva’s mirror mode allows the upper and lower regions of flash to be swapped at runtime, allowing in-place updating while running
    * Down-time of base station minimized – simply reboot into new FW once downloaded
    * Drops usable flash size to 512KB
    * Might be a bit tight to have recovery FW on internal flash (depends how much breathing room we want for regular FW), but we can still revert to the previous FW if something goes wrong
    * Recovery FW could be stored on external flash and restored by bootloader if desired

We are proposing partitioning scheme 1 since it allows for maximum flexibility. Additionally, by decoupling the bootloader from recovery, we minimize risk of corruption during recovery/bootloader upgrades. If a single image is desired for MFG, the recovery & boot binaries can be easily stitched together into a single file.

# Open Questions

1. Should the bootloader/recovery sections be permanently locked, or should there be room to upgrade them in field if necessary?
    * Tiva allows each 16K block of flash to be read/write protected
    * This protection can be committed “permanently”, otherwise the protection bits are reset after each boot
    * By having the bootloader lock the flash regions at boot (based on EEPROM setting perhaps?) instead of permanently locking flash, we avoid accidentally overwriting flash but maintain the flexibility to modify the boot/recovery regions if necessary
