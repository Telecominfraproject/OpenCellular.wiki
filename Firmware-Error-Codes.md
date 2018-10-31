# Firmware Error Codes
This page lists available error code along with it's descriptions for the OpenCellular firmware. 
OpenCellular firmware when returns error codes it does in below format.

    {Source of Origin}:{Error Code}:{Error Message}

**For example:**

##### OC_FMW_GPP:ERR_OC_HW_I2C_READ_FAIL: Fail to read I2c register for device.
* OC_FMW_GPP : This tells about the source of error.
* ERR_OC_HW_I2C_READ_FAIL : This tells about the Error code.


While the text for error message might change, error code will stay same. 
Error codes for firmware has been categorized into three specific categories:

 1. OCMP Errors.
 2. OC Hardware Errors.
 3. OC Errors

## OCMP Errors:

OCMP Errors are related to OCMP frame structure.


| # | Error Code | Error Message |
| :--:| :----------:| :----------: |
| 0x01 | ERR_OCMP_INVALID_SS_TYPE | Invalid Subsystem |
| 0x02 | ERR_OCMP_INVALID_COMP_ID | Invalid component Id |
| 0x03 | ERR_OCMP_INVALID_PARAM_ID | Invalid parameter info. |
| 0x04 | ERR_OCMP_INVALID_MSG_TYPE | Invalid message type. |
| 0x05 | ERR_OCMP_INVALID_ACTION_TYPE | Invalid action type. |
| 0x06 | ERR_OCMP_INAVLID_IFACE | Invalid Interface |


## OC HW Errors:

OC HW Errors are related to any device access failures.


| # | Error Code | Error Message |
| :--:| :----------:| :----------: |
| 0x11 | ERR_OC_HW_FAILED_I2C_BUS_OPEN | Failed to open I2C bus. |
| 0x12 | ERR_OC_HW_FAILED_I2C_READ| Failed to read I2C  device. |
| 0x13 | ERR_OC_HW_FAILED_I2C_WRITE| Failed to write I2C device.  |
| 0x14 | ERR_OC_HW_UART_MSG_FAILURE| UART message corrupted. |
| 0x15 | ERR_OC_HW_USB_MSG_FAILURE| USB message corrupted. |


## OC Errors:

OC Errors are related to any software specific failures found during device initialization, configuration and status checking of the devices.


| # | Error Code | Error Message |
| :--:| :----------:| :----------: |
| 0x21 | ERR_OC_CONFIG_FAILURE| Configuration failure for device. |
| 0x22 | ERR_OC_INVALID_INPUT_VALUE| Invalid value passed to device. |
| 0x23 | ERR_OC_INAVLID_OPERATION| Operation not permitted.  |
| 0x24 | ERR_OC_MEMORY_ALLOCATION_FAILURE| Out of memory. |
| 0x25 | ERR_OC_INVALID_STATE| Invalid state to perform operation.  |
| 0x26 | ERR_OC_RESET_STATE| Device in reset state. |
| 0x26 | ERR_OC_UART_TIMEOUT| Timeout while waiting for receiving message. |
| 0x27 | ERR_OC_WRONG_PKT_FRMT| Message format is corrupted. |


**Note:** : Error codes for Ethernet and specific error for the subsystem still to be updated.

## Implementation Details
Error codes are returned with in the OCMP frame by setting particular bit of the parameter info field and corresponding payload byte to error code. 

**For example**

Considering a case where we are trying to configure power subsystem Lithium Ion battery temperature sensor whose working temperature range  is -20 degree Celsius to 65 degree Celsius. We will try to set the critical limit for the temperature sensor to 100 degree Celsius which is beyond it's working temperature range.Hence, this config request will return a failure. Lets have a look how this OCMP request goes from the CLI to firmware and how firmware responds to CLI.  
CLI input form prompt will be as below:

    $power.lion.ts.config set -20 50 64 

OCMP frame for this request will look like below:
  
**OCMP CONFIG SET FRAME**

| SOF | FrameLength | Interface | Seq.No. | TimeStamp | Subsystem | ComponentId | MsgType | ActionType | ParameterInfo | TEMP LOW LIMIT |TEMP HIGH LIMIT | TEMP CRTICAL LIMIT | 
| :--:| :----------:| :----------: | :----------: |  :----------: |  :----------: |  :----------: |  :----------:|  :----------:|  :----------: |  :----------: |  :----------: |  :----------: |
| 0xFF     | 0x03 | 0x00 | 0x00  | 0x00 | POWER | LION_TEMP_SENSOR | CONFIG | SET | 0x07 | 0xEC | 0x32 | 0x64 | 
   
if we check the parameter field of OCMP frame, we can see it has three LSB set. Each bit represent a parameter which needs to be configured.

 * First LSB represent Temperature sensor Low limit.
 * Second LSB represent Temperature sensor High limit.
 * Third LSB represent Temperature sensor critical limit.
  
Firmware will receive this OCMP frame and after parsing it will try to verify config limits. It will compare all three limits to the expected input range of the Lithium Ion temperature sensor. Finding critical value out of range it will not set the critical limit and will return failure for the critical limit configuration.

OCMP frame for this response will look like below:
  
**OCMP CONFIG REPLY FRAME**

| SOF | FrameLength | Interface | Seq.No. | TimeStamp | Subsystem | ComponentId | MsgType | ActionType | ParameterInfo | TEMP LOW LIMIT |TEMP HIGH LIMIT | TEMP CRTICAL LIMIT | 
| :--:| :----------:| :----------: | :----------: |  :----------: |  :----------: |  :----------: |  :----------:|  :----------:|  :----------: |  :----------: |  :----------: |  :----------: |
| 0xFF  | 0x03 | 0x00 | 0x00  | 0x00 | POWER | LION_TEMP_SENSOR | CONFIG | REPLY | 0x06 | 0x00 | 0x00 | ERR_OC_INVALID_INPUT_VALUE|

If we check the OCMP frame third bit of the parameter field is set which means that firmware has failed to configure this parameter while other two bits are low which means configuration for these parameters is successful. So to figure out why third parameter really failed we need to read the corresponding byte for the parameter from the OCMP payload.
This byte will be contain the error code for the failure. For above example third bit is set in parameter info field which is for the critical temperature limit.On reading the byte for critical temperature from payload we find the error code ERR_OC_INVALID_VALUE which specify the value is not valid.

CLI will display this info on the prompt as below

    $OC_FMW_POWER:ERR_OC_INVALID_INPUT_VALUE: Invalid input value for third parameter. 

# Last Error 
In addition to above error code reporting OpenCellular will also provide option to read the last error for any of the subsystem from cli command prompt.

**For Example**

    $power.cmd getlasterror   

Each subsystem will maintain a record for the last error it has found which can be queried by operator anytime.  
 
## Next Steps
1. How to pass the module specific error to the CLI.

    One of the possible solution can be to add a generic error type and then query the specific error by using get last error command but we still need to decide what level of information has to be returned by it.


     