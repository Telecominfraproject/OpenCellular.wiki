# RF Test for OpenCellular

## Introduction
This document describes the test procedures for the RF test using osmocom gsm stack.

# Requirements:
  1) OpenCellular base station with the osmo-stack loaded.
  2) A couple of RF cables.
  3) Two 5 Watt RF attenuators of 30 dB.
  4) Two N-type RF connectors.
  5) Spectrum analyzer with GSM demodulation.

## Test procedure
    1. Login to base station.
    2. Copy osmo_API.py file to the base station.osmo_API.py can be found at below link with the usage 
       details.

[Download osmo_API](https://github.com/markhor/OpenCellular/tree/master/software/Osmo_API)

       Note: Default installation path is /usr/local/osmo_buit/bin now.
    3. Connect the RF Cables and attenuators to the base station and spectrum analyzer.

[[images/rftest/setup_1.png]]

[[images/rftest/setup_2.png]]

    4. Start ocmw_usb_revc application located at /home/oc/host/ocmwcfolder.
    5. Execute the osmo_API.py with the appropriate parameters.
[Check osmo_API Usage](https://github.com/markhor/OpenCellular/tree/master/software/Osmo_API)
       
       I am starting osmo_API.py with 2 chains, arfcn 1 and TX and RX attenuation from the transceivers as 10. 
       More details on the parameters can in github read me page for osmo_API. If we want to test with full power use tx attenuation as 0.

 [[images/rftest/osmo_API.png]]

    6. Control the OC front end attenuation level using occli application.
       
 [[images/rftest/occli.png]]

    7. Set the value of front end tx attenuation level using occli.
       For every digital value you should see the difference of 0.5dB in power. 
       Command:
       For Chain 1:
       set config rf.ch1_fe.txattenuation <digital value>
       For Chain 2:
       set config rf.ch2_fe.txattenuation <digital value>

       
[[images/rftest/occli_cmd_1.png]]
       
       TX Front end attenuation is set to 60 (30dB) for Chain 1.

[[images/rftest/occli_spect_1.png]] 
       
       Power level captured -4 dBm

[[images/rftest/occli_cmd_2.png]]
       
       TX Front end attenuation is set to 56 (28dB) for Chain 1.

[[images/rftest/occli_spect_2.png]]
       
       Power level captured -2 dBm

    8. These steps can be performed for any digital value from 0 to 60. As you go lower than 30 you might see power 
       saturation in power levels. So make sure osmo_API.py is started with higher attenuation value for the transceiver.

   
    9. Perform the test on both Chain 1 and Chain 2.

    10. Power amplifiers for Chain 1 and Chain 2 can also be enabled and disabled using occli command.
        Enabling PA for Chain 1:
        enable rffe.ch1

        Disabling PA for Chain 1:
        disable rffe.ch1
       
        Enabling PA for Chain 2:
        enable rffe.ch2

        Disabling PA for Chain 2:
        disable rffe.ch2

## Important Notes:
1) Make sure OC Antennas are properly terminated.
2) OC units are not calibrated you might see power saturation ate different digital values.
3) Front end attenuation is calculated by (digital value / 2).
4) For max power:

   1. Keep ADI attenuation level to 0.

      python3 osmo_api.py -n 2 -T 1 -a 1 -t 0 -r 0 -x -i

   2. Set Front end attenuation to 13 dBm

      set config rf.ch1_fe.txattenuation 26

      set config rf.ch2_fe.txattenuation 26

   3. Enable PA
     
      enable rffe.ch1

      enable rffe.ch2



    
  


 
      
       




 
  


