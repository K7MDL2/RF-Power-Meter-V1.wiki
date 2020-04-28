Start from command line with or without a COMX port as argument
* easiest with a shortcut adding the COMX port name on the command line.  
* Set the window to open minimized
* Can see status text scrolling in the text (terminal) window

This version uses a threaded system to run the serial and network in independent threads. 
* The On/Off GUI button turns the serial port handler and the network port handler on and off together.  
* They could be separated out if desired.

Buttons send control commands to change bands, change speed of output data slightly
* Turn on or off the PC side serial port

Customizable Title Bar by editing text in script
* Uses pySerial package
* Uses py-wsjtx project Python library for WSJT-X UDP packet decoding

Can Configure
* Meter ID
* IP address and Port
* Meter Name
* WSJT-X insance name to monitor.

