# Introduction
Opencellular OC-SDR GBC board has Intel Baytrail processor and TIVA microcontroller connected over UART/ USB/ Ethernet. As TIVA is the housekeeping processor for this system, its very important for TIVA to monitor the status of each of the devices connected to it and take certain actions in case of any abnormal operation.

Intel being the most important device connected, HW has provided GPIO pins between Intel and TIVA to be used for status monitoring. Intel is using open source coreboot as a boot loader and then it boots to Linux using Sea-Bios payload. This entire boot sequence is defined in 8 stages (T0 to T7) and each stages are monitored by the TIVA controller and GPIO pin configurations are changed in all stages to notify the stage change to the TIVA controller.  TIVA will be keeping the progress log of this process and take certain actions during the abnormal boot operation to avoid system failures. This protocol is named as Embedded Boot Monitoring Protocol, abbreviated as EBMP.

# Details
**HW GPIO Controls between Intel and TIVA**

Below GPIO pins are used to control and monitor the Boot progress of the Intel Soc. 

 1. GPIO_S5[10] - configured as Input enable Mode – This will be TIVA controlled to notify Intel as Normal boot if equal to 1, else Recovery boot
 2. GPIO_S0_SC[59]  - configured as output enable Mode – This will be Intel controlled
 3. GPIO_S5[09]  - configured as output enable Mode- This will be Intel controlled

**Boot Stages and GPIO Pin Configurations**

Below are the 8 stages to define boot progress for Intel Soc from coreboot up to Linux OS up.  For each stage, GPIO Pin values are provided. These will be controlled and monitored through various SW components.

<table class="tg">
  <tr>
    <th class="tg-yw4l"><b>Stages</b></th>
    <th class="tg-yw4l"><b>GPIO_S0_SC[59]</b></th>
    <th class="tg-yw4l"><b>GPIO_S5[09]</b></th>
    <th class="tg-yw4l"><b>Description</b></th>
  </tr>
  <tr>
    <td class="tg-yw4l">T0</td>
    <td class="tg-yw4l">0</td>
    <td class="tg-yw4l">0</td>
    <td align="left">Intel SoC under reset<br>1. PMIC drives PMC_PWRBTN#=1 during system power-on<br>2. TIVA does NOT assert PMC_PWRBTN#=0 to stop Intel SoC boot</td>	
  </tr>
  <tr>
    <td class="tg-yw4l">T1</td>
    <td class="tg-yw4l">0</td>
    <td class="tg-yw4l">0</td>
    <td align="left">Intel SoC is out-of-reset and boots.<br>1. PCU_SPI controller and PCU_UART debug serial console are initialized<br>2. Coreboot boots from SPI NOR flash Memory</td>
  </tr>

  <tr>
    <td class="tg-yw4l">T2</td>
    <td class="tg-yw4l">0</td>
    <td class="tg-yw4l">1</td>
    <td align="left">Coreboot ROMSTAGE<br>1. FSP Initialization<br>2. DDR3 Initialization</td>
  </tr>

  <tr>
    <td class="tg-yw4l">T3</td>
    <td class="tg-yw4l">1</td>
    <td class="tg-yw4l">1</td>
    <td align="left">Coreboot RAMSTAGE<br>PCIe and SoC peripheral controller’s initialization</td>	
  </tr>

  <tr>
    <td class="tg-yw4l">T4</td>
    <td class="tg-yw4l">1</td>
    <td class="tg-yw4l">0</td>
    <td align="left">If GPIO_S0_SC[055]=1 for NORMAL BOOT and Coreboot configures SeaBIOS to load Ubuntu OS from Primary Partition<br>If GPIO_S0_SC[055]=0 for RECOVERY BOOT and Coreboot configures SeaBIOS to load Ubuntu OS from Recovery Partition</td>	
  </tr>

  <tr>
    <td class="tg-yw4l">T5</td>
    <td class="tg-yw4l">0</td>
    <td class="tg-yw4l">0</td>
    <td align="left">mSATA boot<br>PRIMARY PARTITION BOOT:<br>1. SeaBIOS loads Ubuntu OS<br>2. Ubuntu OS boots successfully.<br>RECOVERY PARTITION BOOT:<br>1. SeaBIOS loads alternative Ubuntu OS from Recovery partition<br>2. Ubuntu OS boots successfully<br>3. Modify the GRUB to boot from this partition on subsequent reboots </td>	
  </tr>

  <tr>
    <td class="tg-yw4l">T6</td>
    <td class="tg-yw4l">0</td>
    <td class="tg-yw4l">1</td>
    <td align="left">OC-WATCHDOG daemon process started successfully</td>	
  </tr>

  <tr>
    <td class="tg-yw4l">T7</td>
    <td class="tg-yw4l">1</td>
    <td class="tg-yw4l">1</td>
    <td align="left">OC-WATCHDOG daemon process responds to TIVA via OC-MIDDLEWARE</td>	
  </tr>

