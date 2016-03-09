This layer contains bitbake recipe and configuration files for building image with these specific options:
* Ethernet via USB port on BeagleBone Black
* Static IPs on eth0 and usb0 interfaces
* Port forwarding on specified TCP/UDP ports.

## Bitbake recipe
Bitbake prepares a recipe with Beaglebone as connection of the MCU to the PC.
Target recipe name is ltenad2-mcu-cdc-ncm. Execution prepares files for SD CARD with settings described higher. 