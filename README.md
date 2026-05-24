# NUCLEO-G474RE based 4 channel Voltmeter

## About

A simple 4 channel voltmeter for NUCLEO-G474RE board.

## Install

The project requires [STM32CubeG4 MCU Firmware Package](https://github.com/STMicroelectronics/STM32CubeG4). To embed the package, clone it as described in its readme file and create link to its `Drivers` directory in the blink root:
```bash
ln -s ../../STMicroelectronics/STM32CubeG4/Drivers Drivers
```
Note that the repository uses submodules.
