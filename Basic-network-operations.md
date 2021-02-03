This tutorial require minimum release 0.2 of the codebase.

## Initial access to the RPI
Once a new Image was downloaded or the Update-script was launched, the RPI is available via DHCP on its `eth0` interface. After running an update, the RealTime-HAT network connection is not available. In this mode its wise to ensure to have the wifi connection available as management interface for further steps.

### Activating the HAT's network function.
The network function of the HAT depends on the loaded FPGA configuration. The actual FPGA configuration is loaded during startup automatically by the script `/etc/init.d/INR_FPGA_load`. To activate the automatic FPGA configuration the file `/usr/share/InnoRoute/user_bitstream.bit` is required. To download/update your personal FPGA configuration the script /usr/share/InnoRoute/INR_update_bitstream.sh needs to be launched. This will download your `user_bitstream.bit` and activate the automatic load during startup.

## Network access using the RealTime-HAT