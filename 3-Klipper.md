# Klipper-for-TwoTrees-Sapphire-Plus-SP5

Klipper printer-twotrees-sapphire-plus-sp-5-v1-2020.cfg

https://github.com/Klipper3d/klipper/blob/master/config/printer-twotrees-sapphire-plus-sp-5-v1-2020.cfg

Generic

https://github.com/Klipper3d/klipper/blob/master/config/generic-mks-robin-nano-v1.cfg


## Installing Klipper on Sapphire Plus (SP-5)


`cd klipper`

`sudo make menuconfig`

enable "extra low-level configuration setup"

select the 28KiB bootloader, 

and serial on USART3 PB11/PB10 communication.

Note that the "make flash" command does not work with MKS Robin boards.# Note that the "make flash" command does not work with MKS Robin boards.

So run...

`sudo make`

and run the following command:

`python3 ./scripts/update_mks_robin.py ./out/klipper.bin ./out/Robin_nano35.bin`

Copy the file out/Robin_nano.bin to an SD card and then restart the printer with that SD card.

[Download Robin_nano35.bin ready to flash](https://github.com/Travis90x/TwoTrees-Sapphire-Plus-SP5/blob/default/Klipper-Firmware/Robin_nano35.bin)

 

https://3dprintbeginner.com/how-to-install-klipper-on-sapphire-plus/

https://makerme.blog/posts/installing-klipper-on-sapphire-plus/


## A simple print recovery system for Klipper

https://github.com/pappicio/plr-klipper

## Klipper Splash Screen Creator

https://github.com/pappicio/klipper-splash-creator/tree/main/WindowsApp1

