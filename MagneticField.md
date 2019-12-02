# MAgnetic Field Sensor

This sensor will measure the MAgenetic changes using 3 orthogonal magnetic [FCL100](https://stefan-mayer.com/images/datasheets/Data-sheet_FLC-100.pdf) sensor

## Hardware required per Microscope

* 3 x FCL100 sensors
* 3 x MCP 3424 analog digital converters


## Software Required

* To be determined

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
## MCP3424

The on-board 2.048V reference voltage enables an
input range of ± 2.048V differentially (full-scale
range = 4.096V/PGA).

The devices operate from a single 2.7V to 5.5V power
supply and have a two-wire I2C compatible serial interface for a standard (100 kHz), fast (400 kHz), or
high-speed (3.4 MHz) mode.

The I2C address bits for the MCP3423 and MCP3424
are selected by using two external I2C address selection pins (Adr0 and Adr1). The user can configure the
device to one of eight available addresses by connecting these two address selection pins to VDD, VSS or
float. 

## Programing
[** Describe here how to access FLC100]
[** add reference]

Script that access the sensors: [xxxx](https://github.com/rmarabini/ElectronMicroscopeMonitor/yyyy.py)

## References

* https://stefan-mayer.com/images/datasheets/Data-sheet_FLC-100.pdf
* http://ww1.microchip.com/downloads/en/devicedoc/22088b.pdf
