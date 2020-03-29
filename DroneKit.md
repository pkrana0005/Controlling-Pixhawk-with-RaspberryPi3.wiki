# DroneKit API

![](https://github.com/pkrana0005/Controlling-Pixhawk-with-RaspberryPi3/blob/master/Images/09.jpg)


## Installing DroneKit on RPi
### Installation
DroneKit-Python are installed from pip on all platforms.

On RPi you will first need to install pip and python-dev:

Open terminal and run:

`sudo apt-get install python-pip python-dev`

`pip is then used to install dronekit`

`sudo pip install dronekit`

To install DroneKit-Python dependencies (most of which will already be present from when you installed MAVProxy) and set DroneKit to load when MAVProxy starts:

`sudo apt-get install python-pip python-dev python-numpy python-opencv python-serial python-pyparsing python-wxgtk2.8 libxml2-dev libxslt-dev`

`sudo pip install droneapi`

`echo "module load droneapi.module.api" >> ~/.mavinit.scr`


### DroneKit-SITL
**SITL Runner for DroneKit.**
**Overview**

The ArduPilot SITL (Software In The Loop) simulator allows you to simulate an ArduPilot based autopilot and communicate with it using MAVLink over the local IP network.

DroneKit-SITL is the fastest and easiest way to run SITL on Windows, Linux, or MAC OSX. It is installed from Python’s pip tool on all platforms, and provides a few simple commands to run pre-built vehicle binaries that are appropriate for the host operating system (downloading them if needed). You can even use it to run binaries you've build locally.

The tool is used extensively by DroneKit projects to test DroneKit apps and example code.

### Note
> DroneKit-SITL currently only supplies x86 binaries for Mac, Linux and Windows. **You can't run it on ARM platforms like RaPi**. So you need to install it on Windows,Mac,Linux,etc.  Installing DroneKit SITL alone will not work you need to install DroneKit API ,mavProxy as well.

### Installing DroneKit SITL, DroneKit and MAV Proxy on Windows OS

To install DroneKit SITL,etc, we need Python’s pip tool,so make sure you have installed latest Python software, pip tool automatically gets installed with it.

Now open the command prompt (terminal)  in windows  and type 

Install using pip (recommended):

`sudo pip install future`

`sudo pip install pymavlink`

`sudo pip install mavproxy`

`Sudo pip install dronekit`

`sudo pip install dronekit-sitl`

The **-UI** or **--upgrade --ignore-installed** flags can be added to the commands to update an existing installation to the latest version.

### Usage
List of available commands:

  `dronekit-sitl --list`

 `dronekit-sitl --reset`

  `dronekit-sitl <copter(-version)> [parameters]`

  `dronekit-sitl <plane(-version)> [parameters]`

  `dronekit-sitl <rover(-version)> [parameters]`

  `dronekit-sitl <solo(-version)> [parameters]`

  `dronekit-sitl /path/to/local/binary [parameters]`

The **--list commmand** is used to display the available build versions (e.g. copter-3.4-dev).

The -h parameter can be passed in the command above to list all the parameters to the build (these are reproduced below).

**Option	Description**

`--h`:	Help (display help for the build - i.e. these parameters)

`--home HOME`:	Set home location (lat,lng,alt,yaw)

`--model MODEL`:  Set simulation model

`--wipe`:  Wipe eeprom and dataflash

`--rate RATE`:  Set SITL framerate

`--console`:	Use console instead of TCP ports

`--instance N`:	Set instance of SITL (adds 10*instance to all port 
numbers)

`--speedup SPEEDUP`:	Set simulation speedup

`--gimbal`:	Enable simulated MAVLink gimbal

`--autotest-dir`:  DIR set directory for additional files

**Examples**

The following command might be used to start SITL for build of **copter-3.3**:

`dronekit-sitl copter-3.3 --home=-35.363261,149.165230,584,353`

SITL starts and waits for **TCP connections** on **127.0.0.1:5760**.

 In a second terminal you can spawn an instance of MAVProxy to forward messages to **UDP** ports **127.0.0.1:14550** and **127.0.0.1:14551** (in the same way as sim_vehicle.sh):

`mavproxy.py --master tcp:127.0.0.1:5760 --sitl 127.0.0.1:5501 --out 127.0.0.1:14550 --out 127.0.0.1:14551`


**Ardupilot versions available**

You can get the available vehicle builds using the command:

`dronekit-sitl --list`

You can also view the pre-compiled Ardupilot Copter, Plane and Rover binaries at the links below:



|     Platform  |	                          List                                         |
| ------------- | ---------------------------------------------------------------------------- |
|     Copter    |	http://dronekit-assets.s3-website-us-east-1.amazonaws.com/sitl/copter/ |

|     Plane     |	http://dronekit-assets.s3-website-us-east-1.amazonaws.com/sitl/plane/  |
 
|     Rover     |	http://dronekit-assets.s3-website-us-east-1.amazonaws.com/sitl/rover/  |

|     Solo      |	http://dronekit-assets.s3-website-us-east-1.amazonaws.com/sitl/solo/   |





### DroneKit real-time simulation:-


Now lets do simulation of a Python code using DroneKit-SITL on Windows OS. For this test we need a python script to test in RPi. You can download a verified script from my GitHub repo using this link :

[https://github.com/pkrana0005/Controlling-Pixhawk-with-RaspberryPi3/blob/master/takeoff_and_land_code_by_Dennis/takeoff_and_land.py](takeoff_and_land.py)

Download “**QGroundControl**” app in your android device from **Google PlayStore**.

Follow the following steps in cmd prompt (terminal) in Windows :

**Step 1 :- ** The following command is used to start SITL for build of copter-3.3:

`dronekit-sitl copter-3.3 --home=-35.363261,149.165230,584,353`


Where **-35.363261** is **Latitude**, **149.165230** is **Longitude**, **584** is **Altitude**, **353** is **yaw**. SITL starts and waits for **TCP connections** on **127.0.0.1:5760**

**Step 2 :-** In a second terminal you can spawn an instance of MAVProxy to forward messages to **UDP** ports **127.0.0.1:14550** and **127.0.0.1:14551** :



Where **127.0.0.1** is** ip address** and **5760** is  **port  of Windows OS device** (generally it is same for all), **192.168.49.100** is **ip address** and **14550** is **port of the mobile running QGroundControl android app**, **192.168.49.102** is **ip address** and **14550** is **port of RaspberryPi**

Running this cmd line will start mavproxy, and forward information of simulator to the two **udp connected devices**.

**Now,running a python code kept in RPi to do its simulation.**

Open folder containing the downloaded python script, and open LX terminal in that location and type:- 

  `python takeoff_and_land.py --connect “udp:192.168.49.102:14550”`

Where **192.168.49.102** is **ip address** and **14550** is **port of RPi**, and **takeoff_and_land.py** is the name of the python script that we require to run and test. 

**Congrats! You have successfully performed the simulation.**

Now, as we have tested the python script for its behaviour in simulation and found to be suitable for practical application, so we will implement on Drone.

### DroneKit real-time execution on Drone:-

**Step 1 :- ** Open folder containing the downloaded python script, and open LX terminal in that location and type:- 

 `python takeoff_and_land.py --connect /dev/ttyS0`

Where **/dev/ttyS0** is the **port of RPi** where the flight controller is connected, and “**takeoff_and_land.py**” is the name of the python script that we require to run. 

Immediately after this, execution will start. 

**Congrats! You have successfully performed the testing.**





















**Understanding the python scripts:-** 

**1.**	import argparse : 
 
The argparse module makes it easy to write user-friendly command-line interfaces. The program defines what arguments it requires, and argparse will figure out how to parse those out of sys.argv. The argparse module also automatically generates help and usage messages and issues errors when users give the program invalid arguments.

> Please contribute to this doc by adding to this section


**Notes:- for troublshooting**


**Re:** Serial port via USB port
●	**Quote**

I tend to be very brute force with stuff like this. I do a "ls /dev/tty*", with the device unplugged. Then plug the device in and repeat the ls command. The difference in the two lists should be your device, and usually shows up as ttyUSB0 or ttyACM0 (or in your case, may be a ttyAMA0). BTW, If you already had a serial device connected, it may be named something like ttyAMA0, so your new device would then be called ttyAMA1. 

**Answer:**

You can also do a "`ls /dev/serial/by-*`" and look for a reference to the device you are using. If this works, you could add this to your python script to parse the output and auto find the correct serial port.

1)	dmesg | grep tty



**Automation using Python :**

**Connecting to a vehicle :**

https://dronekit-python.readthedocs.io/en/latest/guide/connecting_vehicle.html#get-started-connect-string`


`from dronekit import connect`

**# Connect to the Vehicle  ttyAMA0 is the serial port on Raspberry Pi**

vehicle = connect('/dev/ttyAMA0', wait_ready=True, baud=38400)  

 #Choose the Correct baudrate explicily

#If wronng Baudrate given timeout error occurs

#Pi4 is able to connect using 38400 others were not working while testing

Vehicle state and settings:

https://dronekit-python.readthedocs.io/en/latest/guide/vehicle_state_and_parameters.html

**Setting attributes:**

The Vehicle.mode, Vehicle.armed , Vehicle.airspeed and Vehicle.groundspeed, attributes can all be “directly” written (Vehicle.home_location can also be directly written, but has special considerations that are discussed below).

These attributes are set by assigning a value:

#disarm the vehicle

`vehicle.armed = False`

#set the default groundspeed to be used in movement commands

`vehicle.groundspeed = 3.2`