</table>


The TIVA shall consider the Intel SoC boot is HUNG when T7 activity did not happen within 'S' seconds (to be defined based on successful boot time).

Below figure shows various pin states across these boot stages.

[[images/EBMP.png]]


# SW Implementation for EBMP
### Stage T0
At this stage Intel Soc is in reset state.

### Stage T1
At this stage, Intel Soc is out-of-reset and it will boot. Its starts with PCU_SPI controller and PCU_UART debug serial console initialization. Then the coreboot boots from the SPI NOR Flash memory.

### Stage T2 
During this stage (coreboot romstage), coreboot configures the FSP and DDR devices for the OC-SDR platform. Once the system is reached this stage, the Intel Soc will try to configure the below GPIO pins with values as,

		GPIO_S0_SC[059] = 0	
		GPIO_S5[09] = 1

The stage is defined in the file **romstage.c** of the opencellular OC-SDR project. This **romstage.c** file will be available in the below path of Opencellular OC-SDR device coreboot source code.

 **<coreboot_base_directory>/src/mainboard/opencellular/connect1**


```C
void early_mainboard_romstage_entry()
{
	configure_score_gpio(SCORE_GPIO_59, PAD_FUNC0 | PAD_PULL_DISABLE | PAD_PU_2K, PAD_VAL_OUTPUT_ENABLE | PAD_VALUE_LOW);
	configure_ssus_gpio(SSUS_GPIO_09, PAD_FUNC0 | PAD_PULL_DISABLE | PAD_PU_2K, PAD_VAL_OUTPUT_ENABLE | PAD_VALUE_LOW);
	write_score_gpio(SCORE_GPIO_59, PAD_VALUE_LOW);
	write_ssus_gpio(SSUS_GPIO_09, PAD_VALUE_HIGH);
}
```

### Stage T3
During this stage (coreboot ramstage), coreboot configures the PCIe and peripheral initialization for the OC-SDR platform. In this stage the Intel Soc will try to change the GPIO's values as below,

		GPIO_S0_SC[059] = 1
		GPIO_S5[09] = 1

The stage is defined in the file **romstage.c** of the open cellular OC-SDR project.
```C
void late_mainboard_romstage_entry()
{
	write_score_gpio(SCORE_GPIO_59, PAD_VALUE_HIGH);
	write_ssus_gpio(SSUS_GPIO_09, PAD_VALUE_HIGH);
}
```

### Stage T4
This stage is used to notify that the Intel Soc is reached ramstage to TIVA.

		GPIO_S0_SC[059] = 1
		GPIO_S5[09] = 0

The stage is defined in the file **mainboard.c** of the open cellular OC-SDR project. This **mainboard.c** file will be available in the below path of Opencellular OC-SDR device coreboot source code.

 **<coreboot_base_directory>/src/mainboard/opencellular/connect1**

