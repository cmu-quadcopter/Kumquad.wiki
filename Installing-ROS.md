## External Sources

Offical ROS installation guide: http://wiki.ros.org/kinetic/Installation/Ubuntu

## Installing ROS

Installing ROS is a relatively streamlined process involving just a few terminal commands, feel free to copy the commands below one by one into the terminal. However, do take a look at the full installation guide listed above to get some context on what's going on.

We use ROS Kinetic.

**If you encounter errors, check below! Common errors and solutions are listed.**

``` bash
sudo sh -c 'echo "deb http://packages.ros.org/ros/ubuntu $(lsb_release -sc) main" > /etc/apt/sources.list.d/ros-latest.list'
sudo apt-key adv --keyserver 'hkp://keyserver.ubuntu.com:80' --recv-key C1CF6E31E6BADE8868B172B4F42ED6FBAB17C654
sudo apt update
sudo apt install ros-kinetic-desktop-full
sudo rosdep init
rosdep update
echo "source /opt/ros/kinetic/setup.bash" >> ~/.bashrc
source ~/.bashrc
```

NOTE: If you experience issues with the ```sudo apt update``` command, it is possible that the key is outdated. Please refer to the setting up your key section on the official ros website: http://wiki.ros.org/kinetic/Installation/Ubuntu

***




<img src="https://github.com/cmu-quadcopter/wiki-photos/blob/master/truly_flashy_bs.gif" width="1028">



If you get the error message "E: Unable to locate package ros-kinetic-desktop-full" after running "sudo apt install ros-kinetic-desktop-full", check your Ubuntu version: ROS Kinetic does not have a version for Ubuntu 18.
Or key is updated. See http://wiki.ros.org/kinetic/Installation/Ubuntu on 1.3 Set up your keys.

***

Done!

## Checking if ROS installed correctly

### Checking your environment variables are set

First, we need to check that your ROS envyronment variables are set. To hear the ROS wiki try to explain why, visit [here](http://wiki.ros.org/ROS/Tutorials/InstallingandConfiguringROSEnvironment#Managing_Your_Environment).

Enter the following command in your terminal: ``printenv | grep ROS`` You should see output that looks like the following:

```ROS_ROOT=/opt/ros/kinetic/share/ros
ROS_PACKAGE_PATH=/opt/ros/kinetic/share
ROS_MASTER_URI=http://localhost:11311
ROSLISP_PACKAGE_DIRECTORIES=
ROS_DISTRO=kinetic
ROS_ETC_DIR=/opt/ros/kinetic/etc/ros
``` 

We care about ``ROS_ROOT`` and ``ROS_PACKAGE_PATH``. Make sure those are set to something before proceeding. They don't need to be set specifically to ``/opt/ros/kinetic/share(/ros)``, but usually will be if you've just installed ROS.

<details><summary>**What to do if you don't see ROS_ROOT and ROS_PACKAGE_PATH set**</summary><p>

***

If you don't see these set, you need to source a ROS setup.*sh file. If you just installed ROS kinetic, then you should have one in /opt/ros/kinetic/, and should be able to source it with the following command:

```source /opt/ros/kinetic/setup.bash```

***

</p></details>

### Checking ROS works

If the environment variables are set, then you should be able to run ROS commands. For example, try typing the following command into your terminal (this command may take several seconds before you see any output, depending on how fast your setup runs):

```
roscore
```

You should eventually see several lines of output that look something like this, and contain no obvious error messages:

```
... logging to /home/your-username/.ros/log/lots-of-hex-digits/roslaunch-YOUR-COMPUTER-number.log
Checking log directory for disk usage. This may take awhile.
Press Ctrl-C to interrupt
Done checking log file disk usage. Usage is <1GB.
started roslaunch server http://YOUR-COMPUTER:number/
ros_comm version 1.12.12


SUMMARY
========

PARAMETERS
 * /rosdistro: kinetic
 * /rosversion: 1.12.12

NODES

auto-starting new master
process[master]: started with pid [number]
ROS_MASTER_URI=http://YOUR-COMPUTER:number/
setting /run_id to the-same-lots-of-hex-digits
process[rosout-1]: started with pid [number]
started core service [/rosout]
```

If you see this, then you have installed ROS successfully and should now move on to installing the extra pieces that our project will need later. (below on this page)

## Installing Catkin Tools

Without getting into too much detail, catkin is the build system commonly used with ROS packages, and is necessary and useful to manage multiple ROS packages built from source.

``` bash
sudo sh -c 'echo "deb http://packages.ros.org/ros/ubuntu `lsb_release -sc` main" > /etc/apt/sources.list.d/ros-latest.list'
wget http://packages.ros.org/ros.key -O - | sudo apt-key add -
sudo apt update
sudo apt install python-catkin-tools
```

## Installing Additional ROS packages

The following ROS packages are necessary for us to run our quadcopter programs and our iRobot programs.

``` bash
sudo apt install ros-kinetic-mavros-extras ros-kinetic-turtlebot ros-kinetic-turtlebot-apps ros-kinetic-turtlebot-interactions
```

## Next Steps

You may choose to read up on the official tutorial series on the ROS website [here](http://wiki.ros.org/ROS/Tutorials). These tutorials contain everything you could ever need to know about ROS, but are very long. If you want to save time, read our abbreviated versions on this wiki.

The next steps are setting up your ROS workspace and [learning how to use ROS.](https://github.com/cmu-quadcopter/Kumquad/wiki/Our-ROS-Tutorials)