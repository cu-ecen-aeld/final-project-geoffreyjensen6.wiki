# Overview
This page provides an overview of Geoffrey Jensen's contribution to the AESD Final Project
# Video Outline
See https://drive.google.com/file/d/1tzT1lsor9FgKLhWYaUenzvxWnC3pqcsa/view?usp=drive_link for final project video demonstration. 

The video demonstrates:
* Startup (both Daemon and launching from terminal) and calibration procedure of the spice rack.
* TCP socket connection to query the spice rack for updated spice levels
* Removal/Replacement of spices and respective updates to files

# Challenges
My most difficult challenges when implementing this project were the following:
* The biggest challenge in Sprint 1 was understanding how exactly to get all the hardware to communicate with each other. I knew there was a driver available for the HX711 ADC but the device tree overlay piece was foreign to me and very confusing initially. There are lots of resources online for it but it seems there is an older and newer notation and it seems to be a wide mix out there. It didn't help me that most resources talk about applying the device tree overlay in Uboot using the "fdt apply" command and that wasn't a valid option for the Uboot version I began with. Then after updating Uboot to a newer version, it resolved my ability to use the device tree overlay but when I tried to boot automatically it wasn't working because Uboot switched from using the uEnv.txt to boot.scr a few years ago. So all these things combined just made it very difficult to finally get the communication working between Linux and ADC device. 
* Biggest challenge in Sprint 2 was creating the device driver for the FSR network. I was not familiar with platform device drivers and so I had to do some reading out of MELP and online to get a better understanding. 
* Finally the biggest challenge in Sprint 3 was the issues I faced with segmentation faults due to a poor implementation of my storage function from Sprint 2. I spent many hours getting GDB onto the Beaglebone and then Valgrind just trying to debug my issues. I was stepping through code and looking at each byte of memory to analyze what was going on. It was definitely a painful experience. In the end I found my issue and created a much cleaner implementation to move forward with and never had these issues again.
# Lessons Learned
The most important topics I learned from this project were:
* I learned a lot about how to enable communications between hardware and software in Linux on this project
* Learned to always check the dates on articles or forums when looking for help online. Things change over time and you need to make sure you are reading stuff that is still relevant and not an old way of doing things
