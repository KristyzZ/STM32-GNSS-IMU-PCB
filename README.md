# STM32 GNSS and IMU Development Board

A custom Altium hardware design centered on an **STM32F427VIT6** microcontroller. The board combines a GNSS receiver, inertial sensors, DDR2 memory, USB connectivity, and power regulation on a single PCB.

The design is divided into two schematic sheets: **power and RF**, and **MCU and DDR**. The GNSS receiver and antenna path, MPU-9255 and L3G4200D motion sensors, USB connection, programming header, and separate regulated rails are visible in the schematics.

> The schematic and BOM use inconsistent GNSS module labels (including NEO-M8M and NEO-7M). Check the selected module and footprint against the current design before ordering or assembling.

## Schematics

**Power, RF, GNSS, and sensor sheet**

![Power and RF schematic with GNSS, sensor, and regulator sections](docs/images/stm-power-rf.jpg)

**MCU and DDR sheet**

![STM32F427 and DDR2 schematic](docs/images/stm-mcu-ddr.jpg)

## PCB views

**Routed PCB**

![Routed multilayer STM32 GNSS and IMU board layout](docs/images/stm-pcb.jpg)

**3D assembly preview**

![3D preview of the STM32 GNSS and IMU board](docs/images/stm-3d.jpg)

These images are CAD views of the design, not photographs of a manufactured or validated board.

## Bill of materials

- [Download the supplied BOM CSV](BOM.csv)
- The repository also contains the original Altium BOM document and generated project outputs.

The supplied CSV is an exported draft. Some manufacturer, supplier, and part-description fields appear inconsistent; validate the BOM and footprints before procurement.

## Project files

- [Altium project](K_Cepelis_EKf-24.PrjPcb)
- [Main PCB](PCB1.PcbDoc)
- [Power and RF schematic](01_Power_RF.SchDoc)
- [MCU and DDR schematic](02_MCU_DDR.SchDoc)
- [MCU schematic sheet](MCU.SchDoc)
- [Power schematic sheet](SheetPowr.SchDoc)
- [Generated project outputs](Project%20Outputs%20for%20K_Cepelis_EKf-24/)
