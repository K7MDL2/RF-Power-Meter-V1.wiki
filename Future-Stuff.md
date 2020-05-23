Future stuff I have in mind later as I see no urgent need for this right now.
1.	Wi-Fi version of serial data logging and control
2.	Remote cal data editing (send any value to one of the 20 cal values stored (2 per band)
    a.	Add a Menu system for advanced config and cal upload t a headless system
    b. Include sliders or up/down buttons to dial in while watching output values
3.	Reduce the averaging on the Arduino some for more data response onscreen.
4.	Try to speed up the response of the data (due to long term averaging in the Arduino  for better accuracy – the AD seems noisy
5.	Headless version on Nano or other CPU – A Nano version is now working. In the process of porting to a Cypress PSoC5LP for better AD performance, more internal Vref options, and to use the programmable on-chip op amps for signal conditioning. I see this as useful to lower the cost and use the PC or a smartphone/tablet instead. A Nano sized CPU could fit in the same housing as the detectors easily and be located next to the detectors.  Use of the diode detectors coupler boards form various suppliers would also shrink the total package size and cost, fewer cables, connectors and the relatively expensive coupler but at the cost of more limited frequency accuracy and usefulness.
6.	Standardize button sizes in the GUI.  Change background color.
7.	Play PC system alarm sound on high SWR value
8. Multiple meter support – This is a PC app side problem only. Just need to change the meter ID in the Arduino code for each unit to be unique. The Python side filters on the meter ID number. To support multiple meters on the Python side, the graphics need to be extended or just run several instances of the current version on their unique com ports with unique meter_id set.  This works today with multiple desktop instances as long as they are on sperate Serial ports and Meter_IDs. IF not using multicast then the WSJT broadcast will only work with one o the instances.