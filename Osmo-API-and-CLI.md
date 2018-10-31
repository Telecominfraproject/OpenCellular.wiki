# Overview: 
**Purpose:** *osmo\_API.py* is a python API and shell CLI exposing basic osmo functionality.

**Requirements**: Recent version of the full osmo-stack and libraries (post 13 Feb 17). Assumed default installation with osmo-trx located in "/home/opencellular/opencellular/osmo-trx/Transceiver52M/osmo-trx"

**Limitations**: API and CLI have only been tested on B210. Testing on Connect1 to come.

# Usage: 
Both the CLI and the API can be completely self-contained: starting/stoping the relevant layers of the osmo-stack.

##CLI: 
The CLI is "stated", such that you can not execute all the commands in a arbitrary order, but rather depends on the state of the DUT.

The below cases should cover all scenarios:

#### 1. A new interaction with the CLI is beginning.####

#####  A. DUT freshly booted, and FPGA requires binary file to be loaded.
In this case the binary file must be loaded and the DUT must be initialized. Only one TRX will be started. For example:  

```shell
> python3 osmo_API.py -n 2 -T 0 -a 124 -t 10 -r 0 -i True -l True -u "emcmilin"
```
- n: num_TRX=2 
- T: TRX_selected=0 
- a: ARFCN=124 
- t: tx-atten=10
- r: rx-atten=0 
- i: initialize=True
- l: loading_binary=True

note: this loading and initialization process will take about 40 seconds 

#####   B. A FPGA binary file has already been loaded, but the osmo-stack in unknown state on the DUT (all or none of the stack layers may be running). 
In this case only the DUT must be initialized and again one TRX will be started. For example:

```shell
> python3 osmo_API.py -n 2 -T 0 -a 124 -t 10 -r 0 -i True
```
- n: num_TRX=2 
- T: TRX_selected=0 
- a: ARFCN=124 
- t: tx-atten=10
- r: rx-atten=0 
- i: initialize=True
- u: user_of_osmo="emcmilin"

note: that -u will default to "opencelllular" which will be used for all DUT tests. But when hacking on something like a B210 to test the stack, you will have to pass username where osmo stack was installed (if not opencellular). Also, this initialization process will take about 20 seconds 


#### 2. Continuation of an interaction with the CLI.####
After either item 1A or 1B has been completed, more speedy interaction is possible. In this example we are now starting the 2nd TRX: 

```shell
> python3 osmo_API.py -n 2 -T 1 -a 1 -t 0 -r 0 
```
- n: num_TRX=2 
- T: TRX_selected=1 
- a: ARFCN=1 
- t: tx-atten=0
- r: rx-atten=0
 
note: the user here will default to "opencellular"


You may also change only one parameter, for example ARFCN (while keeping tx-atten and rx-atten static):

```shell
> python3 osmo_API.py -n 2 -T 0 -a 62 
```
- n: num_TRX=2 
- T: TRX_selected=1 
- a: ARFCN=62 

note: all other parameters remain unchanged

Minimum flags that can be passed is as follows:
  
```shell
> python3 osmo_API.py -n 2 
```
- n: num_TRX, if num\_TRX > 1

note: in this case, default of TRX 0 is assumed, and no parameters will be changed.



##API: 
An example of API functionality is in file: *'freq\_power\_sweep\_with\_osmo\_API.py'*.

Below block of code shows initialization, which serves to first close any components of the osmo stack that might be running. Then it opens up the appropriate control sockets to osmo-trx, per the osmo-trx readme. Then it starts osmo-trx, and finally initialize both TRXs with the parameter noted below.

```python
  num_TRX=2
  clear_stack('osmo-')
  ctl_socket=open_sockets(num_TRX)
  start_stack('osmo-trx', user, num_TRX, pause=25)
  initialize_TRX(ctl_socket[0], trx=0, arfcn=1, tx_atten=10, rx_atten=0) 
  initialize_TRX(ctl_socket[1], trx=1, arfcn=62, tx_atten=0, rx_atten=0) 
```

Below block of shows an example of sweeping through GSM900 ARFCNs on TRX 0, after the initialization is complete. At each ARFCN, this example sweeps through interesting tx_atten values, pausing for 5 seconds, when presumably some 'work' will be done. 

```python
  trx=0
  for arfcn in range(1, 124, 5):
    ctl_socket[trx].set_arfcn(arfcn)
    print ('arfcn: ', arfcn)
    time.sleep(5)
    for tx_atten in range(0, 40, 5):
      ctl_socket[trx].set_tx_atten(tx_atten)
      print ('tx_atten: ', tx_atten)
      time.sleep(5)
```

Because of the earlier initialization of TRX 1, the above sweep of TRX 0 will occur with TRX 1 transmitting with static parameters, in the background. If it is desired to measure TRX 0 only (while TRX 1 is disabled), the intialization should be as follows (for trx=0 or trx=1):

```python
  num_TRX=1
  clear_stack('osmo-')
  ctl_socket=open_sockets(num_TRX)
  start_stack('osmo-trx', user, num_TRX, pause=25)
  initialize_TRX(ctl_socket[0], trx=0, arfcn=1, tx_atten=10, rx_atten=0) 
```







