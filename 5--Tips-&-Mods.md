# TIPS & MODS

##TMC2209 MKS V2.0

https://3dwork.io/en/complete-guide-skr-v1-4-and-tmc2209/#Drivers_TMC2209_MKS_V20


##TMC2209 hardware and Vref Calulation

https://wiki.fysetc.com/Silent2209/


##Motor 17HS4401S datasheet

https://datasheetspdf.com/mobile/1310364/Handson/17HS4401S/1

# Dryer DIY: cheap version

[Filament Bunker video](https://www.youtube.com/watch?v=APSLy4t9weI&t=1308s)

[Filament Bunker V3](https://thangs.com/designer/marsgizmo/3d-model/marsgizmo-FIlament-Bunker-V5-12690) - 
[Cylinder 2 Rev 2 with Lip](https://thangs.com/designer/tirolerben/3d-model/test-23512) - 
[Silica gel in cristalli](https://www.amazon.it/gp/product/B018KPU3MQ) - 
[Wildone Set di contenitori per cereali](https://www.amazon.it/gp/product/B07NP98YKY)

[Cuscinetti a Sfera 608 ZZ](https://www.amazon.it/gp/product/B092MHXCPS) - 
[Igrometro e termometro digitale](https://www.amazon.it/gp/product/B07HNXH8MT)
[Tappo Dry Box](https://www.printables.com/it/model/270978-dry-box-plug)

![](https://media.printables.com/media/prints/270978/images/2412068_47cf1f9a-7c8d-4adb-baad-e0636762d944/thumbs/cover/640x480/jpeg/img_9404.webp)

## Pressure Advance

[>Pressure Linear Advance<](https://ellis3dp.com/Pressure_Linear_Advance_Tool/)


https://www.klipper3d.org/Pressure_Advance.html?h=pressu
pressure_advance = <start> + <measured_height> * <factor>. 

![PA](https://dub01pap001files.storage.live.com/y4mQEhAmXqloU27_h2JjQ5-SrejehCw5p2O41WxibgA-72k9asOUZHOy5wh9yNOAYkMPycks-BCX8NjRfpy4kA9q0MeXns3lM_ZdoF1kTRjNxOjL2_BbEatAMOtuQIoTwUgTTKkrvVqAhh2TSMeZ-5XwJH3t5EFddaCHviieD5slag0bDV1tqIBDxpWvo_RYi3T?width=549&height=800&cropmode=none)

If the object of the testing is different from the one published on the klipper page

follow these instructions:

my object height is 71,8mm, so taller,

and to test with more precision I do

TUNING_TOWER COMMAND=SET_PRESSURE_ADVANCE PARAMETER=ADVANCE START=0 FACTOR=.002

(instead 0.005)

my height at correct pressure advance is 32mm

Klipper says

Start + (Correct Height * factor)

0 + 32mm *0.002 factor = 0.064

but the factor is increased at every layer, not at every millimiter...

I read from Console:

Starting tuning test (start=0.000000 factor=0.002000)

File selected

File opened: Object.gcode 

Size:4485980

**pressure_advance: 0.000400**

**pressure_advance: 0.000720**

[...]

so the difference is

+0,00032 at layer 

**and not 0.002**

(maybe it changes because my object is taller than the one is on klipper test page)

measured_height printed object 71,8mm/359 layers (read on klipper) = 0.2mm layer height 

it's correct as I set in slicer.


The height with the correct pressure advance = 32mm

32mm / 0.2mm = 160° layer

160 * 0,00032 = 0.0512 of pressure advance

otherwise

in console check the last command, in my case:

**pressure_advance: 0.11488**

71.8 : 0.11488 = 32 : X

same result!



## Oldham Coupling by Mellow - [Amazon seller: POLISI3D](https://www.amazon.it/gp/product/B0B17QWTG2)

mount them below the bed support, not above: the weight of the bed must compress them.

![](https://m.media-amazon.com/images/I/61OyRoosdTL._SX466_.jpg)

Pleas norw: you cannot ABORT the TUNING_TOWER
but try to insert during the test
TUNING_TOWER COMMAND=SET_PRESSURE_ADVANCE PARAMETER=ADVANCE START=0 FACTOR=0

## Bearing - Ball - Double Metal - Flanged 

https://www.amazon.it/gp/product/B092QNQ3LK

## Coupler - fixed & rigid to replace the stock ones

https://www.amazon.it/gp/product/B096G1GZH5

![](https://m.media-amazon.com/images/I/613jR17SYxL._SX522_.jpg)

# Other Mods

[Album](https://1drv.ms/u/s!Anu57qtY6GsqocBNp5H_VZmRWxGB5g?e=IRhMDU)


# Filament

### ASA:  

Resistenza alla trazione (MPa)  50

Allungamento a rottura(%)  30

Resistenza alla flessione (MPa)  35

Modulo di flessione (MPa)  4300

Forza d'impatto IZOD (kJ/㎡)  19

### ABS

Resistenza alla trazione (MPa)  43

Allungamento a rottura(%)  22

Resistenza alla flessione (MPa)  66

Modulo di flessione (MPa)  1177

Forza d'impatto IZOD (kJ/㎡)  29

### ABS+

Resistenza alla trazione (MPa)  40

Allungamento a rottura(%)  30

Resistenza alla flessione (MPa)  68

Modulo di flessione (MPa)  1203

Forza d'impatto IZOD (kJ/㎡)  42

### ABS MAX

Resistenza alla trazione (MPa)  45

Allungamento a rottura(%)  30

Resistenza alla flessione (MPa)  58

Modulo di flessione (MPa)  2400

Forza d'impatto IZOD (kJ/㎡)  48

### PA-CF

Resistenza alla trazione (MPa)  140

Allungamento a rottura(%)  10.61

Resistenza alla flessione (MPa)  140

Modulo di flessione (MPa)  4363

Forza d'impatto IZOD (kJ/㎡)  18.67