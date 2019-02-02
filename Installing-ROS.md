## Installing ROS
Or follow this: http://wiki.ros.org/kinetic/Installation/Ubuntu

Installing ROS is a relatively streamlined procress involving just a few terminal commands, feel free to copy the commands below one by one into terminal. However, do take a look at the full installation guide listed above to get some context on what's going on.

We use ROS Kinetic.

``` bash
sudo sh -c 'echo "deb http://packages.ros.org/ros/ubuntu $(lsb_release -sc) main" > /etc/apt/sources.list.d/ros-latest.list'
sudo apt-key adv --keyserver hkp://ha.pool.sks-keyservers.net:80 --recv-key 421C365BD9FF1F717815A3895523BAEEB01FA116
sudo apt update
sudo apt install ros-kinetic-desktop-full
sudo rosdep init
rosdep update
echo "source /opt/ros/kinetic/setup.bash" >> ~/.bashrc
source ~/.bashrc
```

***

<h1 style="color: red !important"> Error: "E: Unable to locate package ros-kinetic-desktop-full" </h1>

If you get the error message "E: Unable to locate package ros-kinetic-desktop-full" after running "sudo apt install ros-kinetic-desktop-full", check your Ubuntu version: ROS Kinetic does not have a version for Ubuntu 18.

***

Done!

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

You are highly encouraged to read up on the official tutorial series on the ROS website [here](http://wiki.ros.org/ROS/Tutorials).

We will cover setting up your ROS workspace and using ROS next time.