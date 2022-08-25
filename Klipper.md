# Armbian with Klipper on Allwinner Android TVBOX T95 max / Tanix TX6

https://www.amazon.it/gp/product/B07PK8B4SH

## Image of Armbian with Klipper by Giuseppe Di Resta

https://klippertv.altervista.org

### Ready2Go klippertv

https://gofile.io/d/apOP6X

Others
https://disk.yandex.ru/d/NdhF0c0iM0TnzQ/ArmbianTV/20211203?w=1
https://github.com/awawa-dev/build/releases/tag/v2022.03.08
https://forum.armbian.com/topic/16600-t95-allwinner-h616-armbian/



# Klipper-for-TwoTrees-Sapphire-Plus-SP5

Klipper printer-twotrees-sapphire-plus-sp-5-v1-2020.cfg
https://github.com/Klipper3d/klipper/blob/master/config/printer-twotrees-sapphire-plus-sp-5-v1-2020.cfg

Generic

https://github.com/Klipper3d/klipper/blob/master/config/generic-mks-robin-nano-v1.cfg


## Installing Klipper on Sapphire Plus (SP-5)

https://3dprintbeginner.com/how-to-install-klipper-on-sapphire-plus/

https://makerme.blog/posts/installing-klipper-on-sapphire-plus/


# RP2040-Zero as secondary mcu 
(TVbox + printer board like Robin Nano + Raspberry Pico clone)
 to find correct usb serial XXXXXXXXXXXX, type in terminal: ls /dev/serial/by-id/*)

    [mcu RP2040]
      serial: /dev/serial/by-id/usb-Klipper_rp2040_XXXXXXXXXXXX-if00 
      baud: 115200  # Default value, otherwise choose 250000
      restart_method: command

## Neopixel RP2040-Zero

    [neopixel pico_led]
      pin: RP2040:gpio16
      chain_count:   1 #how many led
      color_order: RGB
      initial_RED: 0.0
      initial_BLUE: 0.0
      initial_GREEN: 0.0


### Klipper NeoPixel Templates
https://github.com/digitalninja-ro/klipper-neopixel


## ADXL345 Accelerometer 3 Axis for Input Shaping

Command in Klipper: 
    ACCELEROMETER_QUERY

(only on the first time you will got an error)

    [adxl345]
      spi_bus: spi0a
      cs_pin: RP2040:gpio1
      axes_map: x,z,y #use for affluenza mounted with inverted axis

    [resonance_tester]
      accel_chip: adxl345
      probe_points:
      155, 155, 20  # an example

https://www.klipper3d.org/Measuring_Resonances.html

https://klipper.discourse.group/t/raspberry-pi-pico-adxl345-portable-resonance-measurement/1757

https://www.klipper3d.org/RPi_microcontroller.html


![adxl345](https://dub01pap001files.storage.live.com/y4mROOQ76YzddvTdy7JJO3vwqh1z2vBvetVXSAs3LEn1r8_AjMRYcA4ukToiXo-IPlL0wXIut02zD8kvOOeOaAV0pY4CuaS5PjvUV_ggUGe4bOf749XkgPkidgktkRr8amBn6l0EkBN1c49hSo3a1n3DieD4yPnjbgz5KpB_ZVMJu2NorWaNqlQyFTicuC6VvWY?width=1024&height=550&cropmode=none)
