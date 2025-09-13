# Overview

This project combines multiple external tools with the content learned in this
class to make an api/server for sending display information from an SSD1306
display to a frontend client, such as a web browser.

## System Level Block Diagram

TBD

## Software Development

Drawing the information to the SSD1306 display is done using my own library.

# Target Build System

This project will use the Yocto build system.
This project uses Yocto because many job listings for Linux embedded roles
highlight Yocto as something to be familiar with as part of the job.

Existing meta layers
 - openembedded 
 - meta-raspberrypi

Custom meta layers
 - meta-from1306

# Hardware Platform

 - Raspberry Pi 4 Model B Rev 1.4
 - Adafruit OLED Bonnet

# Open-Source Projects Used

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

 - GPIO pin control
 - I2C communication (for SSD1306 control)

# Shared Material

# Source Code Organization

The source code will be split depending on implementation and build. Implementation code will be stored under [my GitHub account](https://github.com/TheDavo). Yocto and build system related content will be stored in [the project's repository](https://github.com/cu-ecen-aeld/final-project-TheDavo).

For the implementation, there will be multiple repos that will be used:
 - [from1306](https://github.com/TheDavo/from1306)
 - - Final project implementation repository
 - adafruit-oled-bonnet
 - - Driver for controlling the SSD1306 display and GPIO buttons

# Schedule Page

This is a solo-dev project, with Davit being the project lead and developer.

[Issues Overview](https://github.com/users/TheDavo/projects/1/views/1)

[Schedule Overview](https://github.com/cu-ecen-aeld/final-project-TheDavo/wiki/Schedule-Overview)

