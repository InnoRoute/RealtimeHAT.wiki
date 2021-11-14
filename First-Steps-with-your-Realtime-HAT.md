# Before you Start
* The Real-Time HAT™ provides an Artix-FPGA with 3 Ethernetports and RaspberryPI Pinheader.
* The development of Software for the RT-HAT is currently done for Raspberry version 4. The provided software will most likely not work with other Raspberry-Versions. (feel free to port the code ;) )

# Video

The following video shows the steps described in this tutorial.

<a href="https://innoroute.com/realtimehat-first-steps-tutorial/"  target="_blank">
        <img src="pictures/video.png" alt="Video Tutorial">
      </a>

# Mechanical Assembly

Start with a Raspberry Pi and put an extension connector on the 40-pin Raspberry GPIO connector as shown in Figure below. Add four distance holders with a length of 19mm minimum.

![ Raspberry Pi with mounted 40-pin extension Connector and Distance Holders
](pictures/rth_assembly1.jpg)

Then place the Real-Time HAT™ on top and push gently down until the 40 pins of the GPIO extension traverse the surface-mount connector.

![ Raspberry Pi with mounted Real-Time HAT™
](pictures/rth_assembly2.jpg)

Take care that the downside pins of the RT-HAT not touching the Ethernet jacks of the RaspberryPI. The following figure shows the minimum distances used to stack the RT-HAT in combination with other HAT's e.g. the PoE-HAT.

![RT-HAT distances in side view](pictures/rth_mech1.jpg)
* Note: 19mm is the calculated minimum distance, 20mm might be better, please ensure there is no electrical contact between HAT and Raspberry.
## Cooling (strongly recommended)
![Example picture for cooling](pictures/RaspiHATfan.jpg)
* Depending on you application maybe cooling is an good option.
* A RealTime-HAT case with cooling option will be available soon.
* It is strongly recommended to keep the FPGA temperature below 60°C. If the temperature reaches 75°C the FPGA will disable features to protect the hardware.
![Example picture for cooling](pictures/RaspiHATfan2.jpg)
# Software preparation
* Download the current RT-HAT reference image from the InnoRoute website: https://my.hidrive.com/share/3ugldbuowd (there might be several files, use the one with the highest number and highest release version. Don't use images from the unstable folder.)
    * To include the RT-HAT tools into an common RaspberryOS-Image follow the Steps in [Packet-install](https://github.com/InnoRoute/RealtimeHAT/wiki/Packet-install)
    * see https://www.raspberrypi.org/documentation/installation/installing-images/README.md for help with the software-image handling
* Flash the Software image to an SD-card and mount it in you Raspberry with attached RT-HAT
* Poweron your Raspberry, please note to use an USB-C-Powersource with minimum 10W and low ripple, the quality of the Power-source and the USB-cable can affect your setup negatively.

# Headless network configuration

* it is recommended to use an wifi-connection to your Raspberry for management purposes. See https://www.raspberrypi.org/documentation/configuration/wireless/headless.md or https://www.raspberrypi.org/documentation/configuration/wireless/wireless-cli.md for help.
    
# Firstboot
    
* Bootup your Raspberry4 and login via ssh using `pi:raspberry` password.
* Change your password!
* Run `/usr/share/InnoRoute/INR_selftest.sh` to bringup your HAT
    * This script will load a selftest configuration to the FPGA and readout the current settings via SPI and check the Ethernet connectors.
    * You will need two (short) ethernet cables to run the network test.  

# FPGA configuration update
* run `/usr/share/InnoRoute/INR_update_bitstream.sh`
    * the script will read your FPGA's ID and download the newest FPGA configuration from https://github.com/InnoRoute/RT-HAT-FPGA
    * the FPGA will be configured with the new file
    * from now, the FPGA configuration will be loaded automatically after boot
     
# Next Steps
* To learn how to use your RT-HAT see [Using-the-RT-HAT](https://github.com/InnoRoute/RealtimeHAT/wiki/Using-the-RT-HAT).