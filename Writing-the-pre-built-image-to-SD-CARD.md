If there are no necessary changes in configuration, it is possible to use pre-built image. It is stored on [Peiker fileman](https://services.peiker.de/fileman/ws-2014-058-cib-atm-02-bmw-rec/Development_Environments/USB_test_Sw_for_CAN-MCU_(aka_NAD_Simulator)) storage. It contains 3 files:
* MLO
* u-boot.img
* ltenad2-mcu-cdc-ncm-beaglebone.tar.gz

Complete process to create bootable SD CARD is described on [Oto's wiki](https://github.com/linneman/planck/wiki/How-to-create-a-Boot-SD-Card-for-the-BeagleBone-black). In part [install the image data](https://github.com/linneman/planck/wiki/How-to-create-a-Boot-SD-Card-for-the-BeagleBone-black#install-the-image-data) use directory contains unpacked archive from Peiker fileman location.