# Overview

This project combines multiple external tools with the content learned in this
class to make an api/server for sending display information from an SSD1306
display to a frontend client, such as a web browser.

The [Adafruit OLED Bonnet](https://www.adafruit.com/product/3531) has GPIO
buttons in addition to the OLED display, opening up opportunities for small
tool and UI development. The goal of this project is to develop a library
for controlling the bonnet, and a method for sending the display information
to a client for external display, such as a web browser.

Having duplex communication also opens up the possibility of having the client
draw on the display.

## System Level Block Diagram

![final project hardware diagram](https://github.com/cu-ecen-aeld/final-project-TheDavo/blob/main/docs/assets/hardware_system_diagram.drawio.png)

## Software Development
To send the display information over, a server and client setup used in the
class will be used. Sockets are used for this communication.

An event management system is used for managing when to display updates to
the screen, and how to handle time ticks and user input for the example
codes.

## Software State Diagram

![final project high-level software diagram](https://github.com/cu-ecen-aeld/final-project-TheDavo/blob/main/docs/assets/software_state_diagram.drawio.png)

Drawing the information to the SSD1306 display is done using my own library.

# Target Build System

This project will use the Yocto build system.
This project uses Yocto because many job listings for Linux embedded roles
highlight Yocto as something to be familiar with as part of the job.

Existing meta layers
 - openembedded 
 - meta-raspberrypi

Custom meta layers
 - meta-bonnetmirror

# Hardware Platform

 - Raspberry Pi 4 Model B Rev 1.4
 - Adafruit OLED Bonnet

# Open-Source Projects Used

Display and user control:
 - `libgpiod`
 - `adafruit-oled-bonnet`
 - - personal library for controlling the Adafruit OLED bonnet

TUI:
The Bubbletea framework is used to create the TUI for rendering the SSD1306 display data
 - `charmbracelet/bubbletea`
 - `charmbracelet/lipgloss`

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
 - Golang
 - - TUI development

# Shared Material

# Source Code Organization

The source code will be split depending on implementation and build. Implementation code will be stored under [my GitHub account](https://github.com/TheDavo). Yocto and build system related content will be stored in [the project's repository](https://github.com/cu-ecen-aeld/final-project-TheDavo).

For the implementation, there will be multiple repos that will be used:
 - [bonnetmirror](https://github.com/TheDavo/bonnetmirror)
 - - Final project implementation repository
 - [bonnetmirror_client](https://github.com/TheDavo/bonnetmirror_client)
 - - Client-side TUI that mirrors the OLED display
 - [adafruit-oled-bonnet](https://github.com/TheDavo/adafruit-oled-bonnet)
 - - Driver for controlling the SSD1306 display and GPIO buttons

# Schedule Page

This is a solo-dev project, with Davit being the project lead and developer.

[Issues Overview](https://github.com/users/TheDavo/projects/1/views/1)

[Schedule Overview](https://github.com/cu-ecen-aeld/final-project-TheDavo/wiki/Schedule-Overview)

# Future Efforts

Aside from the Yocto image side of things, there are updates that `bonnetmirror` could use
that I would enjoy working on:

1. Two-way communication (allow client to send "GPIO" commands) server <--> client
2. Create `bonnetmirror` struct/object so that the setup is easier
3. UI icons to show connection status between server and client

# Video, Challenges, and Lessons Learned

The video demonstrates the ability to run the `bonnetmirror` command from the Raspberry Pi 4 Yocto
image, connect via a TUI from the client, and show the display data on the client's terminal.

[OneDrive Video Link](https://o365coloradoedu-my.sharepoint.com/:v:/g/personal/dakh1002_colorado_edu/ERujdQnbW6ZLrXffkrJWFU8BpQxVre75QOlgrvLTvftLhw)

More in-depth discussion can be found on the wiki page: [video, challenges, and lessons learned](https://github.com/cu-ecen-aeld/final-project-TheDavo/wiki/Video,-Challenges,-and-Lessons-Learned).
