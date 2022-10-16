## Armbian with Klipper on [Allwinner Android TVBOX T95 max / Tanix TX6](https://www.amazon.it/gp/product/B07PK8B4SH)

![](https://m.media-amazon.com/images/I/61KcKc5a40L._AC_SX522_.jpg)

## Image of Armbian with Klipper by Giuseppe Di Resta
Klipperscreen with working HDMI display 
https://klippertv.altervista.org

## How to compile
`sudo apt-get -y install git`

`mkdir tvbox`

`cd tvbox`

`git clone https://github.com/armbian/build`

`cd build`

`wget https://www.inovato.net/build/quadra-patches.zip`

`unzip quadra-patches`

At the end, to compile automatically with Xfce DE...

`sudo ./compile.sh BOARD=aw-h6-tv BRANCH=current RELEASE=bullseye BUILD_MINIMAL=no BUILD_DESKTOP=yes KERNEL_ONLY=no KERNEL_CONFIGURE=no DESKTOP_ENVIRONMENT=xfce DESKTOP_ENVIRONMENT_CONFIG_NAME=config_base DESKTOP_APPGROUPS_SELECTED="browsers" COMPRESS_OUTPUTIMAGE=sha,gpg,img `

to compile with no DE, but using a terminal (like server)

`sudo ./compile.sh BOARD=aw-h6-tv BRANCH=current RELEASE=bullseye BUILD_MINIMAL=no BUILD_DESKTOP=no KERNEL_ONLY=no KERNEL_CONFIGURE=no COMPRESS_OUTPUTIMAGE=sha,gpg,img `

Or choose options manually

`sudo ./compile.sh`

Select:
* Full OS Image for flashing
* Do not change the kernel configuration
* Show CSC/WIP/EOS/TVB
* I understand and agree
* aw-h6-tv
* Choose Kernel: current

  With "edge" WiFi will not work.
* Choose "bullseye" ("jammy" is not yet tested)
  Choose:
* "image with console interface" for terminale environment (use less ram/cpu)
* "image with desktop environment" for DE (desktop environment).
* XFCE (tested)
* "base configuration"
* Select the Software you want, but you can add them later.
* OK

Disable Armbian firmware updates to prevent Linux kernels that doesn't support Ethernet and Wifi hardware.

`sudo armbian-config`

Select "System", "Freeze", "Freeze".

Now you can do:

`sudo apt update && sudo apt upgrade`


**Hardware used to compile**

[Ubuntu Jammy 22.04](https://www.ubuntu-it.org/download) in Virtualbox (Windows 10)


To clean the space on the VM 

`rm -rf ~/.local/share/Trash`


***

# Armbian images for other SOCs

https://github.com/armbian/build

## Amlogic S9xxx (a311d, s922x, s905x3, s905x2, s912, s905d, s905x, s905w, s905, etc.)

https://github.com/ophub/amlogic-s9xxx-armbian

https://users.armbian.com/balbes150/

## Armbian Tanix-tx6 (compatible for T95 Max - Soc Allwinner H6)

### Inovato

https://www.inovato.net/Armbian/

https://www.inovato.com/article/building-armbian

### smlinux
https://github.com/smlinux/armbian-tanix-tx6/releases

`git clone https://github.com/smlinux/armbian-tanix-tx6.git -b tx6`

### awawa

https://github.com/awawa-dev/build/releases

`git clone https://github.com/awawa-dev/build.git -b tanix`

### Others

https://forum.armbian.com/topic/16600-t95-allwinner-h616-armbian/

https://mega.nz/folder/j9QSDQSQ#6WpasOlbZYIInfw6yo4phQ

https://disk.yandex.ru/d/NdhF0c0iM0TnzQ?w=1

https://disk.yandex.ru/d/0a41swJcEAZ0SQ?w=1


## Armbian [upgrade from buster to bullseye](https://forum.armbian.com/topic/19237-armbian-upgrade-from-buster-to-bullseye/)