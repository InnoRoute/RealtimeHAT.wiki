short descriptions of the Realtime-HAT scripts placed in /usr/share/InnoRoute/

## `INR_update_bitstream.sh`
Checks Git Repository `InnoRoute/RT-HAT-FPGA` for new Bitstream and if available flashes the new bitstream on the FPGA.
If you restart the system or interrupt the power supply, the new Bitstream will no longer be flashed on the FPGA, but is stored at `/usr/share/innoRoute/user_bitstream.bit`.
Note that the Bitstream is personalized and encrypted for each HAT.
Bitstreams not intended for the specific HAT will not work.
**If the FPGA is not configured, no Ethernet connection is possible**.

## `INR_selftest.sh`
Selftests the HAT.
<!--- Connect a short Ethernet patch cable between Port 1 of the Real-Time HAT and the Ethernet port of the Raspberry Pi.
Connect Port 2 of the Real-Time HAT™ via an Ethernet patch cable with your router.
Your Real-Time HAT is now able to forward packets. -->

## `INR2spi`
Reads and writes register information of the FPGA over SPI.
To use the reading mode, call the script with an address as a parameter e.g. `INR2spi 0x1234 # read from register 0x1234`
To use the writing mode, call the script with an address and data as parameters e.g. `INR2spi 0x1234 0x5678 # write 0x5678 to 0x1234`
See `INR_show_registers.sh` for actual register-map

## `INR_write_bitstream`
Writes new FPGA configuration (Bitstream)

## `eepflash.sh`
Writes or reads `.eep` binary image to/from HAT EEPROM on a Raspberry Pi

## `INR_show_registers.sh`
Displays the actual FPGA register-map
