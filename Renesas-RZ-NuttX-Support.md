The following content in this page describes current NuttX support status for Renesas RZ MPU family, for detail about RZ MPU, please visit [RZ 32 & 64-Bit Microprocessors (MPUs)](https://www.renesas.com/en/products/microcontrollers-microprocessors/rz-mpus)

# Table of contents
* [List of supported RZ devices on Nuttx](https://github.com/renesas/nuttx/wiki/Renesas-RZ-NuttX-Support#list-of-supported-rz-devices-on-nuttx)
* [HWIP support status](https://github.com/renesas/nuttx/wiki/Renesas-RZ-NuttX-Support#hwip-support-status)
* [RZ/V2H RDK Driver pin mapping](https://github.com/renesas/nuttx/wiki/Renesas-RZ-NuttX-Support#rzv2h-rdk-driver-pin-mapping)
* [WIP integration branch information](https://github.com/renesas/nuttx/wiki/Renesas-RZ-NuttX-Support#wip-integration-branch-information)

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


# RZ/V2H RDK Driver pin mapping

| Driver | Function | RZV2H RDK header | Pin |
|---|---|---|---|
| UART | SCI0 TXD (console) | J1 - 22 | P50 |
|  | SCI0 RXD (console) | J1 - 36 | P51 |
|  | SCI1 TXD | J1 - 37 | P52 |
|  | SCI1 RXD | J1 - 31 | P53 |
| GPIO | GPIO Input/Output | J1 - 29 | PA0 |
|  | GPIO Output | On-board LED D4 | PB4 |
|  | GPIO Output | On-board LED D5 | PB5 |
| SPI | SPI0 MOSI | J1 - 19 | P90 |
|  | SPI0 MISO | J1 - 21 | P91 |
|  | SPI0 SCK | J1 - 23 | P92 |
|  | SPI0 SS0| J1 - 24 | P93 |
| PWM | GPT6 PWM output | J1 - 32 | PA4 |
| I2C | SCI7 I2C SDA | J1 - 3 | P76 |
|  | SCI7 I2C SCL | J1 - 5 | P77 |
| CAN | CANFD0 TX | J2 (through the TCAN1046 transceiver) | P80 |
|  | CANFD0 RX | J2 (through the TCAN1046 transceiver) | P81 |
|  | CANFD0 standby | Transceiver STB1 | PA2 |
|  | CANFD3 TX | J3 (through the TCAN1046 transceiver) | P86 |
|  | CANFD3 RX | J3 (through the TCAN1046 transceiver) | P87 |
|  | CANFD3 standby | Transceiver STB2 | PA3 |

# WIP integration branch information

|Branch name | Information
| -- | -- |
| [wip_rzv2h](https://github.com/renesas/nuttx/tree/wip_rzv2h) | Work in progress for RZ platforms. Contain latest supports for RZ platforms. It included modules under review in Pull Request (PR).|
| [wip_rzv2h_nuttx](https://github.com/renesas/hal_renesas/tree/wip_rzv2h_nuttx) | Work-in-progress branch for Renesas HAL platforms.|
