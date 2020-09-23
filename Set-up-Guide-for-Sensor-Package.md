# Table of Contents
- [Hardware Setup for Sensor Package](#Hardware-Setup-for-Sensor-Package)
   - [Before You Start the Hardware](#Before-You-Start-the-Hardware)
   - [Hardware Setup](#Hardware-Setup)
      - [M0 Feather Board and M0 Adalogger Setup](#M0-Feather-Board-and-M0-Adalogger-Setup)
      - [K30 Sensor Setup](#K30-Sensor-Setup)
      - [TSL2591 and SHT31-D Sensor Setup](#TSL2591-and-SHT31-D-Sensor-Setup)
- [Software Setup for Sensor Package](#Software-Setup-for-Sensor-Package)
   - [Before You Start the Software](#Before-You-Start-the-Software)
   - [Software Setup](#Software-Setup)

# Hardware Setup for Sensor Package
***
## Before You Start the Hardware
***
Before you start doing the setup for the eGreenHouse Sensor Package hardware setup, you need to get the right sensors and hardware to follow the order: 

- Jump Wires (at least 16 female to male version)  <img src = "https://sharvielectronics.com/wp-content/uploads/2020/02/Jumper-Wire-%E2%80%93-Male-to-Female-Connector-1.jpg" alt = "Female to Male" width = "200" height = "200"></a>
- K30 CO2 Sensor <img src = "https://cdn.shopify.com/s/files/1/0019/5952/products/K-30-CO2-Sensor_354x.jpg?v=1530214985" alt = "K30 Sensor" height = "200" width = "200"></a>
- TSL2591 Lux Sensor <img src = "https://cdn-shop.adafruit.com/970x728/1980-01.jpg" alt = "TSL2591 Sensor" width = "200" height = "200"></a>
- SHT31-D Humanity and Temperature Sensor <img src = "https://cdn-shop.adafruit.com/970x728/2857-04.jpg" alt = "SHT031-D Sensor" width = "200" height = "200"></a>
- M0 Feather Board with LoRa Radio <img src = "https://cdn-shop.adafruit.com/970x728/3178-07.jpg" alt = "M0 Feather Board with LoRa Radio" height = "200" width = "200"></a>
- Antenna with uFL to RP-SMA antenna adapter cable <a href="https://ibb.co/V9gwvrC"><img src="https://i.ibb.co/MScBRW1/3340-00.jpg" alt="uFL to RP-SMA antenna adapter cable" border="0" height = "200" width = "200"></a>
- uFL SMT Antenna Connector <a href="https://ibb.co/JrhY4cZ"><img src="https://i.ibb.co/6DdKxyQ/1661-00.jpg" alt="uFL antenna adapter" border="0" height = "200" width = "200"></a>
- Stacking Header Pins for M0 Feather Board <a href="https://ibb.co/7jHXpm6"><img src="https://i.ibb.co/Xj9b5Rv/2830-00.jpg" alt="2830-00" border="0" height = "200" width = "200"></a>
- Adalogger FeatherWing + RTC + SD <a href="https://ibb.co/g7W3qPM"><img src="https://i.ibb.co/8Bx0vdD/2922-06.jpg" alt="2922-06" border="0" height = "200" width = "200"></a>
- 2 of Male Header Pins for Sensors and M0 Adalogger <img src = "https://cdn-shop.adafruit.com/970x728/3002-00.jpg" alt = "Male Header Pins" height = "200" width = "200"></a>
- Micro USB Cable <img src = "https://images-na.ssl-images-amazon.com/images/I/71QGa1J%2BegL._AC_SX466_.jpg" alt = "Micro USB Cable" width = "100" height = "100"></a>
- Micro SD Card <a href="https://imgbb.com/"><img src="https://i.ibb.co/Jv32nDr/81-Dh-XG9-1-L-AC-UY218.jpg" alt="81-Dh-XG9-1-L-AC-UY218" border="0" height = "100" width = "100"></a>
- Soldering Kit 

If you don't have these sensors, cables, or pins, then check out these websites to purchase them. 
- [Adafruit for M0 Feather Board with LoRa Radio](https://www.adafruit.com/product/3178)
- [Adafruit for Antenna with uFL to RP-SMA antenna adapter cable](https://www.adafruit.com/product/3340)
- [Adafruit for uFL SMT Antenna Connector](https://www.adafruit.com/product/1661)
- [Adafruit for Stacking Header Pins for M0 Board](https://www.adafruit.com/product/2830)
- [Adafruit for Adalogger FeatherWing with RTC and SD](https://www.adafruit.com/product/2922)
- [Adafruit for Male Header Pins for Sensors and Adalogger](https://www.adafruit.com/product/3002)
- [Adafruit for TSL2591](https://www.adafruit.com/product/1980)
- [Adafruit for SHT31-D](https://www.adafruit.com/product/2857)
- [CO2 Meter for K30 CO2 Sensor](https://www.co2meter.com/products/k-30-co2-sensor-module?variant=8463942)
- [Jumper Wires](https://www.amazon.com/Elegoo-EL-CP-004-Multicolored-Breadboard-arduino/dp/B01EV70C78/)
- [Micro USB Cable](https://www.amazon.com/Rankie-Micro-Charging-Braided-3-Pack/dp/B01JPDTZXK)
- [Micro SD Card](https://www.amazon.com/Sandisk-MicroSDHC-Memory-Card-Adapter/dp/B000SMVQK8)
- [Soldering Kit](https://www.amazon.com/gp/product/B07Q2B4ZY9)

Once you have all of the equipment, we are ready to start setting up the hardware.

## Hardware Setup

***

### M0 Feather Board and M0 Adalogger Setup
***
- You can find the M0 Feather Board setup guide [here](https://learn.adafruit.com/adafruit-feather-m0-radio-with-lora-radio-module/assembly).
- You can find the M0 Adalogger FeatherWing with RTC and SD guide [here](https://learn.adafruit.com/adafruit-adalogger-featherwing/assembly).
  - Or you can just look at the M0 Feather Board setup guide. There are exactly the same. 

Once you are done soldering the M0 Feather Board, then check out [here](https://learn.adafruit.com/adafruit-feather-m0-radio-with-lora-radio-module/antenna-options#ufl-antenna-2432562-6) to know how to install LoRa.  


### K30 Sensor Setup
***
<a href="https://imgbb.com/"><img src="https://i.ibb.co/whJD7m6/K30.png" alt="K30" border="0"></a>

In the image above, you will see four black dots on the K30 Sensor Layout. Those are the only four Male Header pins must be soldered. 
Once the Male Header Pins are connected to the sensor, these are the following that needs to be connected to the M0 Board:

- **M0** --> **Sensor**
- **USB** --> **G+**
- **GND** --> **G0**
- **D13** --> **TxD**
- **D11** --> **RxD**

Once that is connected to the board, turn the M0 board on and check if the K30 lights up. The lights will be flashing by every 5 ~ 10 seconds if it is connected. 

For more information about the sensor, check out this link: [K30](http://co2meters.com/Documentation/Datasheets/DS_SE_0118_CM_0024_Revised9%20(1).pdf)

### TSL2591 and SHT31-D Sensor Setup
***
<a href="https://ibb.co/sCWpfpq"><img src="https://i.ibb.co/G9Hf6fR/TSl2591.jpg" alt="TSl2591" border="0"></a><br />
<a href="https://ibb.co/vZqFJKD"><img src="https://i.ibb.co/Gcp6VbF/SHT31-D.jpg" alt="SHT31-D" border="0"></a><br />

Both have the same pin connection between the M0 board and the sensors. The four yellow arrows are the ones that will be connected with the board. 

- **M0** --> **Sensor**
- **3V** --> **VIN**
- **GND** --> **GND**
- **SCL** --> **SCL**
- **SDA** --> **SDA**

To learn more about these sensors, check out these links:[TSL2591](https://learn.adafruit.com/adafruit-tsl2591/wiring-and-test), [SHT31-D](https://learn.adafruit.com/adafruit-sht31-d-temperature-and-humidity-sensor-breakout/wiring-and-test)


# Software Setup for Sensor Package
***
## Before You Start the Software
***
Before you start doing the setup for the eGreenHouse Sensor Package software setup, you need these to continue to finish the setup of the software aspect correctly. 

- Complete setup of eGreenHouse Sensor Package in the Hardwarpart. If you don't have it, please check out the Hardware setup above 
- Micro USB Cable <img src = "https://images-na.ssl-images-amazon.com/images/I/71QGa1J%2BegL._AC_SX466_.jpg" alt = "Micro USB Cable" width = "100" height = "100"></a>
- Internet Access
- Laptop or PC to connect the Hardware to the upload program data into the board

Once you have all of these, then you are ready to start the setup of the software part. 

## Software Setup
***
In order to upload the code into the sensor package, we need to follow these steps.
1. Set up Arduino and Loom: You can check this [page](https://github.com/OPEnSLab-OSU/Loom/wiki/Arduino-and-Loom-Quick-Setup) to set up Arduino and Loom. 
   - To learn about Loom, check out this [GitHub Page of Loom](https://github.com/OPEnSLab-OSU/Loom/wiki)
2. Once all the installation is complete, download the master code from this GitHub page and open the Sensor Package file. 
3. Connect the Sensor Package to the Computer and select upload.
4. Once it says done in red, open Serial Monitor if it is measuring values.
   - **Note**: For the K30 Sensor, it needs a 6 minutes warm-up time to get accurate data value. 
