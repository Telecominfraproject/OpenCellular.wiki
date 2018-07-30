# Overview

Open Cellular platforms use coreboot to initialize hardware and LinuxBoot to boot the target OS.

coreboot (https://www.coreboot.org (http://coreboot.org/)) is a small firmware core that is used to initialize critical hardware components, such as processor and DRAM. After hardware is sufficiently initialized, coreboot will load an embedded “payload” into memory and execute it. The payload used in Open Cellular is LinuxBoot (https://www.linuxboot.org (https://www.linuxboot.org/)) which consists of a Linux kernel and an initramfs (an embedded environment) that serves to load the final OS target from either local storage or via network.

Coreboot is duplicated in the Open Cellular github repository under firmware/coreboot: https://github.com/Telecominfraproject/OpenCellular/tree/master/firmware/coreboot


## How To's
- [How to coreboot?](https://github.com/Telecominfraproject/OpenCellular/wiki/How-to-coreboot%3F)
- [How to LinuxBoot?](https://github.com/Telecominfraproject/OpenCellular/wiki/How-to-LinuxBoot%3F)
- [How to systemboot?](https://github.com/Telecominfraproject/OpenCellular/wiki/How-to-systemboot-(verifiedboot)%3F)

## Build a Rotundu image

## Build a Elgon image

## SeaBIOS payload

## LinuxBoot payload

## Systemboots VerifiedBoot payload

### Go Initramnfs

In order to setup systemboot properly it needs to be bundled into u-root.

##### 6) Generate initramfs

Select the right architecture via GOARCH environment variable.
Keep in mind to select the right kexec binary.

```bash
GOARCH=arm64 ./u-root -build bb -files "kexec-arm64:sbin/kexec-arm64" -files "public_key.pem:etc/security/key.pem" -format cpio -o initramfs.cpio cmds/init path/to/systemboot/verifiedboot/dir path/to/systemboot/uinit/dir
```

##### 7) Compress initramfs

In order to reduce the size we compress it with XZ.

```bash
xz -9 --check=crc32 --lzma2=dict=1MiB initramfs.cpio
```

#### Glue it together

Now we are throwing everything together into our coreboot image.

##### 8) Configure coreboot for LinuxBoot support

```bash
make menuconfig
```

##### 9) Overwrite the coreboot config var

```bash
echo 'CONFIG_PAYLOAD_USERSPACE="path/to/initramfs.cpio.xz"' > .config
```

##### 10) Build coreboot

```bash
make
```

##### 11) Add RO_VPD region to coreboot

```bash
./vpd -f build/coreboot.rom -O -i RO_VPD -s "Boot0000"='{"device_path": "/dev/sda1", "bc_file": "/boot/bc.img", "bc_name": "test"}'
```