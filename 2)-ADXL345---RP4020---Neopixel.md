# Accelerometer 3 Axis for Input Shaping

https://www.klipper3d.org/Measuring_Resonances.html

### Klipper NeoPixel Templates

https://github.com/digitalninja-ro/klipper-neopixel

## Klipper RPi microcontroller - flash firmware

Download Firmware

https://github.com/Travis90x/TwoTrees-Sapphire-Plus-SP5/tree/default/Klipper-Firmware/RP2040_Firmware

https://www.klipper3d.org/RPi_microcontroller.html

https://klipper.discourse.group/t/help-flashing-klipper-to-adafruit-feather-rp2040/3146/4

Check Generic_03H Flash
![RP2040](https://dub01pap001files.storage.live.com/y4mja4bCTWE7XKYPes-TF_nPqy7fmIVRnCpN68vcIO_7m_UUy25Zfq__gb6F60uR3WRSSfyI30FODIHR_5DK2GAu2pOhBqo8G8Ve-zzr5LAVH0on6Fb2A_t7yr-39l988KbelhboCm5v3pO8ZKnsJX1pCA4lq0RvjwkJMjvIOgmbR7bQE34xgP1fe51PG9CCyBq?width=781&height=1452&cropmode=none)

## Raspberry Pi Pico or R2040-Zero as secondary mcu

https://klipper.discourse.group/t/raspberry-pi-pico-adxl345-portable-resonance-measurement/1757





##  ADXL345 with  Robin Nano
![ADXL345_Robin_Nano](https://dub01pap001files.storage.live.com/y4me5RW18GIwK_fcUlf7w3nj4w6YMyhTDQUd6DP1olaTgDhr4POYXx636IYYhGHbak8CHpBY5_Dn_FWNWXboiyP17WVmhjfsN_AX_O1amrQrQMvW7O_NV1VgcRobJkIY-zDPruqq5zr07cvk5YB6Xz6V0cT93ciUPWYEXY3Ms8zbQKO7gTfXNDRqOA_E7hh5vAE?width=1031&height=708&cropmode=none)


###  Scheme by Giuseppe di Resta - klippertv.altervista.org
![ADXL345_Robin_Nano](https://dub01pap001files.storage.live.com/y4m7IK1BJNt1vKKy8NUyUgY2JDpA7482tIFzu7aFM2l6qReDuUjdhjDP-nApw9XFoc9ub_OlT-Epp4Sf9oqNyEabtPqdv2lteD3IFX947QojT8bwA-xvfb2iBzdVtwOfSdwvqWQZjpb6Ur5XaDAjLe93wcdcejz8Mz-PI_eILencPtmI5IO7DWBWK59edyt5C5Q?width=1280&height=895&cropmode=none)

###  ADXL345 pinout
![ADXL345_pinout](https://dub01pap001files.storage.live.com/y4mKxhwHVDSZLjzOQcg5WlnUhuhdurpEAQ6HTXmlfnY9xxaveY89mcY_HXsd2Bqhqn3jMvKN4GiZ0mJW8cHS5uFaO0H3vk9vf4c9uaF_c7d-NQMQF5Qy3ZCw_0cMAI8Kscw01p4HFWRZJnKZ0gYU2VPkLoKZ2yTHXEZfI8lfd5Yzn0GwikAys0azAwTvgvKQgVk?width=1280&height=687&cropmode=none)

![Other_ADXL345_pinout](https://dub01pap001files.storage.live.com/y4mX82kDgkQUm1MNeHPbfa30d2vsjIMKSnGvm91nneUkqDOJtahihaaOCah4XbumA4lQgPbQRmGchS7vSYl1pNf8qbYJTmCNxUHIjswSBxhuRZUtsK3_otco0XGkCo1OKhi513FmT55G10HXnQo9hIqKMM8PSj7L-g7rXPd0x45s4c1rNunWxF2ehNvtvdlrtGr?width=658&height=510&cropmode=none)


###  ADXL345 RP4020
![ADXL345_RP4020](https://dub01pap001files.storage.live.com/y4mbyKgSxpsTJOKh0bNi1_yDFcTyLpyhM2GWWuWQriXEeu4FaKGBUOKrUtDFcNDLtxx3LlkDI2l4MIKxq8miDGla-wMsuOAyZLqq6OLsj2CnK9LhogGMkH0L0SL7lFVwZ2J9I-f4mmpnukfnQUOvUu7P23GJIauCJwKRNR9_lA-kGr8lXM8HSJRnfvdTL-6s1mX?width=599&height=660&cropmode=none)


## Klipperscreen tips

If install Klipperscreen with Kiauh on TVBOX Allwinner H6

delete \etc\X11\xorg.conf.d\50-fbturbo.conf\50-fbturbo.conf

and leave inalterate 01-armbian-defaults.conf


If you want use desktop environment on HDMI and Klipperscreen on Android Smatphone:

`sudo systemctl set-default graphical.target`

otherwise, to use text envirnoment with and Klipperscreen on Android Smatphone:

`sudo systemctl set-default multi-user.target`

otherwise try to uninstall xserver-xorg-video-fbturbo

https://github.com/jordanruthe/KlipperScreen/issues/729

