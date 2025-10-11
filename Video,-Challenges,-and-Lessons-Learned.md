# Video Info and Demo

The video demonstration of BonnetMirror can be found here: [OneDrive link](https://o365coloradoedu-my.sharepoint.com/:v:/g/personal/dakh1002_colorado_edu/ERujdQnbW6ZLrXffkrJWFU8BpQxVre75QOlgrvLTvftLhw)

This is a solo project, so all of the lessons learned, and challenges are attributed to Davit.

## Outline of the Video

The video starts off highlighting the project and the block diagrams of the hardware and software
setups. Then, the video shows a ssh'd RaspberryPi4 running on a custom Yocto image, ready to run 
the `bonnetmirror` application. Once the application is running, the terminal user interface (TUI)
is started on the client side. Then the video showcases how the cursor, and therefore the
framebuffer data, is sent to the client side.

# Challenges

## `libgpiod` Dependency

Compiling the application showed many issues. When the `libgpiod` library was added to the image,
it came in by default to version `2.x.x`, which really became apparent during attempted compilation
of the `bonnetmirror` app. Issues such as missing struct information or wrong constants started
appearing, when previously developing on the RPi4 itself did not. After lots of digging it became
apparent that the RPi4 as the development tool had `libgpiod 1.6.3` instead. This led me to learn
how to append a recipe and downgrade the version for this application.

## `mcopy` When Attempting Image Baking

The RaspberryPi4 development target is running a 64-bit operating system, so it follows that the
image should also be that. However, when trying to `bitbake` the image using the `-64` bit version
of the OS, it failed at a crucial step of copying information over. At first this appears to be a
storage related issue, but even after clearing out the `/tmp/work` folder and restarting the process,
the issue came up. The workaround for this with my virtual machine and setup is to run the build
using `raspberrypi4` as the `MACHINE` instead.

## Yocto Debugging and Setup

There is a lot of outdated information online about how to set up something for Yocto, and even
I took the easier route of making my image work off the `local.conf` file in the `build` directory
instead of working on my own image (like we did in class!). The tutorials I followed for RPi setups
had so many ways of doing similar things which makes moving forward difficult as I do not know
exactly what I need to get a project running.

The official docs of Yocto are OK, but they definitely assume a good bit of knowledge from the user.
That is OK as building an image should require knowledge of the system that is being built, hence
the lesson learned below about dependency management.

# Lessons Learned

## Understand the Development Target

The dependency issue of `libgpiod` really showed that it is important to have versioning and
dependency management even for small projects like this. Other languages/systems have a `.lock`
files that show dependencies but since, in this case, the libs were installed on the system
I did not have immediate visibility of that.

## Changing Projects is OK

Initially I wanted to use the library for drawing on the SSD1306 to build a gauge cluster
setup for my car using an OnBoardDiagnostics reader, which had Bluetooth communication.
After spending nearly $100 dollars on various OBDII readers I simply could not get
the communication working (even using the Desktop version of the RPi to make my
life easier). I then had to understand the scope and intent of the class's project
better and understand that the two weeks I wasted meant I had to pivot to something
doable with the now-limited time I had. The `bonnetmirror` app still involves
server-client communication and the display library which makes it still a good
project for me.