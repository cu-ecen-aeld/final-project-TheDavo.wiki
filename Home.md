# Overview

This project combines multiple external tools with the content learned in this
class to make a simple dashboard/gauge GUI for my car. An off-the-shelf OBD
reader will be used with a RaspberryPi and a display HAT to show the vehicle's
information.

## Motivation

I am getting more into cars and what happens under the hood, and at the same
time I am curious about making nicely developed UIs (the rapid prototyping
UI course from CU Boulder was one of my favorite series to date). Combining
these two hobbies seems like a natural move to learn more about all of these
complex topics at once.

## System Level Block Diagram

# Target Build System

This project will use the Yocto build system.
This project uses Yocto because many job listings for Linux embedded roles
highlight Yocto as something to be familiar with as part of the job.

# Hardware Platform

 - OBDII to BLE
 - Raspberry Pi 4 Model B Rev 1.4
 - Adafruit OLED Bonnet

# Open-Source Projects Used

This project relies on other sources for handling and managing the bluetooth
connectivity of the Raspberry Pi to the OBDII reader.

 - `bluetooth`
 - `bluez`
 - `adafruit-oled-bonnet`
 - - personal library for controlling the Adafruit OLED bonnet

# Previously Discussed Content

This project mainly makes use of the build systems and understanding how to
use many programs together to make a system run.

 - Yocto build systems
 - - Incremental build systems
 - Cross compilation
 - Submodules
 - Licensure and open source etiquette

# New Content

 - Bluetooth protocol and usage
 - GPIO pin control
 - I2C communication (for SSD1306 control)
 - OBDII protocol and interfacing with external sensors/components
 - User Experience and designing for a target audience

# Shared Material

# Source Code Organization

# Schedule Page
