* Each RealTimeHAT is unique. By purchasing a HAT, you acquire the hardware itself and a basic feature set enabling precise time synchronization via hardware timestamping and time-aware shaping via TA-prio.  
* But your HAT can do more ;) We have collected a set of use cases and additional features that you can enable for your HAT.  
* The complete set of features is listed here: [RealTimeHAT feature table](https://innoroute.com/hat_ext/#featureoverview).  
* After contacting us (info@innoroute.de) for feature activation, you can simply run `sudo INR_change_bitstream` to select your new use case.  
* Each use case may contain additional features that will be available if your FPGA ID matches. You can check the enabled features by running `INR_FPGA_license`.  

## Currently available features:
* UC0: Enabled hardware timestamping and software TAS  
* UC1: Hardware flow acceleration and hardware TAS  
* UC4: Passive TAP (only available on TSAnalyser)
