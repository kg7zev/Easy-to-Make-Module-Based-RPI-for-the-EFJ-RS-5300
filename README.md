![Image of Project](ProjectIMG2.JPG)

## A module based RPI for the EFJ RS-5300. This design really cuts down on the amount of components and relies on readily available modules.
This RPI uses a **MAX485 TTL to RS-485 Interface Module** and a **MAX3232 TTL to RS-232 Interface Module** with just a few other components for direction control circuitry on a module you make.

This is intended to work in place of a EF Johnson 023-5300-000 and 023-5300-001 Remote Programming Interface / RPI

## In future revisions I have plans to diverge my RPI into two different types:
Type 1: Current RPI with diagnostic LEDs.

Type 2: Current RPI with specifying an audio jack for PC Tune. Otherwise it will remain simple and basic.

**Diagnostic LEDs** will be added to the "Busy" circuitry and the Tx/Rx path to assist with troubleshooting. Use of "Free Serial Port Monitor" will still be recommended for troubleshooting.

**To use this with PC Tune**, you will need a mono audio jack for a sinad meter. Otherwise the circuitry should allow use with PC Tune when using a hardware serial port. Disclaimer: I have not tried using a USB to serial converter and I haven't used this with PC Tune but I see no reason it shouldn't work with a hardware serial port.

Feel free to email me at kg7zev@gmail.com with any questions.

Tags:
EFJ RS-5300 5300 
Ham Radio P25 FDMA
rs232 to rs485 with direction control

Designed by Josiah Volkmann - KG7ZEV   kg7zev@gmail.com
Copyright © 2026 Josiah Volkmann
This source describes Open Hardware and is licensed under the CERN-OHL-P v2 
You may redistribute and modify this documentation and make products using it under the terms of the CERN-OHL-P v2 (https:/cern.ch/cern-ohl). This documentation is distributed WITHOUT ANY EXPRESS OR IMPLIED WARRANTY, INCLUDING OF MERCHANTABILITY, SATISFACTORY QUALITY AND FITNESS FOR A PARTICULAR PURPOSE. Please see the CERN-OHL-P v2 for applicable conditions 

