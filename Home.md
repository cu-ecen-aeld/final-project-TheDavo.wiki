# Overview

This project combines multiple external tools with the content learned in this
class to make a simple dashboard/gauge GUI for my car. An off-the-shelf OBD
reader will be used with a RaspberryPi and a display HAT to show the vehicle's
information.

## Motivation

I am getting more into cars and what happens under the hood, and at the same
time I am curious about making nicely developed UIs (the rapid prototyping
UI course from CU Boulder was one of my favorite series to date). Combining
these two hobbies seem like a natural move to learn more about all of these
complex topics at once.

## System Level Block Diagram

![OLEDrive system block diagram](https://github.com/cu-ecen-aeld/final-project-TheDavo/blob/main/docs/assets/aesd_final_project_system_block_diagram.drawio.png)

## Software Development

Packages already exist in Python for Bluetooth control and OBD readers, most
notably `python3-obd`, which even has a recipe in the `meta-python` layer!

That module is used in reference to OLEDrive's OBD API implementation.

To understand how to communicate with Bluetooth using C, [Bluetooth for Programmers](https://people.csail.mit.edu/rudolph/Teaching/Articles/BTBook.pdf)
is used as a reference.

Drawing the information to the SSD1306 display is done using my own library.

# Target Build System

This project will use the Yocto build system.
This project uses Yocto because many job listings for Linux embedded roles
highlight Yocto as something to be familiar with as part of the job.

Existing meta layers
 - openembedded 
 - meta-raspberrypi

Custom meta layers
 - meta-OLEDrive

# Hardware Platform

 - OBDII to BLE
 - Raspberry Pi 4 Model B Rev 1.4
 - Adafruit OLED Bonnet

# Open-Source Projects Used

This project relies on other sources for handling and managing the bluetooth
connectivity of the Raspberry Pi to the OBDII reader.

Linux and Raspberry Pi Bluetooth control:
 - `libbluetooth`
 - `bluez`

Display and user control:
 - `libgpiod`
 - `adafruit-oled-bonnet`
 - - personal library for controlling the Adafruit OLED bonnet

# Previously Discussed Content

This project mainly makes use of the build systems and understanding how to
use many programs together to make a system run.

 - Yocto build systems
 - - Incremental build systems
 - Cross compilation
 - Submodules
 - Licensing and open-source etiquette
 - Talking to/from files
 - - sockets
 - - `ioctl`

# New Content

 - Bluetooth protocol and usage
 - GPIO pin control
 - I2C communication (for SSD1306 control)
 - OBDII protocol and interfacing with external sensors/components

# Shared Material

# Source Code Organization

The source code will be split depending on implementation and build. Implementation code will be stored under [my GitHub account](https://github.com/TheDavo). Yocto and build system related content will be stored in [the project's repository](https://github.com/cu-ecen-aeld/final-project-TheDavo).

For the implementation, there will be multiple repos that will be used:
 - [OLEDrive](https://github.com/TheDavo/OLEDrive)
 - - Final project implementation repository
 - adafruit-oled-bonnet
 - - Driver for controlling the SSD1306 display and GPIO buttons

# Schedule Page

This is a solo-dev project, with Davit being the project lead and developer.

[Issues Overview](https://github.com/users/TheDavo/projects/1/views/1)

[Schedule Overview](https://github.com/cu-ecen-aeld/final-project-TheDavo/wiki/Schedule-Overview)

