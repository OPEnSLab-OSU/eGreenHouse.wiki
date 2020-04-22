## Field Setup for HyperRail




## Software Setup for HyperRail
***
In order to upload the code into the sensor package, we need to follow these steps.
1. Set up Arduino: You can check this [page](https://github.com/OPEnSLab-OSU/Loom/wiki/Arduino-Setup) to set up Arduino. 
2. Set up Loom: You can check this [page](https://github.com/OPEnSLab-OSU/Loom/wiki/Loom-Installation) to set up Loom.
   - To learn about Loom, check out this [GitHub Page of Loom](https://github.com/OPEnSLab-OSU/Loom/wiki)
3. Set up Processing: You will need to download the Processing app to run the GUI. The download link can be found [here](https://processing.org/download/)
4. You will need to install the ControlP5 and arduino.cc libraries in Processing. These can be found by going to Sketch->Import Library->Add Library then searching for ControlP5 and arduino.cc and installing the libraries. 
3. Once all the installation is complete, download the master code from the [HyperRail GitHub page](https://github.com/OPEnSLab-OSU/HyperRail/tree/master/Code) and opening the [HyperRail_Main_New](https://github.com/OPEnSLab-OSU/HyperRail/tree/master/Code/HyperRail_Main_New) code in arduino and the [Hyper_Rail_GUI_New](https://github.com/OPEnSLab-OSU/HyperRail/tree/master/Code/Hyper_Rail_GUI_New) code in Processing. 
4. Connect the Sensor Package to the Computer and select upload.
5. Once it says done in red, open Serial Monitor if it is measuring values.
   - **Note**: For the K30 Sensor, it needs a 6 minutes warm-up time to get accurate data value. 
