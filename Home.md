# ThinSat Program: Twiggs Space Lab Payload Board Library

![](images/circuit_banner_800.jpg)

## Setup

## Controller Objects

* [[TSLPB]]
* [[NSLbus]]

## Functions

* [[begin]]
* [[readAnalogSensor]]
* [[readDigitalSensor]]
* [[readDigitalSensorRaw]]
* [[sleepUntilClearToSend]]   // NOT IMPLEMENTED
* [[isClearToSend]]
* [[pushDataToNSL]]
* [getMemByte](EEPROM)
* [putMemByte](EEPROM)
* [readMemVar](EEPROM)
* [writeMemVar](EEPROM)

## Variables, Constants, Definitions

[[isMagnetometerOverflow]]


***


# Twiggs Space Lab Payload Board

Basic information about the built in sensors and other components on the TSLPB

## Processors and Storage

* [[Arduino Pro Mini]]
* [[EEPROM]]

## Digital Sensors

* [[Digital Temperature Sensor]]
* [Accelerometer](Inertial-Measurement-Unit)
* [Gyroscope](Inertial-Measurement-Unit)
* [Magnetometer](Inertial-Measurement-Unit)

## Analog Sensors

* [[SFH2430]] Solar Sensor
* [[TSL260-R-LF-ND]] Infra-red Sensor
* [[TMP36GRTZ]] Internal Temperature
* [[TMP36GRTZ]] External Temperature
* [[INA169]] Current Monitor
* [[Voltage Monitor]]

# Example Sketches

* template - Starting point for writing your flight software
* [[VCSFA ThinSat]] - VCSFA's ThinSat flight software.
* EEPROM - Examples and tutorial on using non-volatile memory
* i2c_scanner - Find the I2C addresses of all the connected chips on your TSLPB
* serial_plot - Demonstrates using the library and testing TSLPB sensor output
* simple