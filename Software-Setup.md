# Instructions for installing the robot software
## Introduction
These steps will guide you through the process of installing and setting up the Rodney Robot software.

In the guide we will
* [Obtain and build the packages](https://github.com/phopley/rodney-project/wiki/Software-Setup#1-obtain-and-build-the-packages)
* [Train the face recognition software or copy existing files](https://github.com/phopley/rodney-project/wiki/Software-Setup#2-train-the-face-recognition-software-or-copy-existing-files)
* [Setup UDEV rules](https://github.com/phopley/rodney-project/wiki/Software-Setup#2-setup-udev-rules)
* [Setup Apache2 web-server for remote control](https://github.com/phopley/rodney-project/wiki/Software-Setup#3-setup-apache2-web-server-for-remote-control)
* [Setup to auto-start on login](https://github.com/phopley/rodney-project/wiki/Software-Setup#4-setup-to-auto-start-on-login)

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
### 2. Train the face recognition software or copy existing files
TODO
### 3. Setup UDEV rules
The Rodney robot uses a number of serial ports to communicate with parts of the hardware. Some devices have common names which can be confusing when more than one device has the same name. We can avoid this uncertainty by adding some udev rules which will create a set of symbolic links.
- [ ] Run the following commands (in a new terminal) to run a script to set up the udev rules we require.
```
$ cd ~/rodney_ws/src/rodney/scripts
$ ./create_udev_rules.sh
```
### 4. Setup Apache2 web-server for remote control
Here we will copy the files to server and configure the web server.
- [ ] Run the following commands to copy the files to serve
```
$ sudo cp -a ~/rodney_ws/src/rodney/web_control/. /var/www/html/
$ cd /var/www/html
$ sudo mv index.html oldindex.html
$ sudo mv rodneycontrol.html index.html
```
- [ ] Configure the server access for the internet
```
$ sudo nano /etc/apache2/sites-available/000-default.conf
```
Set "ServerName" to "rodneyrobot"  
Set "ServerAlias" to "www.example.com"
- [ ] Configure Web address, DNS server and home router as required.
### 5. Setup to auto-start on login
Setup the user service to launch the Rodney robot software.
```
$ sudo cp ~/rodney_ws/src/rodney/scripts/rodney-base.service /etc/systemd/user
$ systemctl --user enable rodney-base.service
```
Note when the system next restarts and you login the nodes that make up Rodney will be launched with the exception of homer robot face.
To start and stop the nodes manually use:
```
$ systemctl --user start rodney-base.service
$ systemctl --user stop rodney-base.service
```
To disable the autostart use:
```
$ systemctl --user disable rodney-base.
```