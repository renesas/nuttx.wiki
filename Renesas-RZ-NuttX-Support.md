The following content in this page describes current NuttX support status for Renesas RZ MPU family, for detail about RZ MPU, please visit [RZ 32 & 64-Bit Microprocessors (MPUs)](https://www.renesas.com/en/products/microcontrollers-microprocessors/rz-mpus)

# Table of contents
* [List of supported RZ devices on Nuttx](https://github.com/renesas/nuttx/wiki/Renesas-RZ-NuttX-Support#list-of-supported-rz-devices-on-nuttx)
* [HWIP support status](https://github.com/renesas/nuttx/wiki/Renesas-RZ-NuttX-Support#hwip-support-status)

# List of supported RZ devices on Nuttx
| Device name | Status | Samples and demo Hardware connection |
| :--- | :--- | :--- |
| [RZ/V2H-EVK](https://www.renesas.com/en/design-resources/boards-kits/rz-v2h-evk)| Available on NuttX main repository: [RZ/V2H-EVK  documentation](https://github.com/renesas/nuttx/blob/wip_rzv2h/Documentation/platforms/arm/rzv2h/index.rst)| [RZ/V2H-EVK Sample and Demo hardware configuration](https://github.com/renesas/nuttx/blob/wip_rzv2h/Documentation/platforms/arm/rzv2h/boards/rzv2h-evk/index.rst)|
| [RZ/V2H-RDK](https://www.renesas.com/en/design-resources/boards-kits/ws125-v2hrdkrefz)| Available on NuttX main repository: [RZ/V2H-RDK  documentation](https://github.com/renesas/nuttx/blob/wip_rzv2h/Documentation/platforms/arm/rzv2h/index.rst)| [RZ/V2H-RDK Sample and Demo hardware configuration](https://github.com/renesas/nuttx/blob/wip_rzv2h/Documentation/platforms/arm/rzv2h/boards/rzv2h-rdk/index.rst)|

# HWIP support status:

* RZ/V2x (Sub-core CR8_0): RZ/V2H-EVK and RZ/V2H-RDK

| Renesas HW IP | Mapping to NuttX | Status | Board | Remark |
| -- | -- | -- | -- | -- |
| I/O Ports | GPIO | Available | RZ/V2H-EVK, RZ/V2H-RDK | -- |
| SCI (UART mode) | UART | Available | RZ/V2H-EVK, RZ/V2H-RDK  |-- |
| SPI-B | SPI | Available | RZ/V2H-EVK, RZ/V2H-RDK | -- |
| RIIC | I2C (Master) | Available | RZ/V2H-EVK | The RDK board has no RIIC pin. |
| PTM | System tick (private timer, internal only BSP) | Available | RZ/V2H-EVK, RZ/V2H-RDK | -- |
| CPG | Clock Control (internal only BSP) | Available | RZ/V2H-EVK, RZ/V2H-RDK | -- |
| ADC12 | ADC | Available | RZ/V2H-EVK | The RDK board has no ADC pin. |
| GPT | PWM | Available | RZ/V2H-EVK, RZ/V2H-RDK | -- |
| RTC | RTC | Available | RZ/V2H-EVK, RZ/V2H-RDK | -- |
| SCI (simple I2C mode)| I2C (Master) | Available | RZ/V2H-EVK, RZ/V2H-RDK | -- |
| CANFD | CAN | Available | RZ/V2H-EVK, RZ/V2H-RDK | -- |
| QSPI | Flash | Available | RZ/V2H-EVK, RZ/V2H-RDK | -- |
| OpenAMP (inter-core A55<=>R8) | RPMsg/remoteproc | Available | RZ/V2H-EVK, RZ/V2H-RDK | -- |
| SDIO | SDIO/SD-MMC | Not Available | RZ/V2H-EVK, RZ/V2H-RDK | -- |
| Ethernet | Ethernet MAC | Not Available | RZ/V2H-EVK, RZ/V2H-RDK | -- |

# WIP integration branch information

|Branch name | Information
| -- | -- |
| [wip_rzv2h](https://github.com/renesas/nuttx/tree/wip_rzv2h) | Work in progress for RZ platforms. Contain latest supports for RZ platforms. It included modules under review in Pull Request (PR).|
| [wip_rzv2h_nuttx](https://github.com/renesas/hal_renesas/tree/wip_rzv2h_nuttx) | Work-in-progress branch for Renesas HAL platforms.|
