<!-- TOC depthFrom:1 depthTo:6 withLinks:1 updateOnSave:1 orderedList:0 -->

- [Base Package](#base-package)
	- [Arduino Base](#arduino-base)
	- [Long-Range Transceiver](#long-range-transceiver)
	- [Motion Detection](#motion-detection)
	- [Lamp Dimming / Control](#lamp-dimming-control)
	- [`Optional` Power Monitoring](#optional-power-monitoring)
	- [`Optional` Real-Time Clock](#optional-real-time-clock)
- [Smart Profiling / Public Wifi](#smart-profiling-public-wifi)
	- [Arduino Yun](#arduino-yun)
	- [WiFi Access/Profiling](#wifi-accessprofiling)
	- [Bluetooth Profiling](#bluetooth-profiling)
- [Vehicle Counting](#vehicle-counting)
	- [Traffic Counting](#traffic-counting)
	- [Flood Level](#flood-level)
	- [Parking](#parking)
- [Environmental](#environmental)
	- [Temperature](#temperature)
	- [Relative Humidity](#relative-humidity)
	- [Illuminance](#illuminance)
	- [`Optional` Internal Temperature](#optional-internal-temperature)
	- [`Optional` Road Temperature](#optional-road-temperature)

<!-- /TOC -->


# Base Package

![base](images/Arduino.png)

The base package of StreetFighter has everything you need for adaptive lamp dimming and control. Motion detection provides a simple, yet effective way to detect foot and road traffic so your lamps can be dimmed in response to real-world events

|Features
|---
|Arduino base (Yun/Leonardo)
|Long-Range Transceiver
|Motion Detection
|Lamp Dimming / Control
|`Optional` Power Monitoring
|`Optional` Real-Time Clock

## Arduino Base

The Arduino platform handles all the interaction between your sensors and the real world. The Arduino Yun can log any data or events on a microSD card, whereas the Leonardo must have another device connected to the USB port for data collection. The Leonardo model costs significally less than the Yun, and will be fine in most cases where data logging is not needed.

## Long-Range Transceiver
Collected sensor data and events are broadcast using the long-range transceiver. The Streetfighter shield uses an XBee socket, which allows plug-and-play of many different wireless transmission technologies, including: Bluetooth, ZigBee, and WiFi.

Add in a collection point to wireless access your data as it comes in.

## Motion Detection
You'd be surprise how useful a simple motion sensor can be. The PIR motion sensor can detect traffic in a 360° field of view, with an adjustable sensitivity to filter out small movements.

## Lamp Dimming / Control
The Streetfighter is intended for LED lamps, which can be dimmed quickly and easily across their full output range. Combined with the motion sensor, you can use the dimming interface to lower the light output when no one is using the area, and bright the lamp back to full brightness when people are detected. The dimming interface is a standard 0-10VDC linear scale, which requires a 12V reference (available from most LED drivers).

**Important mention - The dimming interface connects to the LED driver and does not directly drive the lamp**

## `Optional` Power Monitoring
The Streetfighter shield also comes with the option to monitor power consumption. A non-invasive AC current clamp is used to calculate the amount of current used by the street light driver and lamp. With the known mains voltage, the current meter can calculate the amount of power used by the lamp under normal or dimmed operation.

The current consumption can also be used to determine if a lamp is operational or faulty, where most public lighting operators usually rely on public complaints to detect faults.

More information about the energy monitoring system used in this project can be found at the [Open Energy Monitor website](https://openenergymonitor.org/emon/).

## `Optional` Real-Time Clock
It's a clock. Clocks are useful. An onboard time reference means you can run a lighting schedule and precisely time when events occur. While useful, the real-time clock is not required on every unit, as time information can be transmitted to the device using the transciever.

---
# Smart Profiling / Public Wifi

![wifi](images/wifi.png)

The smart profiling package listens to broadcasts by smart phones, smart watches, smart cars, smart fridges, smart shoes, and other smart things as a secondary method of providing traffic counts. The WiFi and Bluetooth signatures from these devices can also be fingerprinted to determine what kind of devices are around your sensor platform, which can be used for advertising purposes.

- Lots of iPhones near your platform? Maybe Apple with pay you to put up a billboard.
- Lots of expensive cars around your area? Maybe you should advertise for some insurance.

If scanning for phones doesn't interest you, you can always use your sensor platform as an extended WiFi hotspot.

|Features
|---
|Arduino Yun
|WiFi Access/Profiling
|Bluetooth Profiling

## Arduino Yun
The Wifi module for this feature set is onboard on the Arduino Yun (and not the Leonardo).

## WiFi Access/Profiling
If your Yun has access to a wired Ethernet connection, then that connection can be bridged with the WiFi to give a wireless access point. This feature is useful for public WiFi access.

Without a wired connection, the WiFi access point can scan the surrounding devices to get their hardware IDs. Useful for profiling and counting your foot and vehicle traffic.

## Bluetooth Profiling
Bluetooth profiling operates in the same way, but is much less involved than WiFi scanning and does not require the Arduino Yun platform. Instead, the Bluetooth module sits in the XBee slot of the StreetFighter shield.

**The StreetFighter shield currently has a single XBee slot. Use of the Bluetooth Profiling function will disable long-range transmissions**

---
# Vehicle Counting

![car](http://icons.iconarchive.com/icons/graphicloads/colorful-long-shadow/256/Car-icon.png)

The motion detector does a fine job of letting you know if a road, footpath, or general area is being used, but sometimes you want a more accurate count. The Vehicle Counting package uses more precise sensors to detect traffic over single lanes or narrow areas.

|Features
|---
|Traffic Counting
|Flood Level
|Parking

## Traffic Counting
Precise traffic counting is managed by a Sonar or Lidar. Both technologies work by transmitting sound or light and timing the returned signal to establish the distance between the sensor and the object. When these sensors are mounted in a street light, the sensor usually measures the distance between the sensor and the road. Any objects that pass underneath will cause the measured distance to decrease.

- Lidar will precisely measure a small area on the road and is more suited to detecting vehicles over a single lane of traffic.

- Sonar tends to use a much wider beam an can possibly detect traffic over several lanes.

## Flood Level
Sonar will reflect off the surface of water and can indicate when a road is flooded, and know exactly how much water is on the road.

## Parking
Sonar and Lidar measure the distance from the sensor to an object, so they can tell when a vehicle is parked underneath the platform (unlike the motion sensor).

---
# Environmental

![weather](images/Apps-Weather-icon.png)

There's a lot of information about the world around us that can be plucked right out of the air. A weather station on every road (or every light) let's you know how the world feels outside.

|Features
|---
|Temperature
|Relative Humidity
|Illuminance
|`Optional` Internal Temperature
|`Optional` Road Temperature

## Temperature
Air temperature lets you see the hot spots and cold spots around town. How hot is the city compared to the suburbs at different points in the day?

## Relative Humidity
It's not the temperature that kills you, it's the humidity.

## Illuminance
Find out how much sun you're getting. Aside from tracking clouds and shadow cover during the day, the illuminance sensor can tell if the lamp is turned on by monitoring light reflected off the road.

## `Optional` Internal Temperature
How hot is the lamp getting? Electronics do not like excessively hot or cold environments. Make sure your sensor platform is operating in a healthy range.

## `Optional` Road Temperature
The world's black roads tend to absorb a lot of heat. The contactless thermometer shows how much heat a surface radiates. Useful for seeing the effects of shade on footpaths and guaging the walkability of paths.
