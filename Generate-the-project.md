> [!warning]
> This project was made and tested with the **2025.2** version of Vivado and Vitis
>
> We recommend using this version, as the project relies on certain Xilinx IPs whose compatibility and support might not be guaranteed in other versions.

# Vivado

Run the following command in a terminal

```bash
vivado -source scripts/gen_project.tcl -mode batch
```
or inside Vivado TCL console, run

```tcl
cd /root/of/the/project/
source scripts/gen_project.tcl
```

>[!tip]
> You can generate a fresh version of the project whenever you like, by executing the tcl script again.
>
> The previous version will be renamed as `projects/3DREAM_ONBOARD_RECORD_YYYYMMDD_HHMMSS`.

## Generate a Hardware Design File (XSA)
1. Open Vivado project
2. Compile all steps (synthesis, place&root, bitstream)
3. Export the hardware using **File > Export > Export Hardware** and select the **include bitstream** option
4. Save the XSA file as `PDMPCM_DMA.xsa` inside the `/firmware` folder

> [!tip]
> You can rename it to a different name, but then you will have to change the name inside Vitis project

# Vitis

Before generating the Vitis project, you will need to compile the bitstream.
1. Set `/software` as your workplace folder.
2. Create a new platform with the previously [[generated hardware file (XSA) | Generate-the-project#generate-a-hardware-design-file-xsa]], located inside `/firmware`.
3. Now, you should see a platform containing hardware information and drivers, and the `recorder_sd_dma` application. You may need to relink the app to the generated platform.

> [!tip]
> For more information, please consult [Vitis UG1400 documentation](https://docs.amd.com/r/2025.2-English/ug1400-vitis-embedded/Creating-a-Platform-Component-from-XSA)

# File structure

```bash
.
├── bd             # Block designs
├── board_files    # Contains board file information
├── constraints    # Time constraints, I/O layout, Port Mapping…
├── ext_data       # External data
├── hdl            # HDL modules
├── ip_block       # Xilinx IP configuration files
├── firmware       # Generated Hardware Design Files (XSA)
├── modules        # External HDL librairies
├── projects       # Vivado project will be generated inside this folder (`.gitignore` is set to ignore this folder)
├── scripts        # TCL automatisation scripts (e.g. generating a new project)
├── software       # Software application running on the Processing System part of the FPGA
├── testbenches    # HDL, wave configuration, input data
└── tools          # Useful dev tools (e.g generate input data for testbenches)
```