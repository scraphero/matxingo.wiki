## INTRODUCTION
I'm going to take part in [Euskelec](http://euskelec.eus/) a local electric vehicle competition.
Valued aspects by a jury are such as innovation, design etc. other than a resistance race, breaking test etc.
We all are a team "Matxingo" divided in smaller teams. There is a team developing the chassis, other team is developing a website for the project and me and my team we are developing the electronics for the vehicle.
In this repository you can find the part of the project I'm developing. It's an independent block of the project and completely useful by itself.

## Purpose
<div><img src="https://github.com/scraphero/matxingo/blob/feature/tachometer/doc/project_basic_schem.svg" width="300" position="center" alt="alt-text"/><div!>
As you can see in the image avobe, the purpose is to get:

* Battery data such as level, instant consumption, autonomy time left.
* Tachometer, speed on the wheel.
* Autonomy distance left.
* Display this information.

## Setup
<div><img src="https://github.com/scraphero/matxingo/blob/feature/tachometer/doc/schematic.svg" width="300" alt="alt-text"/><div!>

### Arduino
You may upload ecuino/ecuino.ino
Caution! As communication to nextion uses rxtx you may need to set other than default rxtx pins in order to be able to upload the program to arduino or instead, disconnect the nextion display while uploading.

### Nextion
7" Display needs external 5V supply as arduino can't provide enough current, smaller nextion displays works fine directly supplied by arduino UNO.

## Bill of Materials
* [Nextion HMI Display](https://nextion.itead.cc/nextion-shop/) | our files are ready for model NX3224T024_011R
* [Arduno UNO](https://store.arduino.cc/arduino-uno-rev3) | May work with most arduino models
* Hall effect sensor