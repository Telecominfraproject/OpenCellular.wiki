# Overview
The GSM and Iridium modules provide AT command interfaces over UART. In order to communicate with these devices, the OC FW uses the following stack:

| Layer                   | Description                                                                          |
|:-----------------------:|:------------------------------------------------------------------------------------ |
| Control layer           | Orchestrates AT commands to control device and communicates with Gossiper            |
| Typesafe device wrapper | Provides a C-interface bridge to string-based AT command layer (sbd, gsm, etc.)      |
| AT command layer        | Sends commands and handles responses/unsolicited messages from AT-compatible devices |
| UART I/F                | Standard TI UART interface                                                           |
| HW-specific driver      | Driver for UART hardware (Tiva UART, XR20M1170, USB CDC, etc)                        |

# AT Command Layer
The core of the communication stack is the AT command layer which handles transactions over UART to the AT-compatible device. It is responsible for formatting the outgoing commands and processing their information responses/result codes. This layer also passes unsolicited messages to higher layers through callbacks.

Most AT transactions follow a standard pattern:
```
AT{cmd}\r
[\r\n{information response}\r\n]
\r\n{Result Code}\r\n
```

This module is written to primarily handle these types of transactions, however has hooks to allow for more advanced parsing when required.

Additionally, this module will parse the information responses to commands. The `AT_Response` struct provides an array representing each parameter in the response. Each entry contains the datatype (int, int64, or string) and the payload. The next revision of this module will most likely remove this parsing due to the number of subtle differences in implementation between vendors. Instead, the module will return the raw information response and provide helper functions to allow the wrapper functions to parse/verify the data.

The standard interface for this module is as follows:
```C
bool AT_cmd(AT_Handle handle, AT_Response *res_out, const char *cmd_fmt, ...);
```

The main parameters are the `AT_Response` out param which holds a parsed version of the information response, and the `cmd_fmt` string that defines the format of the response. Internally, the function uses `sprintf` to generate the AT command, allowing the caller to pass in whatever datatypes they require and have them formatted automatically according to the format string.

## Examples
```C
if (AT_cmd(handle, &s_AtRes, "+CGMI")) {
    /* Parse s_AtRes here */
}

return AT_cmd(handle, NULL, "+CNMI=%u,%u,%u,%u,%u", mode, mt, bm, ds, bfr);
```

# Typesafe Device Wrapper
The device wrapper layer is a relatively straightforward layer that bridges the C and AT command ASCII interfaces. This allows the system to call commands such as `GSM_cmgf(s_hGsm, GSM_MSG_FMT_TEXT)` without having to worry about AT command formatting or response validation. It also leverages typechecking by the compiler to prevent invalid parameters from being sent to the device.

In the Connect-1 hardware, we provide two wrapper modules: sbd.c for Iridium, and gsm.c for the Fibocom G510 2G module. A typical wrapper function looks like:
```C
bool GSM_creg(GSM_Handle handle, GsmCregMode n) {
    return AT_cmd(handle, NULL, "+CREG=%u", n);
}

bool GSM_cimi(GSM_Handle handle, uint64_t *imsi) {
    if (!AT_cmd(handle, &s_AtRes, "+CIMI")) {
        return false;
    }
    
    if (s_AtRes.paramCount != 1) {
        return false;
    }

    if (s_AtRes.param[0].type != AT_PARAM_TYPE_INT64) {
        return false;
    }

    *imsi = *(s_AtRes.param[0].pInt64);
    return true;
}
```