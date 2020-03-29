# Welcome to the Controlling-Pixhawk-with-RaspberryPi3 wiki!

## Communicating with Raspberry Pi_3_B+ via MAVLink
This page explains how to connect and configure a Raspberry Pi (RPi) 3 B+ so that it is able to communicate with a Pixhawk flight controller using the MAVLink protocol over a serial connection. This can be used to perform additional tasks such as image recognition which simply cannot be done by the Pixhawk due to the memory requirements for storing images.
Connecting the Pixhawk and RPi
![](https://github.com/pkrana0005/Controlling-Pixhawk-with-RaspberryPi3/blob/master/Images/01.jpg)

Connect the Pixhawk’s TELEM2 port to the RPi’s Ground, TX and RX pins as shown in the image above. in functions can be found here.
The RPi can be powered by connecting the red V+ cable to the +5V pin (as shown above) or from USB in (for example, using a separate 5V BEC hooked up to the USB power).
Tip
Powering via USB is recommended as it is typically safer - because the input is regulated. If powering via USB, do not also connect the +5V pin as shown (still connect common ground).
Setup the RPi
The easiest way to setup the RPi is to flash one of the existing APSync images:
●	purchase a formatted 8GB or 16GB SD card (16GB is better because some 8GB cards will not be quite large enough to fit the image) and insert into your laptop/desktop computer’s SD card slot
●	download the latest image from firmware.ardupilot.org. Look for the file starting with “apsync-rpi”.
●	extract the image. On Windows you may use 7-zip.
●	For Windows download and install Win32DiskImager and follow the instructions here.
●	For Linux follow these instructions.
●	For Mac follow these instructions.
Note
When extracting the contents of the compressed file on Mac you may get into an infinite loop of extraction (.xz to .cpgz and vice versa) using the default Archiver. In order to correctly extract the .img file you will need to use the Unarchiver (http://unarchiver.c3.cx/unarchiver).
Setting up the Pixhawk
Connect to the Pixhawk with a ground station (i.e. Mission Planner) and set the following parameters:
●	SERIAL2_PROTOCOL = 1 (the default) to enable MAVLink on the serial port.
●	SERIAL2_BAUD = 921 so the Pixhawk can communicate with the RPi at 921600 baud.
●	LOG_BACKEND_TYPE = 3 if you are using APSync to stream the dataflash log files to the RPi
Connecting to RPi with an SSH/Telnet client
Note
These steps assume that you have set-up your RPi so that it is running Raspbian. These instructions are not required if you are using APSync as described above.
To avoid the requirement to plug a keyboard, mouse and HDMI screen into your RPi it is convenient to be able to connect from your Desktop/Laptop computer to your RPi using an SSH/Telnet client such as PuTTY.
1.	Connect the RPi to your local network by one of the following methods:
○	Connecting an Ethernet LAN cable from the RPi board to your Ethernet router, or
○	Use a USB dongle to connect your RPi to the local wireless network, or
○	Connect the Ethernet LAN cable between the RPi and your desktop/laptop computer. Open the control panel’s Network and Sharing Center, click on the network connection through which your desktop/laptop is connected to the internet, select properties and then in the sharing tab, select “Allow other networks to connect through this computer’s Internet connection”

2.	Determine the RPi’s IP address:
○	If you have access to the RPi’s terminal screen (i.e.you have a screen, keyboard, mouse connected) you can use the /sbin/ifconfig 

![](https://github.com/pkrana0005/Controlling-Pixhawk-with-RaspberryPi3/blob/master/Images/02.jpg)