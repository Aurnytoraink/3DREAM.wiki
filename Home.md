# 3DREAM: 3D-Printed Realtime Ambisonic Microphone

3DREAM project aims to design a DIY ambisonic microphone, 3D-printed, using low-cost MEMS microphones and an FPGA for real-time processing.

This project is a collaboration between [Emeraude INRIA team](https://www.inria.fr/en/emeraude) and the [Laboratoire de Mécanique des Fluides et d’Acoustique (LMFA)](http://lmfa.ec-lyon.fr/) at École Centrale de Lyon. It is funded by the [Fédération Informatique de Lyon (FIL)](https://fil.cnrs.fr/).

For more information, check the original [project website](https://team.inria.fr/emeraude/3dream/).

As for my contribution, I worked on this project as part of my final internship.


## Current state

The current protype works with 16 MEMS capsule and can record a 32 bits uncompressed audio stream on a SD card. The system seems stable, as it was possible to record during 30 minutes.

The audio processing pipeline is not finished and still need some work. Thus, the current audio quality is ok but still requires post-processing. 

In the next update, the system will operate independently, launching recordings at regular intervals based on the defined user settings.

## Compatible boards

This project was initially designed to support the following development boards, which are both based on a [Xilinx Zynq-7000](https://docs.amd.com/v/u/en-US/ds190-Zynq-7000-Overview) FPGA.

In theory, this project can be adapted to any Xilinx Zynq-7000 based dev board.

|Brand|Commercial name|Manufacturer ID|Board name|Part name|Tested|
|------|---------------|---|---------|----|-----|
|Trenz Electronic| ArduZynq       |TE0723-04-41C68-A|trenz.biz:te0723_m:part0:2.1|xc7z010clg225-1|Yes ✅|
|Trenz Electronic| DIPFORTy1      |TE0722-04-41I-4-A|trenz.biz:te0722_10_1i:part0:1.0|xc7z010clg225-1|No  ❌|

> [!note]
> Board files were retrieved from Trenz Electronic [website](https://wiki.trenz-electronic.de/display/PD/TE+Board+Part+Files)