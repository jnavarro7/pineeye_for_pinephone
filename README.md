# PineEye Thermal Imaging for PinePhone

Thermal imaging board aimed to be used with the PinePhone. It uses the Panasonic AMG8833 sensor.

![PineEye Hardware](/pictures/1.png)

## Overview

Sensor is attached to the Pogo Pin expansion port on the back of the PinePhone and to the I²C port exposed here. It is numbered as **i2c-3** in multiple operating systems. To expose the Pogo pins, use my other design - the flex PCB shown in the pictures.

[![PinePhone Flex Breakout Board](https://github.com/jnavarro7/pinephone_flex_breakout_board/blob/main/.github/contributors.svg)](https://github.com/jnavarro7/pinephone_flex_breakout_board)

## I²C Address Configuration

The address of the AMG8833 can be setup using resistors R1 and R2:

| Pullup  | Address Value | Description |
|---------|---------------|-------------|
| Pullup  | 0x69 | Default I²C address |
| Pulldown | 0x68 | Write register location |

![Amg8833 Sensor](/pictures/2.png)

## Initial Tests

For initial tests, use `i2c-tools` to communicate with the thermal sensor.

### Install in Mobian (Debian-based):
```bash
sudo apt-get update && sudo apt-get install i2c-tools -y
```

### Install in Manjaro (Arch-based):
```bash
sudo pacman -Syu && sudo pacman -S i2c-tools
```

### Check for I²C ports available:
```bash
i2cdetect -l
```

### Check for devices in specific port (i2c-3):
```bash
i2cdetect -y 3
```

### Read a register from the sensor:
```bash
# Port number "3", address 0x68, register 0x80
i2cget 3 0x68 0x80
```

![Test Results](/pictures/3.png)
![Sensor Diagram](/pictures/4.png)
![Hardware Layout](/pictures/5.png)

## Drivers

Tests and drivers created to test the system will be located in [the PineEye drivers repository](https://github.com/jnavarro7/pineeye_pinephone_drivers).

## EDA Tools

The design was created using [DipTrace](https://diptrace.com).

![PineEye Thermal](/pictures/1.png)
![Hardware Testing](/pictures/2.png)
![Sensor Close-up](/pictures/3.png)
![Pinout Diagram](/pictures/4.png)
![Flex Connector](/pictures/5.png)

## Order from OSH Park

You can order the board from OSH Park using this direct link: [Order from OSH Park](https://oshpark.com/shared_projects/Z65YHSF2)

![OSH Park Badge](https://oshpark.com/packs/media/images/badge-5f4e3bf4bf68f72ff88bd92e0089e9cf.png)

## EDA Tools

- **DipTrace** — Designed and exported using DipTrace open-source EDA suite

## License

Released under the Creative Commons Attribution 3.0 Unported License: https://creativecommons.org/licenses/by/3.0/
