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
<br>

Feel free to email me at kg7zev@gmail.com with any questions and please let me know if this worked for you and for what model and S/N Eg: **Model# 242-5317-201ABAB4 - Firmware 4.8.7 - S/N 5317G2205T**.
_____________________________________________________________

Tags:
EFJ RS-5300 5300 
Ham Radio P25 FDMA
rs232 to rs485 with direction control

Designed by Josiah Volkmann - KG7ZEV   kg7zev@gmail.com
Copyright © 2026 Josiah Volkmann
This source describes Open Hardware and is licensed under the CERN-OHL-P v2 
You may redistribute and modify this documentation and make products using it under the terms of the CERN-OHL-P v2 (https:/cern.ch/cern-ohl). This documentation is distributed WITHOUT ANY EXPRESS OR IMPLIED WARRANTY, INCLUDING OF MERCHANTABILITY, SATISFACTORY QUALITY AND FITNESS FOR A PARTICULAR PURPOSE. Please see the CERN-OHL-P v2 for applicable conditions 

