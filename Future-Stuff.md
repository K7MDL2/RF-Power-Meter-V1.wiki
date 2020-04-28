Future stuff I have in mind later as I see no urgent need for this right now.
1.	Wi-Fi version of serial data logging and control
2.	Remote cal data editing (send any value to one of the 20 cal values stored (2 per band)
    a.	Add a Menu system for advanced config and cal upload t a headless system
    b. Include sliders or up/down buttons to dial in while watching output values
3.	Reduce the averaging on the Arduino some for more data response onscreen.
4.	Try to speed up the response of the data (due to long term averaging in the Arduino  for better accuracy – the AD seems noisy
5.	Headless version on Nano or other Arduino CPU – #2 makes this more complete but can be tested today as there are enough functions to be useful.  Things like EEPROM reset, serial toggle can be achieved by programming or adding new remote commands, same for  changing the cal data.  I see this as usefully to lower the cost and use the PC or a smartphone/tablet instead. A Nano sized CPU could fit in the same housing as the detectors easily and be located next to the detectors.  Use of the diode detectors would also shrink the total package size and cost, fewer cables, connectors and the relatively expensive coupler. 
6.	Standardize button sizes in the GUI.  Change background color.
7.	Play PC system alarm sound on high SWR value
8. Multiple meter support – This is a PC app side problem only. Just need to change the meter ID in the Arduino code for each unit to be unique. The Python side filters on the meter ID number. To support multiple meters on the Python side, the graphics need to be extended or just run several instances of the current version on their unique com ports with unique meter_id set.  This likely works now, I have not tested it yet.