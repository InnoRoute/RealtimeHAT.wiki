First Steps with your Realtime-HAT
===
# Before you Start
* The Realtime-HAT provides an Artix-FPGA with 3 Ethernetports and RaspberryPI Pinheader.
* The development of Software for the RT-HAT is currently done for Raspberry version 4. The provided software will not work with other Raspberry-Versions. (feel free to port the code ;) )

# Mechanical Assembly

Start with a Raspberry Pi and put an extension connector on the 40-pin Raspberry GPIO connector as shown in Figure below. Add four distance holders with a length of 19mm minimum.

![ Raspberry Pi with mounted 40-pin extension Connector and Distance Holders
](pictures/rth_assembly1.jpg)

Then place the Real-Time HAT on top and push gently down until the 40 pins of the GPIO extension traverse the surface-mount connector.

![ Raspberry Pi with mounted Real-Time HAT
](pictures/rth_assembly2.jpg)

Take care that the downside pins of the RT-HAT not touching the Ethernet jacks of the RaspberryPI. The following figure shows the minimum distances used to stack the RT-HAT in combination with other HAT's e.g. the PoE-HAT.

![RT-HAT distances in side view](pictures/rth_mech1.jpg)

# Software preparation
* Download the current RT-HAT reference image from the InnoRoute website: https://my.hidrive.com/share/3ugldbuowd
    * To include the RT-HAT tools into an common RaspberryOS-Image follow the Steps in [Packet-install]
* Flash the Software image to an SD-card and mount it in you Raspberry with attached RT-HAT
* Poweron your Raspberry, please note to use an USB-C-Powersource with minimum xxW (tbd) and low ripple, the quality of the Power-source and the USB-cable can affect your setup negatively.
    
# Firstboot
    
* Bootup your Raspberry4 and login via ssh using `pi:raspberry` password. (The Raspberry is DHCP-client on eth0(don't use the HAT for Ethernet now!))
* Change your password!
* Run `/usr/share/InnoRoute/INR_selftest.sh` to bringup your HAT
    * This script will load a selftest configuration to the FPGA and readout the current settings via SPI, the green light should light up at the RealTime-HAT.    

# FPGA configuration update
* run `/usr/share/InnoRoute/INR_update_bitstream.sh`
    * the script will read your FPGA's id and download the newest FPGA configuration from https://github.com/InnoRoute/RT-HAT-FPGA
    * the FPGA will be configured with the new file
    
    
# Updating
* the script `/usr/share/InnoRoute/INR_update_bitstream.sh` will download the newest FPGA configuration for your board, use `-r` to selct an other release from https://github.com/InnoRoute/RT-HAT-FPGA
    
# Next Steps
* To learn how to use your RT-HAT see [Using-the-RT-HAT].