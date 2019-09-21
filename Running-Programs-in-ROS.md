This tutorial derived from ROS Basic Tutorial #5: [http://wiki.ros.org/ROS/Tutorials/UnderstandingNodes](http://wiki.ros.org/ROS/Tutorials/UnderstandingNodes)

## Overview

In robotics, it would be nice if we could write programs to do just a little bit of the work by themselves. For example, one program might detect an object in a video, another would update its map of the world to include that object, and another might re-plan a route to avoid the new obstacle in the map. These programs still need to all talk to each other and run at the same time, though. ROS provides the ability for us to do this through ROS nodes. Each node can be thought of (and coded like) as one little program, and many nodes can run at the same time. Later we will learn how these nodes can all talk to each other to cooperate.

## Setup

First, we are going to install some files with premade ROS programs that we will run to learn how ROS works. To do this, type 

```sudo apt-get install ros-<distro>-ros-tutorials``` where we replace ``<distro>`` with ``kinetic``

## Nodes

Nodes, as we mentioned before, can be thought of little programs. As code, a node is just a file within a ROS project. Each node would then be accountable to complete one specific task. For example, in the conceptual briefing above, one node may be to detect an object, while another node may run the processing algorithm to plan a route to its intended destination. Next, we’ll talk about a special node, called the master node. 

## Running a Master Node

### Concept

Something needs to coordinate the running of all of the other ros nodes, enabling communication between them, deciding what output to print to the console, and dealing with errors and crashes, and this is the master node. For any ROS nodes you’ve written to run, the master node needs to run first

### How To Do It

The first thing you should do when running ROS is enter ``roscore`` at your terminal. This is to initialize the master node. Since you can have only one master node, ``roscore`` should only be run once. If you open up a new terminal without closing the previous one, you need not enter ``roscore again``. Running ``roscore`` also acts as a foreground task in your terminal, so you won’t be able to type in any other commands. However, you can open a new terminal, or open a new tab by pressing ``ctrl + shift + t`` in a linux terminal (this won’t work if you’re using WSL or the terminal from the windows store).

After running ``roscore``, you should see a lot of text show up in the terminal, looking something like this:

<details><summary>click to expand hidden code</summary><p>

```
... logging to ~/.ros/log/9cf88ce4-b14d-11df-8a75-00251148e8cf/roslaunch-machine_name-13039.log
Checking log directory for disk usage. This may take awhile.
Press Ctrl-C to interrupt
Done checking log file disk usage. Usage is <1GB.

started roslaunch server http://machine_name:33919/
ros_comm version 1.4.7

SUMMARY
======

PARAMETERS
 * /rosversion
 * /rosdistro

NODES

auto-starting new master
process[master]: started with pid [13054]
ROS_MASTER_URI=http://machine_name:11311/

setting /run_id to 9cf88ce4-b14d-11df-8a75-00251148e8cf
process[rosout-1]: started with pid [13067]
started core service [/rosout]
```

</p></details>

This means that the master node is running! 

You can press ``ctrl + c`` to exit out of roscore.

### Possible Errors:

If roscore fails to initialize and sends an error about lack of permissions, it is likely that the ``~/.ros`` folder is owned by the root. We can change ownership by the command:

```sudo chown -R <your_username> ~/.ros```

## Checking What’s Running

### Concept

Let’s see what happened. We just started a node, so let’s learn a command that can tell us what nodes are running right now.

### How To Do It

Make sure that ``roscore`` is running on a terminal.  ``rosnode list`` is a command which checks what nodes are currently running. Without closing the ``roscore`` terminal, open up another terminal. Type ``rosnode list`` in the new terminal, and you will see something similar to

```
 /rosout
```

This means that only one node is running: ``rosout``

``rosout`` is an always-running node that collects and logs debug output from other nodes. The ``rosnode info <node name>`` command offers more information about a node.

_Note:_ The ``/``in ``/rosout`` is optional and included as a style convention by the ROS tutorials

## Starting Another Node

### Conceptual

Now we will start another node that clearly runs a program, so you can see how to launch regular nodes, and we will use rosnode list to see the new program running.

### How to do it

_**NOTE:**_ to run turtlesim_node, you need a way of displaying graphical output. If you set up an environment that only allows a terminal (such as WSL), go to https://github.com/cmu-quadcopter/Kumquad/wiki/A-Simpler-Way-to-Install-Ubuntu-for-WINDOWS-(and-checking-if-it-works) to the 'GUI's with Ubuntu on Windows' section to see how to install an XServer.

``rosrun`` allows you to use the package name to directly run a node within a package (without having to know the package path). 
Usage:
``rosrun [package_name] [node_name]``

Type in ``rosrun turtlesim turtlesim_node`` on your terminal. As stated in the previous NOTE:, ``turtlesim_node`` contains the code that could open up the GUI from the terminal. You should be able to see a blue screen with a turtle in the middle pop up.

### How To See It Worked

``rosnode list`` is a command which checks what nodes are currently running. Without closing the blue screen, open up another terminal. Type ``rosnode list`` in the new terminal, and you will see something similar to

```
 /rosout
/turtlesim
```

This shows that our node “turtlesim” is running in the background.

## Conclusion

Congratulations, you have learn how to run nodes and see which nodes are running with ROS. In our next tutorial, we will learn how nodes communicate by driving our turtles around: [Communicating Between ROS Nodes](https://github.com/cmu-quadcopter/Kumquad/wiki/Communicating-Between-ROS-Nodes)