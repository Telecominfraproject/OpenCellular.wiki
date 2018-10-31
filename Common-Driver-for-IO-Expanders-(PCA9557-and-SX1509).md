## Motivation  
OpenCellular Connect-1 platform uses various devices like temperature sensors, current monitoring sensors across different subsystems. Due to limited GPIO pins on TIVA, various GPIO expanders have been used which offer additional pins to allow configurations of multiple devices seamlessly.  As these are used across subsystems, it is very much required to develop common lower driver layer to be used across. Specific wrapper can be added as per the specific requirement for each subsystem. This will maintain modularity and also avoid code duplication. This can be extended further to add any new GPIO expander by just creating a new driver file without modifying top level.  
#### This is related to Issue #3.

## Current Design 
In current HW design for Connect-1, there are 2 GPIO expanders namely, PCA9557 and SX1509, used in GBC, RF boards. PCA9557 is mainly used for controlling RF switches, attenuators and reset pins of some of the devices. SX1509 is used to control LED operations and to monitor interrupt pins for sensor alerts i.e., temperature alert, current alert.  

In the current SW design, each subsystem has its own APIs for reading and writing into GPIO expander registers, which adds code duplication and also impacting modularity.  

### Example
Each sub system RF and SDR has individual i2c read and write APIs as below for PCA9557.  

The function rffe_ioexp_i2c_read reads the registers from the IO expander PCA9557. Parameters like slave address and register address need to be passed as the arguments to get the register values.  
```C
ReturnStatus rffe_ioexp_i2c_read(uint8_t slaveaddress, uint8_t regaddress, uint8_t *value) 
{
    ReturnStatus status = RETURN_OK;
    .........................
    .........................
    if (I2C_transfer(rfFEHandle, &rfFETransaction)) {
        *value = rxBuffer;
    }
    else {
        DEBUG("RFFEI2C:ERROR:: I2C read failed\n”);
        status = RETURN_NOTOK;
    }
    return status;
}
```  
The above function can be used to find the RF band configuration as below:  
```C
ReturnStatus rffe_ctrl_get_band(rfChannel channel, rfBand *band)
{
    ReturnStatus status = RETURN_OK;
    .........................
    .........................
    /* Read the Output port Register to get RF Band Configuration */
    status = rffe_ioexp_i2c_read(channelAddress, RFFE_IO_OUTPUT_PORT_REG, &regValue);
    if(status != RETURN_OK){
        DEBUG("RFCTRL::ERROR: Failed in reading Output Port Register\n”);
        return status;
    }
    .........................
    .........................
    return status;
}
```
Like rffe_ioexp_i2c_read function, in SDR subsystem we do have function called sdr_ioexp_i2c_read which does the same operation. In this case also you need to pass same set of arguments such as slave address and register address to read the value of the register.
```C
ReturnStatus sdr_ioexp_i2c_read(uint8_t slaveaddress, uint8_t regaddress, uint8_t *value)
{
    ReturnStatus status = RETURN_OK;
    .........................
    .........................
    if (I2C_transfer(sdrFEHandle, &sdrIoExpTransaction)) {
    *value = rxBuffer;
    }
    else {
        DEBUG("RFFEI2C:ERROR:: I2C read failed\n”);
        status = RETURN_NOTOK;
    }
    return status;
}
```
So both of these functions are doing similar operation across different subsystems.  If this IO expander is added to any other subsystem, current design requires additional function as above to handle this read/write.  Similar issue will be with SX1509. Initially it was used only for LED.  

But additional 2 such SX1509 are added in GBC to monitor sensor alerts. To avoid this code duplication, we are coming with new proposed design to make it more modular and easily scalable.  

## Proposed Design:
One common low level driver file for each GPIO expander will be developed.  This driver file will expose all the required register read/write functions associated with this device. This can be used across any subsystems which want to use that IO expander device. Specific wrapper functions can be added to subsystem depending on the functionalities it wants to execute.  

