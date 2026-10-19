# Board Pinout

The following schematic list the IO ports. The parenthesized number identifies the FPGA pin.

For more information, please consult the [Technical Reference Manuel](https://wiki.trenz-electronic.de/display/PD/TE0723+TRM) and the [Board Schematic](https://www.trenz-electronic.de/trenzdownloads/Trenz_Electronic/Modules_and_Module_Carriers/special/TE0723/REV04/Documents/SCH-TE0723-04-41C68-A.PDF).

<img width="50%" height="auto" alt="IO Map" src="https://github.com/user-attachments/assets/2cf95a8d-631e-4d97-a98e-3abbc5715988" />

# Schematic

To save resources, all PDM microphones are grouped by pair of two.

They're all hooked up to the same clock signal, which is fed in through a single FPGA pin. Tough, to avoid electromagnetic interference, we recommend a limit of 16 mics per clock signal. If you want to add more microphones, use a second pin to deliver the same clock.

<img width="844" height="559" alt="3DREAM-schematics" src="https://github.com/user-attachments/assets/7a8980f7-cb23-4c5e-84ab-6eca087a19aa" />

## How to add more microphones

1. Using previous board pinout, identify available IO port for data signal and an additional clock.
2. Update the [block design](../blob/main/bd/top_pdm_record.tcl) so the channel count and frequency settings are aligned.[^1]
3. Assign the physical port to your design inside the IO constraint file [pdm_record_io.xdc](../blob/main/constraints/pdm_record_io.xdc).


[^1]: Although the vast majority of the code is modular, thanks to the use of VHDL generic property, some parts may still require some modifications.