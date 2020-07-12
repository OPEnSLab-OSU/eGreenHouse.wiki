# Table of Contents
- [Hardware Setup for Sensor Package](#Hardware-Setup-for-Sensor-Package)
   - [Before You Start the Hardware](#Before-You-Start-the-Hardware)
   - [Hardware Setup](#Hardware-Setup)
      - [M0 Feather Board and Ethernet FeatherWing Setup](#M0-Feather-Board-and-Ethernet-FeatherWing-Setup)
- [Software Setup](#Software-Setup)
   - [Before You Start the Software](#Before-You-Start-the-Software)
   - [Software Setup for Hub_Transmit](#Software-Setup-for-Hub_Transmit)
   - [Software Setup for Hub_Receive](#Software-Setup-for-Hub_Receive)
   - [Software Setup for GUI](#Software-Setup-for-GUI)

# Hardware Setup for Sensor Package
***
## Before You Start the Hardware
***
Before you start doing the setup for the eGreenHouse Sensor Package hardware setup, you need to get the right sensors and hardware to follow the order: 

- 2 of M0 Feather Board with LoRa Radio <img src = "https://cdn-shop.adafruit.com/970x728/3178-07.jpg" alt = "M0 Feather Board with LoRa Radio" height = "200" width = "200"></a>
- Ethernet FeatherWing <a href="https://ibb.co/rbzwvm3"><img src="https://i.ibb.co/28Ck5yS/3201-00.jpg" alt="3201-00" border="0" height = "200" width = "200"></a>
- 2 of Antenna with uFL to RP-SMA antenna adapter cable <a href="https://ibb.co/V9gwvrC"><img src="https://i.ibb.co/MScBRW1/3340-00.jpg" alt="uFL to RP-SMA antenna adapter cable" border="0" height = "200" width = "200"></a>
- 2 of uFL SMT Antenna Connector <a href="https://ibb.co/JrhY4cZ"><img src="https://i.ibb.co/6DdKxyQ/1661-00.jpg" alt="uFL antenna adapter" border="0" height = "200" width = "200"></a>
- 3 of Stacking Header Pins for M0 Feather Board <a href="https://ibb.co/7jHXpm6"><img src="https://i.ibb.co/Xj9b5Rv/2830-00.jpg" alt="2830-00" border="0" height = "200" width = "200"></a>
- 2 of Micro USB Cable <img src = "https://images-na.ssl-images-amazon.com/images/I/71QGa1J%2BegL._AC_SX466_.jpg" alt = "Micro USB Cable" width = "100" height = "100"></a>
- Ethernet Cable <a href="https://imgbb.com/"><img src="https://i.ibb.co/bb07wh2/81-Qer-Fq-Lub-L-AC-UY218.jpg" alt="81-Qer-Fq-Lub-L-AC-UY218" border="0" height = "200" width = "200"></a>
- Soldering Kit 

If you don't have these sensors, cables, or pins, then check out these websites to purchase them. 
- [Adafruit for M0 Feather Board with LoRa Radio](https://www.adafruit.com/product/3178)
- [Adafruit for Ethernet FeatherWing](https://www.adafruit.com/product/3201)
- [Adafruit for Antenna with uFL to RP-SMA antenna adapter cable](https://www.adafruit.com/product/3340)
- [Adafruit for uFL SMT Antenna Connector](https://www.adafruit.com/product/1661)
- [Adafruit for Stacking Header Pins for M0 Board](https://www.adafruit.com/product/2830)
- [Micro USB Cable](https://www.amazon.com/Rankie-Micro-Charging-Braided-3-Pack/dp/B01JPDTZXK)
- [Ethernet Cable](https://www.amazon.com/Mediabridge-Ethernet-Cable-Feet-31-399-15X/dp/B00EUHRLF6/)
- [Soldering Kit](https://www.amazon.com/gp/product/B07Q2B4ZY9)

Once you have all of the equipment, we are ready to start setting up the hardware.

## Hardware Setup

***

### M0 Feather Board and Ethernet FeatherWing Setup
***
- You can find the M0 Feather Board setup guide [here](https://learn.adafruit.com/adafruit-feather-m0-radio-with-lora-radio-module/assembly).
- You can find the Ethernet FeatherWing guide [here](https://learn.adafruit.com/adafruit-wiz5500-wiznet-ethernet-featherwing/assembly).
  - Or you can just look at the M0 Feather Board setup guide. There are exactly the same. 

Once you are done soldering the M0 Feather Board, then check out [here](https://learn.adafruit.com/adafruit-feather-m0-radio-with-lora-radio-module/antenna-options#ufl-antenna-2432562-6) to know how to install LoRa.  

Once you are complete with the soldering part, one of the M0 board will be connected to the EthernetWing while the other one will be by itself. The one that is connected with the EthernetWing will be the Hub_Receive and the other one will be called Hub_Transmit.

## Software Setup
***

### Before You Start the Software
***
You need to install Arduino IDE and Loom for both Hub_Transmit and Hub_Receive. Click [here](https://github.com/OPEnSLab-OSU/Loom/wiki/Arduino-and-Loom-Quick-Setup) to set up both Arduino and Loom. Please follow the guideline for it. 

- You can check out [here](https://github.com/OPEnSLab-OSU/Loom/wiki) to learn more about Loom itself. 

You also need to install Processing that can be found [here](https://processing.org/download/).


### Software Setup for Hub_Transmit
***
Almost ready. Give me time until July 14th
### Software Setup for Hub_Receive
***
Almost Ready, Give me time until July 14th

### Software Setup for GUI
***

1. Connect the Hub_Transmit board. 
   - As the name says, the Hub_Transmit will receive User input from the GUI and send data to the HyperRail. 
2. Make sure what is the COM port number is. 
   - You can check by going Arduino -> Tools -> Port. There should only be one port number. In this case, it will be COM7. 
    <a href="https://ibb.co/hVCxZMF"><img src="https://i.ibb.co/3ck5Msm/Capture.png" alt="COM" border="0"></a>
3. Open eGreenhouse.pde, not Timer.pde
   - This file should be located to GUI -> eGreenhouse.
   - It will ask you what application should be open as, then select the Processing application that you downloaded.
4. Go to Sketch->Import Library->Add Library, then type ControlP5 and Arduino.cc and download both libraries.
<a href="https://imgbb.com/"><img src="https://i.ibb.co/LJW65Cb/Capture.png" alt="Capture" border="0"></a>
<a href="https://ibb.co/mRXdjzz"><img src="https://i.ibb.co/NFmfvYY/Capture.png" alt="Capture" border="0"></a>
<a href="https://ibb.co/brNnTw6"><img src="https://i.ibb.co/GVCjyYd/Capture.png" alt="Capture" border="0"></a>

5. Change the COM port value. 
   - You can find this in line 38 as it shown below. 
<a href="https://imgbb.com/"><img src="https://i.ibb.co/ZNYKnpX/Capture.png" alt="Capture" border="0"></a>

6. Once you change it, then click the green arrow button on the top left. Then you opened the GUI. 
   - In the GUI, you can only input integers.