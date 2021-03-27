* The python module enables the usage of the most realtimehat function within python3
* The module is installed in all images beginning from r0.4, to install it manually run `pip3 install rt-hat-inr`

# Modules
## FPGA

* This module gives you access to the FPGA registers

### Read out the FPGA status

```
wget https://raw.githubusercontent.com/InnoRoute/RT_HAT_python/main/example/fpga_status.py
python3 fpga_status.py
```
## TAS
* This module control the 802.1 Qbv TimeAwareShaper on the hat
* note: under construction will be available soon

## FLOWCACHE
* This module control the Flowcache for hardware matching packets on the FPGA
* note: under construction will be available soon