# Wiki for Making Rail
## Contents
- [Hardware Information](https://github.com/seonghapark/cuav/wiki/Making-Rail#hardware-information)
- [Install Raspbian Jessie in Raspbian Pi 3](https://github.com/seonghapark/cuav/wiki/Making-Rail#install-raspbian-Jessie-in-raspbian-pi-3)
- [How to connect Stepper motor, Driver, and Raspberry Pi](https://github.com/seonghapark/cuav/wiki/Making-Rail#how-to-connect-stepper-motor-driver-and-raspberry-pi)
- [Calculate step size](https://github.com/seonghapark/cuav/wiki/Making-Rail#calculate-step-size)
- [Making Rail](https://github.com/seonghapark/cuav/wiki/Making-Rail#making-rail)

<br/>


## Hardware Information

| Type | Version |
|--------|--------|
Stepper Motor | Nema 17(Torque: 1.68Nm)
Driver | TB6600
Raspberry Pi B2 | Raspbian Jessie
Rail Length | 120 cm
Language | python 2.7

### Stepper Motor

<img src="https://images-na.ssl-images-amazon.com/images/I/71ira4eBkAL._SL1500_.jpg" width="30%">

| Type | Info |
|--------|--------|
Model | 17HS4401G-PG518(Nema17)
Ratio | 11:57
Recommended Voltage | 12-24V
Rated current | 1.6A
Step Angle(W/O Gearbox) | 1.8°
Holding Torque | 42Ncm


### Driver
<img src="https://images-na.ssl-images-amazon.com/images/I/61J7OdXyuTL._SL1000_.jpg" width="30%">

| Type | Info |
|--------|--------|
Model | TB6600
Recommended Voltage | 9V-42V
Input current | 0~5.0A
Power | 160W
Output current | 0.5A-4.0A
Subdivision | 1/1, 1/2, 1/4, 1/8, 1/16, 1/32


### Raspberry pi
<img src="https://media.digikey.com/Photos/Raspberry%20Pi/RASPBERRY-PI-2-MODEL-B.JPG" width="30%">

| Type | Info |
|--------|--------|
Model | Raspberry Pi 2 Model B
OS | Raspbian Jessie
CPU | 900MHz quad-core ARM Cortex-A7 CPU
RAM | 1GB
Recommended Voltage | 3.3V
Recommended Current | 2A

<br/>

## Install Raspbian Jessie in Raspbian Pi 3

1. [Download](https://www.raspberrypi.org/downloads/raspbian/) img file (Raspbian Jessie with desktop and recommended software)
2. Using [balenaEtcher](https://www.balena.io/etcher/), load img file to SD card
3. Set environment

<br/>

## How to connect Stepper motor, Driver, and Raspberry Pi

### Connect Motor and Motor Driver

<img src="https://i.ibb.co/RzcdqG2/motormotor.jpg" width="30%">

For this motor,

Color | Type
|------|------|
Red | `B-`
Blue | `B+`
Green | `A-`
Black | `A+`


### Connect Motor Driver and Raspberry Pi

<img src="https://i.ibb.co/jVKzVMQ/Kakao-Talk-20190920-131017998.jpg" width="30%">

### Connect adaptor to motor drive

In my case, I use external power. So I connect (+) to `VCC`, and (-) to `GND`. It is DC, so **BE CAREFUL** to distinguish (+) and (-).


Step Angle = Motor Step Angle / Micro Step


### Connect adaptor to Raspberry Pi

Raspberry Pi will burn if voltage is 12V, So use a different power than the motor driver. In my case, I use adapter for Raspberry Pi.(exclusive)

- `PLS+` = `CLK+`
- `PLS-` = `CLK-`
- `DIR+` = `CW+`
- `DIR-` = `CW-`
- `ENA+` = `EN+`
- `ENA-` = `EN-`

<img src="https://i.ibb.co/y4LbFmf/img.png" width="100%">

<br/>

## Calculate step size

### Rotary

| Type | Value |
|------|-------|
| Stepper Motor | · deg/step = 1.8º <br/> · steps/rev = 360/1.8 = 200 (resolution) |
| Micro Stepping | · pulse/step = 4 <br/> · pulse/rev = 800 |
| Rotary Table | · gear reduction = 11:57 <br/> · deg/rev = 360/(57/11)=69.4737 |

- Steps per deg = 200 X 4 / 69.4737 = **11.515152**
- 1 cycle = 200 X 4 X (57 / 11) = **4,145.45454545**

### Linear
| Type | Value |
|------|-------|
| Stepper Motor | · deg/step = 1.8º <br/> · steps/rev = 360/1.8 = 200 |
| Micro Stepping | · pulse/step = 4 <br/> · pulse/rev = 800 |
| Gear Reduction | · Multiplier = 57 / 11 |
| Lead Screw | · Lead = 5 |

- Steps per inch = 200 X 4 X (57 / 11) * 5 = **20,727.272727**

<br/>

## Making Rail

### Make BK and profile connector

- Use 3D printer to print connector
<img src="https://i.ibb.co/phnVMQV/2.png" width="70%">

- Connect connector and profile
<img src="https://i.ibb.co/1zQ7GNt/1.png" width="70%">

- Result
<img src="https://i.ibb.co/L8F3Wpg/3.png" width="70%">