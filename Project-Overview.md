# Overview
This project is intended to provide a smart spice rack implementation for a household. The motivation behind this project came from personal experiences I have had. In my household I do a lot of cooking and find when meal planning every week it is easy to forget to check whether I have enough of the spices I need to make certain recipes. The idea is for this project to provide a way monitor spice levels and allow you to send a simple query to determine if you need to pick up any more spices before you go to the grocery store next. This hopefully can help avoid the situations where you run out in the middle of cooking and have to make that annoying additional trip to the grocery store. This project will use many of the concepts we learned over the Advanced Embedded Linux Development series. It will utilize the Beaglebone black as the embedded Linux system which will perform the monitoring of the spice levels through a weight sensor which will communicate with Beaglebone. There will be a user space application which collects the data from the driver and organizes it. When user queries for the information the user space application will transmit it.
![image](https://github.com/cu-ecen-aeld/final-project-geoffreyjensen6/assets/123145400/019d2149-a084-4f67-b7ba-d65d0092b721)



# Target Build System
The target build system for this project will be Buildroot.

# Hardware Platform
The hardware platform that will be used for this project is a single Beaglebone Black device. The Hardware has been sourced by myself and support for the build platform is provided by the course Wiki (https://github.com/cu-ecen-aeld/buildroot-assignments-base/wiki/Beaglebone-Black-Hardware-Support) since this device is in the list of supported hardware. 

# Open Source Projects Used
I will utilize the Linux driver for the HX711 ADC device which is included with the Linux kernel source code and just needs to be included in the configuration. No additional open source code or projects are planned for use at this time. 

Link to HX711.c Source file in Linus Torvalds git: https://github.com/torvalds/linux/blob/master/drivers/iio/adc/hx711.c

Link to HX711 Device Tree Format: https://github.com/torvalds/linux/blob/master/Documentation/devicetree/bindings/iio/adc/avia-hx711.yaml

# Previously Discussed Content
Previously course content utilized in this project is primarily some of the code from the aesdsocket implementation assignments. This will help serve as the TCP socket server to handle requests from end user when a query is submitted.

Additionally some of the concepts that were covered through the course series that are included in this project include
* File I/O (Reading, Writing, Seeking)
* Timers
* Threading
* Mutexes
* Signals and Signal Handlers
* Sockets
* Daemons
* Device Driver Development, Loading, and Interactions
* Developing and including custom buildroot packages
* Bootloaders
* Device Trees

# New Content
The new content needed for this project that was not covered in the previous courses or this one is
* Working with GPIOs in Linux (both from a driver perspective and from /sys/class/gpio)
* Platform Device Drivers (Covered briefly in Chapter 9 of MELP)

# Shared Material
Will utilize https://github.com/cu-ecen-5013/buildroot-assignments-base repo from previous semesters and the information on this repo Wiki pages in order to create buildroot environment and get it working for the BeagleBone. It will not utilize any additional previous content at this time.

# Source Code Organization
Buildroot Repository will be hosted at https://github.com/cu-ecen-aeld/final-project-geoffreyjensen6

FSR Driver Repository is hosted at https://github.com/geoffreyjensen6/final-project-fsr-driver

Spice Rack Application Repository is hosted at https://github.com/geoffreyjensen6/final-project-spice-rack-app

## Team project members:
Product Owner: Geoffrey Jensen

Development Team: Geoffrey Jensen

Scrum Master: Dan Walkes and TAs

# Schedule Page
https://github.com/users/geoffreyjensen6/projects/1/views/1

# Student Video Demos
https://github.com/cu-ecen-aeld/final-project-geoffreyjensen6/wiki/Geoffrey-Jensen's-Final-Project-Video