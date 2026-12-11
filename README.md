![Image of Project](ProjectIMG2.jpg)

## A module based RPI for the EFJ RS-5300. This design really cuts down on the amount of components and relies on readily available modules.
This RPI uses a **MAX485 TTL to RS-485 Interface Module** and a **MAX3232 TTL to RS-232 Interface Module** with just a few other components for direction control circuitry on a module you make.

## In future revisions I have plans to diverge my RPI into two different types.
Type 1: Current RPI with diagnostic LEDs.

Type 2: Current RPI with specifying an audio jack for PC Tune.

**Diagnostic LEDs** will just be an extra add on and to keep the bare minimum schematic simple I will diverge the two different types.

**To use this with PC Tune**, you will need a mono audio jack for a sinad meter. Otherwise the circuitry should allow use with PC Tune when using a hardware serial port
or appropriate USB to serial converter. Not every converter is compatible. Disclaimer: I have not tried using a USB to serial converter and I haven't used this with PC Tune but I see no reason it shouldn't work.
Feel free to email me at kg7zev@gmail.com with any questions.
