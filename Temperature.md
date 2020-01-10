# Temperature Sensor

This sensor will measure the temperature at multiple points using DS18B20 sensors

## Hardware required per Microscope

* n x DS18B20 sensors (the waterproof version) (1.3 euros each)
* 10k Ohm resister (a few cents of euro)
* Jumper cables with Dupont connectors on the end (a few cents)

We use the waterproof version because two of the probes measure the temperature of the IN and OUT cooling water

## Basic Features (https://datasheets.maximintegrated.com/en/ds/DS18B20.pdf):

 * Unique 1-Wire Interface Requires Only One Port Pin for Communication
 * Each Device has a Unique 64-Bit Serial Code Stored in an On-Board ROM
 * Requires No External Components
 * Can Be Powered from Data Line; Power Supply Range is 3.0V to 5.5V
 * Measures Temperatures from -55°C to +125°C (-67°F to +257°F)
 * ±0.5°C Accuracy from -10°C to +85°C

## Software Required

* No extra Software required

## The DS18B20 Sensor
Temperature range is between -55C to 125C and they are accurate to +/- 0.5C between -10C and +85C.
 
It is called a ‘1-Wire’ device as it can operate over a single wire bus
thanks to each sensor having a unique 64-bit serial code. 

```
Wiring
DS18B20          RPi
-------          ---
VDD (red)        3V
GND (black)      GND
DQ (yellow, rey in figure)      GPIO4  -- 10k -- 3.3v
```

![wiring](http://www.reuk.co.uk/wordpress/wp-content/uploads/2013/06/raspberry-pi-ds18b20-connections.jpg)

The w1-gpio-overlay defaults to using GPIO_4 for the data pin. 
Each time you connect a sensor a file should appear at /sys/bus/w1/devices, open it and read the temperature, units are 1000xcelsius.

## Programing

Script that access the sensors: [env_log_influxdb.py](https://github.com/rmarabini/ElectronMicroscopeMonitor/blob/master/rpiWebServer/env_log_influxdb.py)

## References

* http://www.reuk.co.uk/wordpress/raspberry-pi/ds18b20-temperature-sensor-with-raspberry-pi/
