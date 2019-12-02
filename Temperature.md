# Temperature Sensor

This sensor will measure the temperature at multiple points using DS18B20 sensors

## Hardware required per Microscope

* n x DS18B20 sensors (the waterproof version) (1.3 euros each)
* 10k Ohm resister (a few cents of euro)
* Jumper cables with Dupont connectors on the end (a few cents)

We use the waterproof version because two of the probes measure the temperature of the IN and OUT cooling water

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
VDD (red)        GND
GND (black)      GND
DQ (yellow)      GPIO  -- 10k -- 3.3v
```

The w1-gpio-overlay defaults to using GPIO_4 for the data pin. 
Each time you connect a sensor a file should appear at /sys/bus/w1/devices, open it and read the temperature, units are 1000xcelsius.

## Programing

Check the file [env_log_influxdb.py](https://github.com/rmarabini/ElectronMicroscopeMonitor/blob/master/rpiWebServer/env_log_influxdb.py)

## References

* Script that access the sensors:  http://www.reuk.co.uk/wordpress/raspberry-pi/ds18b20-temperature-sensor-with-raspberry-pi/