Also instead of giving very common register read/write, the driver file has been designed in such a way that read/write APIs are divided for considering specific configuration, status, alert registers. This provides better readability and usage. This also avoids passing any register address as the argument.  
### Examples:  
#### 1. PCA9557:  
GPIO expander PCA9557 has 4 types of registers- Input, Output, Configuration and Polarity Inversion register. These registers will have their own read and write APIs. These APIs internally call RTOS driver i2c read and write function calls.  
The PCA9557 common driver file shall have functions as ioexp_read_input, ioexp_read_output which reads Input and    
output registers, respectively.  The argument ‘subsystem name’ indicates the subsystem using this driver calls.     
```C
ReturnStatus ioexp_get_output(	OCMPSubsystem subSystem, uint8_t slaveAddress, uint8_t *outputRegValue)
{
	ReturnStatus status = RETURN_OK;
	.........................
	.........................
	status = i2c_get_ioexp_Handle(&ioExpHandle, subSystem);
	if (status != RETURN_OK) {
		LOGGER_ERROR("IOEXP:ERROR:: Failed to get I2C Bus for IO Expander 0x%x of subSystem 0x%x.\n",                   
                            slaveAddress, subSystem);
	} else {
		status = i2c_reg_read(ioExpHandle, slaveAddress, IOEXP_PCA9557_INPUT_PORT_REG, &tmpValue, 1);
		if (status == RETURN_OK) {
			*outputRegValue = (uint8_t) tmpValue;
		}
	}
	return status;
}
```  
The above function can be used in the RF sub system as below to find the RF band configuration:  
```C
ReturnStatus rffe_ctrl_get_band(rfChannel channel, rfBand *band)
{
	.........................
	.........................
	/* Read the Output port Register to get RF Band Configuration */
	status = ioexp_get_output(OC_SS_RF, channelAddress, &regValue);
	if (status != RETURN_OK) {
		DEBUG("RFCTRL::ERROR: Failed in reading Output Port Register of IO Expander 0x%x pins.\n", 
                      channelAddress);
		return status;
	}
	.........................
	.........................
	return status;
}
```
Also the same common driver function ioexp_get_output can be used in the SDR subsystem to reset the FX3.
```C
ReturnStatus sdr_fx3_reset(void)
{
	.........................
	.........................
        status = ioexp_get_output(OC_SS_RF, SDR_IO_FX3_ADDRESS, &regValue);
	if (status != RETURN_OK) {
		LOGGER_ERROR("SDR:ERROR:: Failed in reading output register\n");
		return status;
	}

	/* Toggle FX3 reset pin to low */
	status = ioexp_set_output(OC_SS_RF, SDR_IO_FX3_ADDRESS, 0x00);
	if (status != RETURN_OK) {
		LOGGER_ERROR("SDR:ERROR:: Failed in toggling FX3 reset pin to low\n");
		return status;
	}
	.........................
	.........................
	return status;
}
```
Hence a single API can be used across multiple subsystems for reading and writing into GPIO expander register by just passing the subsystem name in the argument lists.This shall eliminate the current design duplication code.

#### 2. SX1509:  
SX1509 provides various registers for configuration and various controls to handle LED operation. This driver has been designed with individual APIs for set/get various configuration/status/interrupts and can be used across various sub systems.
```C
ReturnStatus ioexp_led_get_data(OCMPSubsystem subSystem, uint8_t slaveAddress, sx1509RegType regType, uint8_t *regValue)
{
	ReturnStatus status = RETURN_OK;
	.........................
	.........................
	status = i2c_get_ioexp_led_handle(&ioExpLedHandle, subSystem);
	if (status != RETURN_OK) {
		LOGGER_ERROR("IOEXPLED:ERROR:: Failed to get I2C Bus for LED Board 0x%x.\n", slaveAddress);
	} else {
		status = i2c_reg_read(ioExpLedHandle, slaveAddress, regAddress, &value, 1);
		if (status == RETURN_OK) {
			*regValue = (uint8_t) (value);
		}
	}
	return status;
}
```
The ioexp_led_get_data function can be used in HCI subsystem for LED component for system boot up as below:
```C
ReturnStatus hci_led_system_boot(void)
{
	.........................
	.........................
	/* Turn on the LEDs one by one from Left to Right of LED Board */
	for (index = 0; index < HCI_LED_GREEN_NOS; index++) {
		status = ioexp_led_get_data(OC_SS_HCI, led_green_on_data[index][1],
						(sx1509RegType)led_green_on_data[index][2], &regValue);

		regValue &= (led_green_on_data[index][3]);

		status = ioexp_led_set_data(OC_SS_HCI, led_green_on_data[index][1],
						sx1509RegType) led_green_on_data[index][2], regValue, 0, 1);

		.........................
		.........................
	}
	return status;
}
```
Above kind of approach will make the current design code more modular and avoids the code duplication.
## Further Enhancements:  
Any further comments/suggestions are welcomed to enhance this feature.