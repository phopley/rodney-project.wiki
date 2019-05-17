# Instructions for installing the robot software
## Introduction
These steps will guide you through the process of installing and setting up the Rodney Robot software.

## Steps
### 1. Obtain the rodney package
The ROS rodney package is not only the main controlling package for the robot but it also includes some script files to help obtain and setup the other packages.
- [ ] We will clone the git repositories and create symbolic links so that we can have more than one catkin workspace using the same set of files. Run the following commands to set up the folder and to clone the packages.
```
$ mkdir -p ~/git
$ cd ~/git
$ git clone https://github.com/phopley/rodney.git
$ cd rodney/scripts
$ ./clonepackages.sh
```