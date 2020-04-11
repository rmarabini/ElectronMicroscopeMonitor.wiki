# Magnetic Field Sensor

This sensor will measure the MAgenetic changes using 3 orthogonal magnetic [FCL100](https://stefan-mayer.com/images/datasheets/Data-sheet_FLC-100.pdf) sensor

## Hardware required per Microscope

* 3 x FLC100 sensors
* 1 x MCP 3424 analog digital converters


## Software Required

 * bayeosgatewayclient: Python package to read the MCP3424 sensor data using Raspberry Pi GPIO pins. (https://github.com/kleebaum/bayeosraspberrypi)
 * apt-get install python-smbus
 * apt-get install python-scipy
 * apt-get install i2c-tools
 * apt-get install libi2c-dev


## The FCL100 Sensor
The magnetic field sensor FLC 100 is a miniature fluxgate magnetometer with high
resolution for the measurement of weak magnetic fields up to 100 µT. This sensor can
be used in any application where the sensitivity and stability of conventional magnetic
field sensors (Hall or MR sensors) is too low, e. g. for the measurement of the earth’s
magnetic field (for navigation) or if ferrous objects should be detected at larger distance

If sensor is far away from raspberry use 10 core cable (shielded) for conections..
 
The excitation frequencies of several sensors can be synchronized by connecting the SYNC pads to each other 

```
Wiring
FLC100           RPi of MCP3424
-------          ---
5V (red)         RPi-5V
GND (black)      RPi-GND
SYNC (orange)    other syncs in FLC100
OUT- (blue)      MCP3424-CHX-
OUT+ (green)    MCP3424-CHX+

```

The output voltage changes  1 V each 50 µT with a  min/max. ±2,5 V.
Therefore 16854 nT -> 0.33708 Volt. In Spain the earth magnetic field is about 44000 nT (see https://www.ign.es/web/ign/portal/gmt-magneto-san-pablo) 



## MCP3424

The MCP3424 is a four channel low-noise, high accuracy delta-sigma A/D converter with differential inputs and up to 18 bits of resolution. The on-board precision 2.048V reference voltage enables an input range of ±2.048V differentially. The device uses a two-wire I2C™ compatible serial interface and operates from a single power supply ranging from 2.7V to 5.5V.

Since  1mV is 50nT We have the following options:
| LSB resolution (mV) | resolution (nT) | DataRate (SPS)| bits |
|---|---|---|---|
| 1 | 50 | 240 | 12 |
| 0.25 | 12.3 | 60 | 14 |
| 0.0625 | 3.1 | 15 | 16 |
| 0.0156 | 1.56 | 3.75 | 18 |



input range is ± 2.048V differentially (full-scale range = 4.096V/PGA).2.048V  is about 100 microTEslas so we do not need to apply a scale factor to the voltage (that is, do not apply gain). Use Programmable Data Rate Options: 3.75 SPS (18 bits, maximum resolution)


The I2C address bits for the MCP3423 and MCP3424
are selected by using two external I2C address selection pins (Adr0 and Adr1). The user can configure the
device to one of eight available addresses by connecting these two address selection pins to VDD, VSS or
float. 


I2C selecction (https://wiki.dfrobot.com/MCP3424_18-Bit_ADC-4_Channel_with_Programmable_Gain_Amplifier__SKU_DFR0316_):

| Adr0 | Adr1 | I2C Address| 
|---|---|---|
| Low or Float | Low or Float | 0x68
| Low | Float | 0x69
| Low | High | 0x6A
| Float | Low | 0x6B
| High | Low | 0x6C
| High | Float | 0x6D
| High | High | 0x6E
| Float | High | 0x6F

### wiring

| mcp3424 | rpi|
|---|---|
| Vcc | 5 or 3 volt |
| GND | GND  |
| SCL (purple) |  | 
| SDA (green) |  |

## Programing
   
Activate I2C bus: 
  * add the following line to /etc/modules:  i2c-dev
  * uncomment in /boot/config.txt dtparam=i2c_arm=on
  * modprobe i2c-bcm2708
  * modprobe i2c_dev

Script that access the sensors: [xxxx](https://github.com/rmarabini/ElectronMicroscopeMonitor/yyyy.py)


## basic test
 * start grafana in local machine https://localhost:3000/login
 * Connect to carson 
 * cd /home/pi/temp_sensor/rpiWebServer
 * check file sensitive_data.py and constants.py
   * in particular HOST and dictSensors, MIC, RASPB
 * If it works grafana will show new temp data if it does not
   * stop crontab -> crontab -e
   * Run local script and debug: python  magFieldEachSec.py


## References

* https://stefan-mayer.com/images/datasheets/Data-sheet_FLC-100.pdf
* http://ww1.microchip.com/downloads/en/devicedoc/22088b.pdf

