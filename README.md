# NUCLEO-G474RE based 4 channel Voltmeter

## About

A simple 4 channel voltmeter for NUCLEO-G474RE board.

## Install

The project requires [STM32CubeG4 MCU Firmware Package](https://github.com/STMicroelectronics/STM32CubeG4). To embed the package, clone it as described in its readme file and create link to its `Drivers` directory in the blink root:
```bash
ln -s ../../STMicroelectronics/STM32CubeG4/Drivers Drivers
```
Note that the repository uses submodules.

## Build
To build you need make and arm gcc which can be installed with following command on Linux:
```bash
sudo apt install build-essential gcc-arm-none-eabi
```
on macos you can use this command to get the tools:
```bash
brew install make gcc-arm-embedded
```
Then build step is just call to make:
```bash
make
```

## Flash
On Linux you can use stlink-tools for flashing as following:
```bash
sudo st-flash --reset write build/VM4NG474RE.bin 0x08000000
```