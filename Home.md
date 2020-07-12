
## Table of Contents
- [Introduction](#introduction)
- [Objectives](#objectives)
- [Features](#features)
- [Setup for eGreenhouse](#setup-for-eGreenhouse)
  - [Setup for eGreenhouse Sensor Package](#setup-for-Sensor-Package)
  - [Setup for HyperRail](#setup-for-hyperrail)
  - [Setup for Hub](#setup-for-Hub)

## Introduction
Oregon State University’s Nursery Research and Extension and the Openly Published Environmental Sensing (OPEnS) Lab, have developed the ‘HyperRail’ a combined gantry and sensor, imaging, phenotyping package.  A modular smart greenhouse in-a-box system that can potentially be configured for a wide variety of sensing, phenotyping, and automation purposes. The 3D HyperRail moves in three directions moving over a one-meter rail on the x-axis continuously, two-meter on the y-axis, and one-meter on the z-axis, with the sensor package attached on the z-axis in a water-resistant container. This device can be programmed to visit a suite of locations to gather information from the on-board sensor package. 

## Objectives
- Carry a sensor package to any desired coordinate location in all three axes.
- Carry a sensor package continuously throughout the frame.
- Adjustable length in all axis.
- Adjustable framing capability. 

## Features
- The Sensor package
  - Adafruit Feather M0 LoRa + Adalogger + RTC.
  - K30 CO2 sensor.
  - TSL2591 luminosity sensor.
  - SHT31-D temperature + relative humidity sensor.

- The HyperRail  
  - Adafruit Feather M0 LoRa + nRF shield. 
You can check out the [HyperRail](https://github.com/OPEnSLab-OSU/HyperRail) or the Setup for HyperRail Page.

- The Ethernet hub 
  - Adafruit Feather LoRa + Adafruit Ethernet Feather Wing (Hub_Receive)
  - Adafruit Feather LoRa (Hub_Transmit)

## Setup for eGreenhouse
***
The general layout for the eGreenhouse system will be looking like the following.
![Layout of eGreenhouse](https://github.com/OPEnSLab-OSU/eGreenHouse/blob/fullyLoom/Layout%20for%20eGreenhouse%20System.png)

GUI, Hub_Transmit, and Hub_Receive will be explained in Setup Guide for Hub. 

The HyperRail will follow the HyperRail Guide. 

The eGreenhouse sensor package will be explained in the Sensor Package. 

### Setup for Sensor Package
[Sensor Package Setup](https://github.com/OPEnSLab-OSU/eGreenHouse/wiki/Set-up-Guide-for-Sensor-Package)

### Setup for HyperRail
[HyperRail Setup](https://github.com/OPEnSLab-OSU/eGreenHouse/wiki/Set-up-Guide-for-HyperRail)

### Setup for Hub
[Hub Setup](https://github.com/OPEnSLab-OSU/eGreenHouse/wiki/Set-up-Guide-for-Hub)