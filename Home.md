# Electron Microscope Monitor

This project will create a monitor system for an electron microscope

It will meassure:

* [Temperature](Temperature)
* Magnetic Field
* Vibrations

## General Design

A raspberry pi ([raspian](https://itsfoss.com/tutorial-how-to-install-raspberry-pi-os-raspbian-wheezy/)) collects the data and sends it to a [influxdb](https://www.influxdata.com) database. Information is displayed using [grafana](https://grafana.com). 

We will use python3 as programing language with different extra modules. Linux crontab will query each one of the probes and report to the influxdb database. No queue system has been implemented so if the influxdb host is not available the data is lost. (If data lost is a problem for you a queue system may be implemented using redis and RQ, there are many options here)

Software and Hardware required are listed for each probe


