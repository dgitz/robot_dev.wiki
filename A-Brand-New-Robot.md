So you're making a brand new robot!  Depending on what you're doing, here's a good start for resources/information.  This guide is designed to get your feet off the ground quickly and cheaply.  Here are some basic assumptions:
* You DON'T have a 3D Printer.  I have a couple.  If you have one that can help.  If not it shouldn't stop you.
* Software Development Skills/Experience:  Some people like to write in Python, Java, whatever.  I'm a C++ guy, and I think most robots should be built in C++.  There are certainly times where Python (insert any other language) are reasonable choices for software on a robot, but in my experience, C++ is just a better approach where possible.  I am by no means a C++ expert, and I don't think you should have to be one either.

# Basic 2/4WD Drivetrain with an existing Chassis
Think: Hacking on top of a R/C Car that you already have.  Here's what you'll need:
## Chassis

## Power
- Most R/C Cars will have some form of battery (LiPo or NiMh).  The voltage/current rating can vary wildly.  Usually you will need some form of voltage/power converters.  You will definitely need a stable 5V converter (input voltage rating of converter should cover the R/C Car battery voltage) and the current output should match all your intended devices with a nice margin.  Bear in mind, a Raspberry Pi (depending on model) may require 3 Amps of current all by itself.  You can always connect multiple power converts to one supply, as long as you don't connect their voltage outputs together anywhere.  Some devices will also require 3.3V, so watch out for that.  A lot of devices are VERY specific to their voltage requirements, be very careful to meet their power requirements (not too much, not too little, etc).  These requirements are *always specified for the device.  (*If not specified, don't use them!).  You've been warned.

Here are some good power supply converters:

## Controls
- Most R/C Cars (unless they are fancy) use cheap motors/motor controllers to drive their outputs.  Usually they are just forward/reverse/off (i.e. not proportional).  

## Processors

## Communicaions