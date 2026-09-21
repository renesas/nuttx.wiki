Welcome to Renesas nuttx wiki!

# Outline
* This is very early prototype NuttX for RZ/V2H.

# Getting Started Guide
* This guide explains how to set up the environment, build NuttX, and run it on supported hardware.
## 1. Prerequisites
Before building NuttX for the RZ/V2H EVK, make sure the following tools are installed on your host machine:
* Linux host system (Ubuntu 22.04 or newer is recommended)
* Git
* GNU make
* GCC cross-toolchain for ARM
* Python 3
* CMake (if required by the selected configuration)
* Renesas flash/debug tools, depending on the debug interface used
* A supported debug probe such as J-Link, or other compatible tool

## 2. Download the Source Code
Clone the NuttX repository and configure the target board:

`git clone https://github.com/renesas/nuttx.git nuttx`

`git clone https://github.com/apache/nuttx-apps.git apps`

`git clone https://github.com/renesas/hal_renesas.git external/hal_renesas`

`cd nuttx`

Note: T.B.D

## 3. Configure the Board
Select the board configuration for the RZ/V2H EVK:

`./tools/configure.sh rzv2h-eck:nsh`

Use the configuration that matches the RZ/V2H EVK platform and the desired application profile (for example, NSH, bare-metal, or a custom board configuration).

## 4. Build the Firmware
Compile the project using the selected configuration:

`make -j$(nproc)`

This will generate the firmware image for the target board.

## 5. Flash the Image
Connect the board to your host machine and program the generated image using the appropriate Renesas or debug tool.

The exact flash procedure depends on the programmer and board setup. Refer to the board documentation and the selected debugger instructions for the correct steps.

## 6. Run the System

After flashing, power on the board and verify that NuttX boots successfully. You can then access the console, run commands, and test the system behavior.


## 7. Troubleshooting
If the build or boot fails, check the following:
* Toolchain is correctly installed and configured
* Serial console settings are correct