```C
static void mainboard_enable(device_t dev)
{
	configure_ssus_gpio(SSUS_GPIO_10, PAD_FUNC0 | PAD_PULL_DISABLE | PAD_PU_2K, PAD_VAL_INPUT_ENABLE);
	configure_ssus_gpio(SSUS_GPIO_09, PAD_FUNC0 | PAD_PULL_DISABLE | PAD_PU_2K, PAD_VAL_OUTPUT_ENABLE | PAD_VALUE_LOW);
	configure_score_gpio(GPIO_NUM_59, PAD_FUNC0 | PAD_PULL_DISABLE | PAD_PU_2K, PAD_VAL_OUTPUT_ENABLE | PAD_VALUE_LOW);
    write_score_gpio(SCORE_GPIO_59, PAD_VALUE_HIGH);
	write_ssus_gpio(SSUS_GPIO_09, PAD_VALUE_LOW);
}
```
### Stage T5
During this stage, coreboot will read the boot selection gpio (GPIO_S5[10]) status and it updates the boot_partition flag in the cmos.layout table. 
Initially TIVA maintains **GPIO_S5[10]** value as **0**. This status will be read into **cmos.layout** table. Based on the status value, the GRUB file configuration will chose the required partition to boot the operating system. 
If the status value is **0**, then the Intel Soc will try to boot from Primary Partition of the mSATA device. If the system booted successfully then the system will go the next **stage(T6)**.

If Intel SoC is not booted with the Primary OS partition within the time period (defined boot time), then the TIVA controller will set **GPIO_S5[10] = 1** and reset the intel Soc to boot from Recovery Partition of the mSATA device. Then, coreboot will update the cmos.layout table to boot the system with Recovery partition.

		GPIO_S0_SC[059] = 0
		GPIO_S5[09] = 0
	
The stage is defined in the file **mainboard.c** of the opencellular OC-SDR project.

```C
static void mainboard_final(void *chip_info)
{
	unsigned char gpio_boot_sel = read_ssus_gpio(SSUS_GPIO_10);
    write_score_gpio(SCORE_GPIO_59, PAD_VALUE_LOW);
	write_ssus_gpio(SSUS_GPIO_09, PAD_VALUE_LOW);

	if(gpio_boot_sel)
		boot_os_from(BOOT_RECOVERY_PART);
	else
		boot_os_from(BOOT_PRIMARY_PART);
}

void boot_os_from(boot_os_part boot_part)
{
	unsigned char boot_partition = 0;
	if(boot_part == BOOT_PRIMARY_PART)
	{
		boot_partition = cmos_read(0x80);
		boot_partition &= ~0x1;
		cmos_write(boot_partition, 0x80);
	} else {
		boot_partition = cmos_read(0x80);
		boot_partition |= 0x1;
		cmos_write(boot_partition, 0x80);
	}
}
```

#### CMOS Layout table structure:
CMOS layout is the part of coreboot table. It is used to store the various coreboot parameters and its values. In coreboot, the cmos.layout file is used to the store the parameter for Boot OS selection as below,

In entries table,

	1024 	1 	e 	9 	boot_partition
	
In enumerations,

	ID	value		text
	9	0		BOOT_PRIMARY_PART
	9	1		BOOT_RECOVERY_PART

### Stage T6
This stage will try to start the OC-WATCHDOG daemon process from Linux.
               
		GPIO_S0_SC[059] = 0
		GPIO_S5[09] = 1

### Stage T7
The OC-WATCHDOG process responds to TIVA via OC_MIDDLEWARE to indicate the successful booting of Linux.

		GPIO_S0_SC[059] = 1
		GPIO_S5[09] = 1

Current implementation provides the ability to log the boot progress, failure trend during Intel SoC boot, and statistics of pass/failure cases for analyzing the stability of the system in the field.

### Further Additions
Implementation Details from TIVA side to monitor this boot progress will be added to this wiki. Actions to be taken based on various abnormal scenarios during this operation to be discussed.
