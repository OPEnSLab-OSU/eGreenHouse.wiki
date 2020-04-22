## Field Setup for HyperRail




## Software Setup for HyperRail
***
In order to upload the code to the HyperRail and set up the GUI, we need to follow these steps.
1. Set up Arduino: You can check this [page](https://github.com/OPEnSLab-OSU/Loom/wiki/Arduino-Setup) to set up Arduino. 
2. Set up Loom: You can check this [page](https://github.com/OPEnSLab-OSU/Loom/wiki/Loom-Installation) to set up Loom.
   - To learn about Loom, check out this [GitHub Page of Loom](https://github.com/OPEnSLab-OSU/Loom/wiki)
3. Set up Processing: You will need to download the Processing app to run the GUI. The download link can be found [here](https://processing.org/download/)
4. Install Libraries: You will need to install the ControlP5 and Arduino.cc libraries in Processing. These can be found by going to Sketch->Import Library->Add Library then searching for ControlP5 and arduino.cc and installing the libraries. 
5. Download Code: Once all the installation is complete, download the master code from the [HyperRail GitHub page](https://github.com/OPEnSLab-OSU/HyperRail/tree/master/Code) then open the [HyperRail_Main_New](https://github.com/OPEnSLab-OSU/HyperRail/tree/master/Code/HyperRail_Main_New) code in Arduino and the [Hyper_Rail_GUI_New](https://github.com/OPEnSLab-OSU/HyperRail/tree/master/Code/Hyper_Rail_GUI_New) code in Processing. 
6. Upload Code: The next step is to upload the [HyperRail_Main_New](https://github.com/OPEnSLab-OSU/HyperRail/tree/master/Code/HyperRail_Main_New) code to the Feather M0.
7. Update COM Port in Processing: Next, open the [Hyper_Rail_GUI_New](https://github.com/OPEnSLab-OSU/HyperRail/tree/master/Code/Hyper_Rail_GUI_New) code in processing and change the COM port variable to the same COM port that was just used to upload to the Arduino. 
8. Run the GUI: Finally, you can run the GUI and interface with the arduino!