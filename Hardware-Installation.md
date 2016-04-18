<!-- TOC depthFrom:1 depthTo:6 withLinks:1 updateOnSave:1 orderedList:0 -->

- [Setting up the hardware](#setting-up-the-hardware)
- [Shopping list](#shopping-list)
	- [Hardware platform](#hardware-platform)
		- [Full-function device](#full-function-device)
		- [Reduced-function device](#reduced-function-device)
	- [Long-range Transceiver](#long-range-transceiver)
	- [Sensors](#sensors)
- [PCB - Printed Circuit Board](#pcb-printed-circuit-board)
	- [PCB Components](#pcb-components)
	- [Edit the PCB files](#edit-the-pcb-files)
- [Mounting](#mounting)
	- [Printing the models on your own printer](#printing-the-models-on-your-own-printer)
	- [Using a printing service (Shapeways)](#using-a-printing-service-shapeways)
	- [Editing the files](#editing-the-files)
- [[Now you just need to set up the Yun](Software-Installation)](#now-you-just-need-to-set-up-the-yunsoftware-installation)

<!-- /TOC -->

# Setting up the hardware

Street fighter has a lot of different components that need to be set up before you can start raking in the data. In particular, you'll need the sensors to actually grab the data, a circuit board to wire your sensors to, and finally a mounting bracket so your sensors have somewhere to sit.

# Shopping list
---
## Hardware platform
### Full-function device
The hardware platform for the Streetfighter was designed to be flexible on the Arduino platform.

Full-function devices use the Arduino Yun platform (or nearest alternative) to give a few extra features, including:
- WiFi scanning/hotspot
- SD card logging
- Python data processing and error checking

![Arduino Yun](images/yun.jpg)

Model|Price|Link
---|---|---
Arduino Yun|$75|https://www.sparkfun.com/products/12053
**OR** Seeeduino Cloud|$50|http://www.seeedstudio.com/depot/Seeeduino-Cloud-Arduino-Yun-compatible-openWRT-controller-p-2123.html

### Reduced-function device
Reduced-function devices just read the sensors and pass the data along without any processing or doing anything fancy. The lower amount of processing does not need an expensive platform, and can happily run on an Arduino Leonardo.

![Arduino Leonardo](images/leo.jpg)

Model|Price|Link
---|---|---
Arduino Leonardo|$6|http://www.ebay.com.au/itm/Original-Leonardo-R3-Pro-ATmega32U4-Micro-USB-Arduino-Compatible-Without-Cable-/201370958490?hash=item2ee2a4fa9a:g:0J4AAOSwyQtV5Xsh

___
## Long-range Transceiver

The StreetFighter can fit any radio with the XBee socket using the UART pins.
This socket gives some freedom in which technologies you can use. So far, all long-range transmissions are intended to be picked up by a fixed base station, though mesh networking is possible.

![XBee Zigbee Mesh](images/xbee.jpg)

Type|Model|Price|Link
---|---|---|---
ZigBee Mesh|XBee Pro S2B|$41| https://www.sparkfun.com/products/10421
<s>loraWAN*|<s>LoRaWAN 868|<s>$66|<s>https://www.cooking-hacks.com/lorawan-module-for-arduino-raspberry-pi-868-mhz-xbee-socket
WiFi|Xbee Wifi|$44|https://www.sparkfun.com/products/12571
Bluetooth|RN-41|$30|https://www.sparkfun.com/products/11600

\* Some loraWAN devices need SPI, which is not yet compatible with the StreetFighter shield
___
## Sensors
Here's a complete list of the sensors used in our sensor platform.

Type|Model|Price|Link
---|---|---|---
Temperature|DS18B20|$10|https://www.sparkfun.com/products/11050
Humidity|HIH-4030|$17|https://www.sparkfun.com/products/9569
Illuminance|BH1750FVI|$13|http://www.dfrobot.com/index.php?route=product/product&product_id=531
Noise|Freetronics MIC|$10| http://www.freetronics.com.au/products/microphone-sound-input-module
IR Temperature / Case Temperature|MLX90614-ACF|$27|http://www.digikey.com.au/product-search/en?mpart=MLX90614ESF-ACF-000-TU&v=413
  |   |   |
PIR Motion|HC-SR501|$2-6|http://www.ebay.com.au/itm/10pcs-New-HC-SR501-IR-Pyroelectric-Infrared-PIR-Motion-Sensor-Detector-Module-/321432207186?_trksid=p2141725.m3641.l6368
Sonar|Maxbotix MB7066|$115|http://www.maxbotix.com/Ultrasonic_Sensors/MB7066.htm
Lidar|<s>LidarLite|<s>$120|No longer available
|   |   |
Power consumption|30A Current Clamp|$10|https://www.sparkfun.com/products/11005
Real-time clock|DS1307|$15|https://www.sparkfun.com/products/12708

---
# PCB - Printed Circuit Board

The StreetFighter shields were made using ITEAD's PCB fabrication service.
ITEAD offers 10 circuit boards for $20 [on their online store.](https://www.itead.cc/open-pcb/pcb-prototyping/2layer-green-pcb-10cm-x-10cm-max.html)

Our shields were made with the following options:

Option|Value
---|---
Board size| 10cm x 10cm
PCB thickness|1.6mm
Surface finish|HASL
E-test|100%
Copper thickness|1oz

The PCB files can be opened in EAGLE.
ITEAD provide instructions on how to generate and upload the files needed to fabricate the circuit boards.

![Streetfighter shield](images/Streetfighter_shield.jpg)

## PCB Components

Component|Package|Quantity
---|---|---
2K2 Ohm Resistor|1206 SMD|1
4K7 Ohm Resistor|1206 SMD|3
10K Ohm Resistor|1206 SMD|6
15K Ohm Resistor|1206 SMD|1
75K Ohm Resistor|1206 SMD|3
10uF Capacitor|1206 SMD|5
BSS138 Transistor|SOT23|3
FQP30N06L MOSFET|TO220V|1
MCP6231RT OpAmp|SOT-5|1
3.5mm Jack|Sparkfun Audio Jack|1
Breakaway headers| 0.1" x 40-pin|1

## Edit the PCB files
All schematic and board design used [CadSoft's EAGLE program](http://www.cadsoftusa.com/download-eagle/), which is free for non-commercial use.

![Eagle](images/eagle.jpg)

There are two types of files:
- `SCH` - Schematic files
	- These files contain the logical layout for the components
	- Electrical connections and circuit diagrams are shown here
	- Useful reference when constructing the boards


- `BRD` - Board layout files
	- Show the physical layout of the components on the board

Almost all of the components used for the shield come from the [Sparkfun Eagle Libraries](https://github.com/sparkfun/SparkFun-Eagle-Libraries).


---
# Mounting

Finally, 3D-printed mounts are used to secure the sensors to the street light luminaire. You can find them in the CAD folder. There are two types of files:
- `SKP` - The editable model files
    - All 3D models were created in SketchUp, which is a free download from [their website](www.sketchup.com)
- `STL` - Exported printable files
    - **ST**ereo-**L**ithography files are the standard format for 3D printing / 3D milling / 3D stuff in general

![3D-printed luminaire mounts and enclosures](images/printed_components.jpg)

There are 5 components available for printing:
- Enviro-sensor mounting plate
- Traffic sensor mounting plate
- Stevenson screen for humidity sensor
- `Optional` Yun/Arduino enclosure
- `Optional` Power transformer enclosure


Now you just need to drag those files out into real-world objects that you can use. There are a few ways to do that.

## Printing the models on your own printer
If you're lucky and/or brave enough to have your own 3D printer, you can slice and print the STL files on your own.

There aren't very many tricky parts to the print, so most configurations will be fine. Here's what we used:

Option | Value
---|---
Layer height|0.28mm
Infill density|60%
Material|PLA

## Using a printing service (Shapeways)
[![Shapeways](images/sw-logo-color.png)](http://www.shapeways.com/create)

[Shapeways](http://www.shapeways.com/create) are a 3D printing service that allows you to upload 3D models and order prints.

Upload the STL files to their site using their ever-changing instructions and order away.

Their `Strong and Flexible` (nylon) plastic or `Acrylic` should be a suitable material choice. You can also get prints in metals, including Sterling Silver (if you really want).

## Editing the files

The file, `Luminaire mounting plates.SKP` contains all the 3D models in a single file.

You can edit models to suit your own purposes, but keep in mind you'll need to download the `Sketchup STL` extension from SketchUp's internal Extension Warehouse to export the updated STL files.

![Sketchup Extension Warehouse](images/Sketchup_stl.jpg)

# [Now you just need to set up the Yun](Software-Installation)
