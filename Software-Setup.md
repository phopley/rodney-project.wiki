# Instructions for installing the robot software
## Introduction
These steps will guide you through the process of installing and setting up the Rodney Robot software.

## Steps
### 1. Obtain and build the packages
The ROS rodney package is not only the main controlling package for the robot but it also includes some script files to help obtain and setup the other packages.
- [ ] Clone the git repositories by running the following commands to set up the git folder and to clone the packages.
```
$ mkdir -p ~/git
$ cd ~/git
$ git clone https://github.com/phopley/rodney.git
$ cd rodney/scripts
$ ./clonepackages.sh
```
- [ ] Create the catkin workspace with the following commands and check it builds successfully.
``` 
$ mkdir -p ~/rodney_ws/src
$ cd ~/rodney_ws/
$ catkin_make
```
- [ ]  Create symbolic links so that we can have more than one catkin workspace using the same set of files. Run the following commands.
```
$ cd ~/git/rodney/scripts
$ ./createlinks.sh
```
- [ ] Build the code with the following commands and check id builds successfully.
```
$ cd ~/rodney_ws/ 
$ catkin_make
```
### 2. Setup UDEV rules
The Rodney robot uses a number of serial ports to communicate with parts of the hardware. Some devices have common names which can be confusing when more than one device has the same name. We can avoid this uncertainty by adding some udev rules which will create a set of symbolic links.
- [ ] Run the following commands (in a new terminal) to run a script to set up the udev rules we require.
```
$ cd ~/rodney_ws/src/rodney/scripts
$ ./create_udev_rules.sh
```
### 3. Setup Apache2 web-server for remote control
TODO
### 4. Setup to auto-start on login
TODO