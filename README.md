![Image of Project](ProjectIMG2.JPG)

# A module based RPI for the EFJ RS-5300. This design really cuts down on the amount of components and relies on readily available modules.
This RPI uses a **MAX485 TTL to RS-485 Interface Module** and a **MAX3232 TTL to RS-232 Interface Module** with just a few other components for direction control circuitry on a module you make.

This is intended to work in place of a EF Johnson 023-5300-000 Remote Programming Interface / RPI. The circuitry should allow use with PC Tune when using a hardware serial port. Disclaimer: I have not tried using a USB to serial converter and I haven't used this with PC Tune but I see no reason PC Tune shouldn't work with a hardware serial port.
## Brief release notes to help you select a revision, please see Change Log.txt for in depth notes.
### Released Revision 2:
Revision 2 is a working tested RPI with the omission of an audio out jack that is not needed for regular programming. When testing Rev. 1 for correct voltages at the rs485 and radio side busy circuitry I found a need for revision 2 as a precaution since I know RF interference and long cables can affect the communication with the radio.

### Unreleased Revision 3:
Revision 3 has been designed and thoroughly tested with a radio. I am just waiting on components to arrive so I can test it thoroughly in the preferred configuration and components before publishing. It will be released with two types:

**Type 1:** No changes to the revision 2 circuitry aside from adding an optional audio jack.

**Type 2:** Current RPI with added diagnostic LEDs for "Busy" status and RS485 "Driver Enable" status. Use of "Free Serial Port Monitor" will still be recommended for troubleshooting.

<br>
<br>

This project has been two months in the making. My goal is to offer a modular, repairable, configurable, modifiable, expandable, end user friendly niche project. Feel free to email me at kg7zev@gmail.com with any questions and please let me know if this worked for you and for what model and S/N Eg: **Model# 242-5317-201ABAB4 - Firmware 4.8.7 - S/N 5317G2205T**.
_____________________________________________________________

<br>


## Custom - Professionally Made Boards: (PCB layout and daughterboard design are separate from CERN-OHL-P v2 licensing)

You can totally use the hyperlinked shopping list in the open hardware documentation along with other parts of the documentation to make your own. However, I imagine some people would rather buy a custom unpopulated PCB with components/modules or a populated board with a cable.
### Rev. 3 RPI
 - I will be offering a **USA made** PCB once the layout is satisfactory. (It's pretty close!) It is based on the Type 2 Schematic and still utilizes the same parts list and Proto Supplies modules. It is just a modifiable and expandable replacement for a perf-board. I will be offering it as a DIY kit without cable and as a populated board with cable.
### Optional Daughterboard 
Later, I will also be offering a finished/populated combined USB and Db9 Serial to TTL plug-in daughterboard if you choose to later upgrade your homemade RPI or my custom PCB. It utilizes the existing unpopulated header pin locations on the PCB I designed. It is switchable between USB-C and Db9 Serial communication. The goal is to have something with known USB compatibility that also has Db9 RS-232 Serial; avoiding any issues with incompatible USB to Serial adapters. Some commercially made USB to Serial Adapters are reported to work with the OEM RPI and some aren't. Some utilize the CBUS pins of the FT232RNL chip for CTS/RTS instead of the CTS/RTS pins which is important for this application. The USB/Db9 serial daughterboard is new territory for me by using SMD components and it is mainly a just for fun thing I am doing that can be repurposed for other projects. I may even eventually incorporate it, or part of it into other projects of mine. 

   **Features:**
 - Selectable USB-C or Db9 RS-232 communication 
 - Individually switchable TX, RX, CTS and RTS signals between USB-C and Db9 Serial.
 - USB-C supplied power in either configuration
 - Legitimate FTDI FT232RNL
 - MAX3232 RS-232 transceiver
 - Separate TX and RX activity LEDs for each interface
 - USB data line ESD protection - TVS Diode
 - Test points and spare VCC/GND header pins
 - You could potentially monitor/snoop on TTL serial communication with one interface while communicating with the other.

   **The daughterboard is not required to build your own RPI and is a separate proprietary design. Since it is a separate project, I will be keeping the design separate but will make it available to those who would like one. If anyone?**


<br>
<br>
<br>


_____________________________________________________________

Tags:
EFJ RS-5300 5300 
Ham Radio P25 FDMA
rs232 to rs485 with direction control

Designed by Josiah Volkmann - KG7ZEV   kg7zev@gmail.com
Copyright © 2026 Josiah Volkmann
This source describes Open Hardware and is licensed under the CERN-OHL-P v2 
You may redistribute and modify this documentation and make products using it under the terms of the CERN-OHL-P v2 (https:/cern.ch/cern-ohl). This documentation is distributed WITHOUT ANY EXPRESS OR IMPLIED WARRANTY, INCLUDING OF MERCHANTABILITY, SATISFACTORY QUALITY AND FITNESS FOR A PARTICULAR PURPOSE. Please see the CERN-OHL-P v2 for applicable conditions 

