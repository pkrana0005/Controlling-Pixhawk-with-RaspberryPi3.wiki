# Welcome to the Controlling-Pixhawk-with-RaspberryPi3 wiki!

## Communicating with Raspberry Pi_3_B+ via MAVLink
This page explains how to connect and configure a Raspberry Pi (RPi) 3 B+ so that it is able to communicate with a Pixhawk flight controller using the MAVLink protocol over a serial connection. This can be used to perform additional tasks such as image recognition which simply cannot be done by the Pixhawk due to the memory requirements for storing images.

### Connecting the Pixhawk and RPi
![](https://github.com/pkrana0005/Controlling-Pixhawk-with-RaspberryPi3/blob/master/Images/01.jpg)

Connect the Pixhawk’s **TELEM2 port** to the **RPi’s Ground**, **TX** and **RX** pins as shown in the image above. in functions can be found here.
The RPi can be powered by connecting the red **V+ cable** to the **+5V pin**(as shown above) or from USB in (for example, using a separate 5V BEC hooked up to the USB power).

### Tip
> Powering via USB is recommended as it is typically safer - because the input is regulated. If powering via USB, do not also connect the +5V pin as shown (still connect common ground) 

### Setup the RPi
The easiest way to setup the RPi is to flash one of the existing APSync images:
●* 	purchase a formatted 8GB or 16GB SD card (16GB is better because some 8GB cards will not be quite large enough to fit the image) and insert into your laptop/desktop computer’s SD card slot
●* 	download the latest image from firmware.ardupilot.org. Look for the file starting with “apsync-rpi”.
●* 	extract the image. On Windows you may use 7-zip.
●* 	For Windows download and install Win32DiskImager and follow the instructions here.
●* 	For Linux follow these instructions.
●* 	For Mac follow these instructions.

### Note

> When extracting the contents of the compressed file on Mac you may get into an infinite loop of extraction (.xz to .cpgz and vice versa) using the default Archiver. In order to correctly extract the .img file you will need to use the Unarchiver (http://unarchiver.c3.cx/unarchiver).> 

### Setting up the Pixhawk

Connect to the Pixhawk with a ground station (i.e. Mission Planner) and set the following parameters:
●	> SERIAL2_PROTOCOL = 1>  (the default) to enable MAVLink on the serial port.
●	> SERIAL2_BAUD = 921>  so the Pixhawk can communicate with the RPi at 921600 baud.
●	> LOG_BACKEND_TYPE = 3>  if you are using APSync to stream the dataflash log files to the RPi

### Connecting to RPi with an SSH/Telnet client

### Note

> These steps assume that you have set-up your RPi so that it is running Raspbian. These instructions are not required if you are using APSync as described above.> 

To avoid the requirement to plug a keyboard, mouse and HDMI screen into your RPi it is convenient to be able to connect from your Desktop/Laptop computer to your RPi using an SSH/Telnet client such as PuTTY.
1.	Connect the RPi to your local network by one of the following methods:
○	Connecting an Ethernet LAN cable from the RPi board to your Ethernet router, or
○	Use a USB dongle to connect your RPi to the local wireless network, or
○	Connect the Ethernet LAN cable between the RPi and your desktop/laptop computer. Open the control panel’s Network and Sharing Center, click on the network connection through which your desktop/laptop is connected to the internet, select properties and then in the sharing tab, select “Allow other networks to connect through this computer’s Internet connection”

2.	Determine the RPi’s IP address:
○	If you have access to the RPi’s terminal screen (i.e.you have a screen, keyboard, mouse connected) you can use the `/sbin/ifconfig` command.

![](https://github.com/pkrana0005/Controlling-Pixhawk-with-RaspberryPi3/blob/master/Images/02.jpg)

○	If your Ethernet router has a web interface it may show you the IP address of all connected devices
3.	Connect with Putty:
![](https://github.com/pkrana0005/Controlling-Pixhawk-with-RaspberryPi3/blob/master/Images/03.jpg)

If all goes well you should be presented with the regular login prompt to which you can enter the username/password which defaults to pi/raspberry

### Install the required packages on the Raspberry Pi

Log into the RPi board (default username password is pi/raspberry) and check that its connection to the internet is working:
`ping google.com`

If the first fails then there is a problem with the internet.
![](https://github.com/pkrana0005/Controlling-Pixhawk-with-RaspberryPi3/blob/master/Images/04.jpg)

After the internet connection is confirmed to be working install these packages:

`sudo apt-get update    #Update the list of packages in the software center`
`sudo apt-get install screen python-wxgtk2.8 python-matplotlib python-opencv python-pip python-numpy python-dev libxml2-dev libxslt-dev python-lxml`
`sudo pip install future`
`sudo pip install pymavlink`
`sudo pip install mavproxy`

### Note

> The packages are mostly the same as when setting up SITL. Reply Reply ‘y’ when prompted re additional disk space.> 

### Disable the OS control of the serial port

Use the Raspberry Pi configuration utility for this.
Type:
`sudo raspi-config`

And in the utility, select “Advanced Options”:
![](https://github.com/pkrana0005/Controlling-Pixhawk-with-RaspberryPi3/blob/master/Images/05.jpg)

> RasPiConfiguration Utility: Serial Settings: Advanced Options> 

And then “Serial” to disable OS use of the serial connection:
![](https://github.com/pkrana0005/Controlling-Pixhawk-with-RaspberryPi3/blob/master/Images/06.jpg)

### Note

> In the latest Rapbian Stretch, these settings will be found in “**Interfacing Options**”

You may **disable** the > serial login shell>  and keep > serial interface>  **enabled**
Reboot the Raspberry Pi when you are done.> 

### Testing the connection

To test the RPi and Pixhawk are able to communicate with each other first ensure the RPi and Pixhawk are powered, then in a console on the RPi type:

`sudo -s`
`mavproxy.py --master=/dev/ttyS0 --baudrate 921600 --aircraft MyCopter`

### Note

> For Raspberry Pi 3B+, the bluetooth module occupied uart serial port. To disable the bluetooth, add dtoverlay=pi-disable-bt and enable_uart=1 at the end of /boot/config.txt. Once MAVProxy has started you should be able to type in the following command to display the ARMING_CHECK parameters value> 

`param show ARMING_CHECK`
`param set ARMING_CHECK 0`
`arm throttle`
![](https://github.com/pkrana0005/Controlling-Pixhawk-with-RaspberryPi3/blob/master/Images/07.jpg)

### Note

> If you get an error about not being able to find log files or if this example otherwise doesn’t run properly, make sure that you haven’t accidentally assigned these files to another username, such as Root.> 

Entering the following at the Linux command line will ensure that all files belong to the standard Pi login account:
`sudo chown -R pi /home/pi`



## UAV MAVProxyConfiguration

This section contains topics showing how to query and set vehicle configuration.
●	Arming and Disarming
●	Waypoints
●	Geofence
●	Rally Points
●	Parameters
●	Flight Modes
●	Calibration
●	System Commands

### Arming and Disarming
The UAV can be remotely armed and disarmed.
**Arming**
The APM can be armed by:
`arm throttle`

**Disarming**
The APM can be disarmed by:
`disarm`

**Safety Switch**
The safety switch can be remotely turned on and off via:
`arm safetyon`
`arm safetyoff`

**Arming Checks**
The individual arming checks can be enabled or disabled as per:
`arm check X`
`arm uncheck X`

Where X can be: all, baro, compass, gps, ins, params, rc, voltage, battery, airspeed, logging, switch, gps_config

**Waypoints**

MAVProxy includes a few commands for managing waypoints. These can be entered via the command line or via the menu bar of the GUI console.

**wp list**

View the currently loaded waypoints on the APM.

**wp load**

Load a new set of waypoints from file.
wp load filename.txt

**wp save**

Save the set of current waypoints to file.
`wp save filename.txt`

**wp clear**

Delete all waypoints from the PIXHAWK. It is not recommended to do this during an AUTO mission.

**wp update**

Similar to wp load, except only a single specified waypoint is loaded.
`wp update filename.txt 6`

**wp move**

Move a specific waypoint to a new location. When entered, a new location can be selected on the map window. If a DTED map is available, the AGL height of the waypoint will be maintained. This requires the map module to be loaded.
`wp move 6`

**wp loop**

Closes the loop on a mission, allowing the PIXHAWK to repeat a mission.

`wp remove`

**Remove a specific waypoint from the mission.**
`wp remove 6`

**wp set**

The the specified waypoint as the current waypoint. The mission will be run from this waypoint onwards. If the APM is running in AUTO mode, it will go to this waypoint immediately.
`wp set 6`

**wp undo**

Reverts the last waypoint change or edit. Only the last change made via the wp command can be undone.
`wp undo`

**Using a GUI**

The map module includes methods for viewing and editing waypoints on a map.

**Geofence**

The geofence represents a hard limit to where the UAV will not fly beyond. It is useful for preventing runaway UAVs (barring other software/hardware issues). If it breaches the fence the failsafe will be activated, returning it to the home point.

It is represented as an arbitrary polygon of waypoints around the flying area in the fixed-wing PIXHAWK. In Arducopter, it is a radius and altitude parameter(s) representing a cylinder around the flying area.
A fence menu is available on the GUI console.

**fence list**

View the currently loaded geofence on the APM.

**fence load**

Load a new set of geofence coordinates from file.
`fence load filename.txt`

**fence save**

Save the set of current geofence coordinates to file.
`fence save filename.txt`

**fence draw**

Draw the geofence on the map (if loaded).

**fence enable**

Enable the geofence failsafe.

**fence disable**

Disable the geofence failsafe.

**fence clear**

Deletes all geofence coordinates.

**fence move**

Move a specific fence coordinate to a new location. When entered, a new location can be selected on the map window. This requires the map module to be loaded.
fence move 6

**fence remove**
Remove a specific geofence coordinate.
`fence remove 6`

**Rally Points**

Rally points are a list of home points for the APM. On entering a failsafe mode (and the parameters are set to return home) the APM will fly the UAV to the nearest rally point. Note that a maximum of 5 rally points are supported per PIXHAWK.

This is useful during long range flights, where it would be safer for the UAV to return to a closer home point rather than flying all the way back to the original home point.
A rally menu is available on the GUI console.

**rally list**

View the currently loaded rally points on the APM.

**rally load**

Load a new set of rally points from file.
`rally load filename.txt`

**rally save**

Save the set of current rally points to file.
`rally save filename.txt`

**rally clear**

Delete the rally points from the APM.

**rally move**

Move a specific rally point to a new location. When entered, a new location can be selected on the map window. This requires the map module to be loaded.
`rally move 6`

**rally add**

Add a new rally point. When entered, a location can be selected on the map window. This requires the map module to be loaded.

**rally remove**

Remove a specific rally point.
`rally remove 6`

**rally land**

Command the APM to land from a rally point. See this DIYDrones article for full details.
`rally land`

### Parameters

Parameters refer to the settings and configuration of the APM. The following commands can be used to view and change the parameters:

Any specific parameter can be tab-completed. Otherwise, a list of possible parameters is shown.

**param show**

View all current parameters on the APM.

**param set**

Change a specified parameter to a particular value.
`param set FLTMODE1 9`

**param save**

Save all current parameters on the APM to file.
`param save filename.parm`

**param load**

Load parameters from file to the APM. Only the parameters in the file will be overwritten.
`param load filename.parm`

**param diff**

View the differences between the parameters in a file and what is currently on the APM.
`param diff filename.parm`

**Wildcards**

Any of the above commands can be filtered by using wildcards, if only a particular subset of parameters needs to be manipulated.
`param show FLTMODE*`
`param load RC1*`

**param download**

Downloads the parameter definitions from the Internet and into a local cache.
`param download`

**param help**

Shows further information (usage, notes) of the specified parameter.
`param help FLTMODE1`

### Flight Modes

Flight modes can be directly entered on the command line. This will send the appropriate command to the APM. Use > mode n>  to change mode, where n is the desired mode. To get a list of available modes, enter > mode> .

**mode auto**

Enter AUTO mode, starting with the first waypoint.

**mode loiter**

Enter LOITER mode around the UAV’s current position.

**mode rtl**

Enter Return to Launch mode.

**mode manual**

Enter manual mode. On Arducopter this is equivalent to > STABILIZE mode> 

**mode fbwa**

Enter Fly By Wire A mode. Applicable on fixed wing APM’s only.

**land**

Enter > LAND mode> . Note this is only applicable on fixed wing APM’s.

A specific mode is guided. By entering guided alt (where alt is the desired altitude), the user can the select a point on the map window and the UAV will immediately begin flying towards that point.

**guided**

Fly to the last clicked point on the map, or specified longitude and latitude. Requires an altitude: > guided ALTITUDE>  or > guided LAT LON ALTITUDE> 

**Calibration**

There are several commands to calibrate the various sensors on the APM:

**accelcal**

Initiates the accelerometer calibration routines. This is the “place the UAV on it’s left side…” routine.

**accelcalsimple**

Does a simple pre-flight accelerometer calibration

**gyrocal**

Initiates the gyro calibration routines.

**calpress**

Initiates the pressure sensor calibration routines.

**compassmot**

Initiates the magnetometer/motor interference calibration routines.

**level**

Do a levelling routine on a multicopter.

**rccal**

Perform calibration of the RC input channels.

**ground**

Performs a full ground start. This includes gyro and pressure sensor calibration. It is automatically performed when the APM receives an arming command.

**magcal**

Magnetometer (compass) calibration to account for any soft-iron sources on the UAV.

**ahrstrim**

Do a >AHRS trim>

### System Commands

There are a number of overall system and miscellaneous commands:

`reboot`
Reboots the APM.

`setup`
Goes into the setup (CLI) mode of the APM.

`rc`

Override a RC (input) channel. This value remains in effect until a value of 0 is set. Uses the form of rc chan value. Use all to set a global value for all RC channels.
> rc 1 1000
rc all 0> 

`time`
Displays the current time from the autopilot, if supported. The time in brackets is the ground station time.

`script`
Runs a text file containing MAVProxy commands, much like the Startup Scripts.

`shell`
Run a shell command.

`status`
Shows the latest packets received from the autopilot. Useful for reading the state of the UAV.

`exit`
Exits MAVProxy.

### Note
> This requires the “requireexit” option to be true in order to work. This can be done via the following command:> 

`set requireexit True`

Whenever the RPi connects to the Pixhawk, three files will be created in the > /home/pi/MyCopter/logs/YYYY-MM-DD>  directory:

●	`mav.parm` : a text file with all the parameter values from the Pixhawk

●	`flight.tlog` : a telemetry log including the vehicles altitude, attitude, etc which can be opened using the mission planner (and a number of other tools)

●	`flight.tlog.raw` : all the data in the .tlog mentioned above plus any other serial data received from the Pixhawk which might include non-MAVLink formatted messages like startup strings or debug output.

If you wish to connect to the MAVProxy application that has been automatically started you can log into the RPi and type:
`sudo screen -x`

To learn more about using MAVProxy please read the MAVProxy documentation.

It is also worth noting that MAVProxy can do a lot more than just provide access to your Pixhawk. By writing python extension modules for MAVProxy you can add sophisticated autonomous behaviour to your vehicle. A MAVProxy module has access to all of the sensor information that your Pixhawk has, and can control all aspects of the flight. To get started with MAVProxy modules please have a look at the existing modules in the MAVProxy source code.

## Connecting with the Mission Planner

The Pixhawk will respond to MAVLink commands received through Telemetry 1 and Telemetry 2 ports (see image at top of this page) meaning that both the RPi and the regular ground station (i.e. Mission planner, etc) can be connected. In addition it is possible to connect the Mission Planner to the MAVProxy application running on the RPi Primarily this means adding an `--out <ipaddress>:14550` to the MAVProxy startup command with the being the address of the PC running the mission planner. On windows the ipconfig can be used to determine that IP address. On the computer used to write this wiki page the MAVProxy command became:
`mavproxy.py --master=/dev/ttyS0 --baudrate 921600 --out 192.168.49.102:14550 --aircraft MyCopter`

Connecting with the mission planner is shown below:

![](https://github.com/pkrana0005/Controlling-Pixhawk-with-RaspberryPi3/blob/master/Images/08.jpg)

