The following content in this page describes current Zephyr support status for Renesas RZ MPU family, for detail about RZ MPU, please visit [RZ 32 & 64-Bit Microprocessors (MPUs)](https://www.renesas.com/en/products/microcontrollers-microprocessors/rz-mpus)

# Table of contents
* [List of supported RZ devices on Nuttx](https://github.com/renesas/nuttx/wiki/Renesas-RZ-NuttX-Support#list-of-supported-rz-devices-on-nuttx)
* [HWIP support status](https://github.com/renesas/nuttx/wiki/Renesas-RZ-NuttX-Support#hwip-support-status)

# List of supported RZ devices on Nuttx
| Device name | Status | Samples and demo Hardware connection |
| :--- | :--- | :--- |
| [RZ/V2H-EVK](https://www.renesas.com/en/design-resources/boards-kits/rz-v2h-evk)| Available on NuttX main repository: [RZ/V2H-EVK  documentation](https://github.com/renesas/nuttx/blob/wip_rzv2h/Documentation/platforms/arm/rzv2h/index.rst)| [RZ/V2H-EVK Sample and Demo hardware configuration](https://github.com/renesas/nuttx/blob/wip_rzv2h/Documentation/platforms/arm/rzv2h/boards/rzv2h-evk/index.rst)|

# HWIP support status:

* RZ/V2x (Sub-core CR8_0): RZ/V2H

| Renesas HW IP | Mapping to NuttX | Status | Board |
| -- | -- | -- | -- |
| I/O Ports | GPIO/Pinctrl | Available | RZ/V2H |
| SCI-B (UART) | UART | Available | RZ/V2H |
| SPI-B | SPI | Available | RZ/V2H |
| RIIC | I2C (Master) | Available | RZ/V2H |
| PTM | System tick (private timer, internal only BSP) | Available | RZ/V2H |
| CPG | Clock Control (internal only BSP) | Available | RZ/V2H |
| ADC12 | ADC | Available | RZ/V2H |
| GPT | PWM | Available | RZ/V2H |
| RTC | RTC | Available | RZ/V2H |
| CANFD | CAN | Not present | RZ/V2H |
| QSPI | Flash | Not present | RZ/V2H |
| SDIO | SDIO/SD-MMC | Not present | RZ/V2H |
| OPENAMP (inter-core A55<=>R8) | RPMsg/remoteproc | Not present | RZ/V2H |
| Ethernet | Ethernet MAC | Not present | RZ/V2H |

# WIP integration branch information

|Branch name | Information
| -- | -- |
| [wip_rzv2h](https://github.com/renesas/nuttx/tree/wip_rzv2h) | Work in progress for RZ platforms. Contain latest supports for RZ platforms. It included modules under review in Pull Request (PR).|
| [wip_rzv2h_nuttx](https://github.com/renesas/hal_renesas/tree/wip_rzv2h_nuttx) | Work-in-progress branch for Renesas HAL platforms.|
