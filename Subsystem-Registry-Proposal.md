# Motivation

In order to reduce code duplication and difficulty of adding subsystems, we're proposing creating a subsystem registry module. This module would serve as a central interface for managing and communicating across subsystems, allowing us to reference subsystems by their ID rather than calling directly into them.

For example, our current codebase requires subsystems to expose a number of functions and variables that are called directly by external systems. We then must rely on large switch-case statements to handle each subsystem individually:

```C
switch (pOCMPMessageFrame->message.subsystem) {
	case OC_SS_SYS:
		bb_process_sys_msg(pOCMPMessageFrame);
		break;
	case OC_SS_PWR:
		Util_enqueueMsg(powerCtrlMsgQueue, semPowerCtrl, pMsg);
		break;
	case OC_SS_BMS:
		Util_enqueueMsg(bms_msg_queue, bms_sem, pMsg);
		break;
	case OC_SS_HCI:
		Util_enqueueMsg(ledCtrlMsgQueue, semLEDCtrl, pMsg);
		break;
	case OC_SS_ETH_SWT:
		Util_enqueueMsg(eth_sw_MsgQ, eth_sw_sem, pMsg);
		break;
	case OC_SS_OBC:
		Util_enqueueMsg(obcMsgQueue, semObc, pMsg);
		break;
	case OC_SS_GPP:
		Util_enqueueMsg(gpp_msg_queue, gpp_sem, pMsg);
		break;
	case OC_SS_SDR:
		Util_enqueueMsg(rfSdrMsgQueue, semRFSdr, pMsg);
		break;
	case OC_SS_RF:
		Util_enqueueMsg(rfCtrlMsgQueue, semRFCtrl, pMsg);
		break;
	case OC_SS_SYNC:
		Util_enqueueMsg(syncCtrlMsgQueue, semSyncCtrl, pMsg);
		break;
	case OC_SS_TEST_MODULE:
		Util_enqueueMsg(testModuleMsgQueue, semTestModule, pMsg);
		break;
	default:
		LOGGER_ERROR("BIGBROTHER::ERROR::Unkown message type 0x%x for OpenCellular.\n",
					 pOCMPMessageFrame->message.subsystem);
		free(pMsg);
}
```

Using the subsystem registry, this would reduce down to:
```C
OCSubsystem *ss = SSReg_get(pOCMPMessageFrame->message.subsystem);
if (!ss) {
    LOGGER_ERROR("BIGBROTHER::ERROR::Unkown subsystem 0x%x for OpenCellular.\n",
                 pOCMPMessageFrame->message.subsystem);
    free(pMsg);
}
Util_enqueueMsg(ss->queue, ss->sem, pMsg);
```
Which could then be wrapped into a generic `SendMessageToSubsystem(id, msg)` method.

# Design
The subsystem registry is a simple array of structs that contain the variables and function pointers required for a common interface across the various subsystems.

## SS Struct (Example)
```C
typedef struct {
	/* Message queue handles */
	Queue_Handle msgQueue;
	Semaphore_Handle sem;
	
	/* Function table */
	SSInitFn init;
	SSResetFn reset;
} OCSubsystem;
```
## Registry
Subsystems expose a registry entry to be entered in the subsystem table. This is the only extern required, so subsystems can easily be enabled/disabled for testing by manipulating this table. Indices in this table correspond to the `OCMPSubsystem` macro.
```C
OCSubsystem *ss_reg[OC_SS_MAX] = {
	[OC_SS_SYS] = &ssSys_Registy,
	[OC_SS_PWR] = &ssPwr_Registry,
	...
};
```

# Discussion
Please use [issue #40](../issues/40) for discussion