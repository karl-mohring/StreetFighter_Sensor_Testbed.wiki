<!-- TOC depthFrom:1 depthTo:6 withLinks:1 updateOnSave:1 orderedList:0 -->

- [Setting up the Software](#setting-up-the-software)
- [Arduino Code](#arduino-code)
	- [Using PlatformIO to build the code](#using-platformio-to-build-the-code)
	- [Using Arduino IDE to build the code](#using-arduino-ide-to-build-the-code)
- [Arduino Yun only - Python Code](#arduino-yun-only-python-code)
	- [Accessing the Yun-Arduino bridge](#accessing-the-yun-arduino-bridge)
	- [Data collection script](#data-collection-script)
	- [Yun Trick - Remote code uploading](#yun-trick-remote-code-uploading)

<!-- /TOC -->

# Setting up the Software

If you're using a full-function device, you'll be running to 'layers' of code: the low-level Arduino code to interface with the sensors, and a high-level Python script on the Yun to collect, process, and store the collected data.

# Arduino Code
The Arduino script used in this project uses [PlatformIO](http://platformio.org/), which provides automatic library fetching and cross-compiling for a bunch of different systems. If you're not satisfied by the stock Arduino IDE, I strongly suggest you give PlatformIO a try. The Atom integration is quite stable and easy to work with.

## Using PlatformIO to build the code

[![PlatformIO](images/platformio-logo.17fdc3bc.png)](http://platformio.org/)

Most of the hard work is done already.

1. Open your project folder in Atom or whatever IDE you choose to use with PlatformIO.

2. Initialise the project, which involves choosing your target platforms. Choose either `Arduino Yun` or `Arduino Leonardo`. Both use the same microcontroller (ATmega32u4), so it really doesn't matter. **This step may take a while if you have not initialised an Arduino project before, as PlatformIO will need to download the build tools for Arduino.**

3. Open the `platformio.ini` file and hit the `build` button to start compiling the code. PlatformIO will grab the necessary libraries automatically.

4. If the build fails from a 'File in use', 'File exists' or 'Access denied' error, try building again. These errors are usually transient and usually go away after another build attempt.

5. Now you should be able to find your built files in the .pioenvs/yun directory. You can upload your HEX file manually using the Yun trick listed below, or upload your code the normal way using the USB interface.

## Using Arduino IDE to build the code

[![Arduino](images/Arduino_Logo.svg.png)](https://www.arduino.cc/en/Main/Software)

The Arduino IDE is fine for building and uploading the code, but you'll need to grab the libraries yourself, which you can do using their inbuilt library manager.

1. Copy the libraries in the project's `lib` folder and paste them in your user library folder.

2.  In addition to those libraries, you'll need to find the following in the integrated library manager:
    - XBee
    - EmonLib
    - OneWire
    - DallasTemperature
    - JSON

3. Build and upload as per usual

---
# Arduino Yun only - Python Code
## Accessing the Yun-Arduino bridge

Normally, the high-level Linux half of the Yun communicates to the low-level Arduino half using the `Bridge` library. The problem with this bridge connection is that it's really slow for some reason, probably due to the amount of sanitisation it performs on the text.

If you want to use the Yun to process and store your sensor data, you'll want to disable the default serial system so you can implement your own.

You'll find everything you need to create your own Yun-Arduino serial bridge in my [YunSerial repo](https://github.com/Leenix/YunSerial).

Download the repository directly to the Yun by entering the following in the Yun's SSH terminal:

```
git clone git://github.com/Leenix/YunSerial.git
```
Instructions can be found in `README.md`

## Data collection script
Finally, you'll need the actual script that listens to the Yun-Arduino serial bridge and records the data to a file.

You can find the script in my [Traffic Sink repository](https://github.com/Leenix/TrafficSink).

Same deal as before; download the repo using:
```
git clone git://github.com/Leenix/TrafficSink.git
```
If you follow the instructions included in `README.md`, the script will listen to the data and generate a new log file every day.

**The Yun has very limited disk space, so make sure you download and run the script on a microSD card.**

## Yun Trick - Remote code uploading
The Arduino Yun can use a few different approaches to upload Arduino code to the ATmega32u4, mostly through the standard IDE. I've had varying success with the IDE uploader, and the Yun web-upload option has never worked for me.

An alternative is to transfer the built HEX file to the Yun using SCP file transfer, log into the Yun's console using SSH, then input the following commands:

```
merge-with-bootloader.lua firmware_name.hex
/bin/usr/run-avrdude firmware_name.hex
```

The first step will prepend your code with the Arduino bootloader, which will allow your ATmega32u4 to be programmed through USB. Only do this step once per file, as it increases the file size of the code.

The second step will write and verify your code to the ATmega32u4.
