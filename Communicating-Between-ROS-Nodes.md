This tutorial follows on from our [Running Programs in ROS](https://github.com/cmu-quadcopter/Kumquad/wiki/Running-Programs-in-ROS) tutorial, and is derived from ROS Basic Tutorial #6: [http://wiki.ros.org/ROS/Tutorials/UnderstandingTopics](http://wiki.ros.org/ROS/Tutorials/UnderstandingTopics)

## Overview

The reason ROS nodes are useful is that many smaller programs can come together into one big one. To do this, the smaller programs need to be able to talk to each other. We will run a new node that talks with turtlesim, then inspect how it is doing this talking, and then use the terminal to send our own messages for turtlesim to listen to.

## Setup

This tutorial follows on directly from the previous one, no new setup is needed. If you have closed your terminals, restart the master node.

## Driving the Turtle

### Concept

Right now our turtle is just sitting in place. That’s pretty boring. The ``turtlesim_node`` actually has the capability to show the turtle driving around, if commanded to. So let’s start another node called ``turtle_teleop_key`` which will translate keyboard presses into commands for ``turtlesim`` node.

### How To Do It

As explained in the previous sections, in a new terminal type in ``rosrun turtlesim turtlesim_node`` which runs the ``turtlesim`` node, opening up a GUI. Now open another terminal and type in ``rosrun turtlesim turtle_teleop_key``, which runs the ``turtle_teleop_key`` node and allows us to control the turtle with keyboard presses. You should also see the following on the terminal.

```
[ INFO] 1254264546.878445000: Started node [/teleop_turtle], pid [5528], bound on [aqy], xmlrpc port [43918], tcpros port [55936], logging to [~/ros/ros/log/teleop_turtle_5528.log], using [real] time
Reading from keyboard
---------------------------
Use arrow keys to move the turtle.
```

Go ahead and use the arrow keys in the terminal you just started the ``turtle_teleop_key`` node in. You should see the turtle move around. The ``turtle_teleop_key`` node is sending instructions to the ``turtlesim`` node which is accordingly moving the turtle.

## How does TurtleSim Hear Commands from Turtle_Teleop_Key?

### Concept

We’ve now seen the effects of nodes talking to each other, which is the concept that this tutorial teaches. Let’s look at how we can observe and understand these communications using rqt_graph.

The core of ROS communications are Topics and Messages. Imagine you have written two nodes and you want them to communicate: you need them to agree on the format of the data they will send and where they will send it. Topics are the where: there is a specific Topic for each different thing you want to communicate (e.g. camera data in our quad, command velocity in the turtlesim). Message types are the what format: each Topic will send one message type so everyone sending and receiving messages knows how to read and write them (e.g. bitmap images for camera data, velocity and acceleration vectors for command velocity). And the Messages themselves are the what. ``turtle_teleop_key`` **publishes** messages (of message type ``geometry_msgs/Twist`` on topic ``/cmd_vel`` ) and ``turtlesim`` node **subscribes** to them.

### How To Do It

``rqt_graph`` creates a dynamic graph of showing how the different nodes are communicating within the system. ``rqt_graph`` is part of the ``rqt`` package, if you haven’t installed it, run:

```
sudo apt-get install ros-<distro>-rqt
sudo apt-get install ros-<distro>-rqt-common-plugins
```

where we replace ``<distro>`` with ``kinetic``

With the ``turtlesim`` node and ``turtle_teleop_key`` already run in the background, open a new terminal and run ``rosrun rqt_graph rqt_graph``. You should be able to see an images as below. This says that the ``turtlesim`` node and ``turtle_teleop_key`` nodes are connecting through a topic called ``/turtle1/command_velocity``. A ROS topic is the medium where different nodes communicate. As we press on keyboards, ``turtle_teleop_key`` is publishing the key strokes on ``/turtle1/command_velocity``, and since ``turtlesim`` is subscribed to the same topic, our turtle can respond to the keyboard moves.

![rqt_graph executed on turtlesim and turtle_teleop_key](https://github.com/cmu-quadcopter/wiki-photos/blob/master/turtle-rqt_graph.png)

## Inspecting Topics

### Concept

In a large project, there could be a large network of nodes communicating with each other over many topics. For example, here is the result of rqt_graph with a local debug version of the quadcopter code (February 2019):

![a large graph of nodes](https://github.com/cmu-quadcopter/wiki-photos/blob/master/quad-rqt_graph.png)

As such, having tools to get more information about these topics is vital, so let's learn about the main tool for doing this: ``rostopic``

### How To Do It

The ``rostopic`` tool has several sub-commands that can provide us information about the current topics. After writing ``rostopic``, you can press ``tab`` instead of ``enter`` in order to see the different sub-commands. For all of these commands, you can append the tag ``-h`` to view the help menu for each command. For this part, we will look at ``rostopic list``.

Type in ``rostopic list -v`` into the terminal. The ``-v`` flag stands for verbose, which means that it’ll output a more verbose list of the topics and which nodes are publishing to and subscribed to each topic.

We can also use the ``rostopic echo [topic]`` command to inspect a specific topic. Typing in the command would show the data published to the topic from some node in the project.

## What are Messages?

### Concept

Let’s learn how to understand messages by taking apart the ``/cmd_vel`` messages to see how they work. First if we want to send a message through the ROS topic, we need to ensure the publisher and subscriber nodes are sending the same type of message. Nodes can only communicate through the same data type. The command  ``rostopic type [topic]`` returns the message type of of any topic being published, so we can make sure that nodes are connected to the correct topic. In our turtlesim examples, we type ``rostopic type /turtle1/cmd_vel``, as ``/turtle1/cmd_vel`` is the topic the nodes are communicating on. This returns ``geometry_msgs/Twist``, which tells us that this is the message type that ``/turtle1/cmd_vel`` transmits.

### How To Do It

With the turtle-sim project running, type in ``rostopic type /turtle1/cmd_vel``, and it should output ``geometry_msgs/Twist``. 

We can then see the details of the message using the command ``rosmsg show geometry_msgs/Twist``

We can see that the message type has two vectors, the linear velocity and the angular velocity

Generally for the premade ROS message types, it is also easy to find a description of them on the ROS wiki, which allows for easy navigation to the descriptions of the subcomponents of the message through hyperlinks. For example: [http://docs.ros.org/api/geometry_msgs/html/msg/Twist.html](http://docs.ros.org/api/geometry_msgs/html/msg/Twist.html) shows ``geometry_msgs/Twist`` as containing two ``geometry_msgs/Vector3`` messages (one for linear velocity and one for angular velocity). If we click on the link to learn about ``geometry_msgs/Vector3`` messages we see that they consist of three ``float64``s. These would be called ``double``s in C or Java (they would also be called ``double``s in Python, since Python is built on C, except that one doesn't usually explicitly give variables a type in Python).

## Making Our Own Messages

### Concept

Now that we know the concepts of what a message is and how to look at a message, the next step is to learn how to make our own messages. In fact, ROS provides the tools for us to try this out without having to write an entire program: we can make messages directly from the terminal using the ``rostopic pub`` command, which will publish data through the ROS Topic. Other nodes can then see this message and act accordingly. In this example, we will look at how we can change the velocity of the turtle.

### How To Do It

The ``rostopic pub command`` has the following form:

```
rostopic pub [topic] [msg_type] [args]
```

We will now break down the following command component by component:

``rostopic pub -1 /turtle1/cmd_vel geometry_msgs/Twist -- '[2.0, 0.0, 0.0]' '[0.0, 0.0, 1.8]'``
This should send a message to the turtle to start moving along a curved path. It was quite a complicated command, so let’s see what each part does:

* ``rostopic pub`` - This is the start of the command itself
* ``-1`` - This makes it so that it only publishes the message once
* ``/turtle1/cmd_vel`` - This is the name of the rostopic, filling in the ``[topic]``
* ``geometry_msgs/Twist`` - This is the ``[msg_type]``
* ``--`` - This tells the command parser that none of the following arguments is an option. This is usually required when proceeding arguments start with a dash ``-``
* ``'[2.0, 0.0, 0.0]' '[0.0, 0.0, 1.8]'`` - These are the main arguments and is the content of the message. We saw earlier that the ``geometry_msgs/Twist`` type has two vectors, one for the linear velocity and the other for angular velocity. The first one ``'[2.0, 0.0, 0.0]'`` becomes the linear value, while the second is the angular velocity.

You may have noticed that the turtle stops moving. This is because the previous command only sends the message once, while the turtle requires a steady stream of commands once per second, or 1 hz. We can replace the ``-1`` with ``-r 1`` to send the command repeatedly once per second. 

```
rostopic pub /turtle1/cmd_vel geometry_msgs/Twist -r 1 -- '[2.0, 0.0, 0.0]' '[0.0, 0.0, -1.8]'
```

``rostopic hz [topic]`` reports the rate at which data is publishing the ``[topic]``. For instance, if we want to see how fast the ``turtlesim_node`` is publishing ``/turtle1/pose``, type in ``rostopic hz /turtle1/pose`` at the terminal.

## Using RQT Plot

``rqt_plot`` displays a scrolling time plot of the data published on topics. To start the plot, type in ``rosrun rqt_plot rqt_plot`` in a new terminal. The terminal might give a “warning” after you press enter. This is fine. Simply wait for a while and a time plot should pop up. It should look something like this:

![blank rqt_plot](https://github.com/cmu-quadcopter/wiki-photos/blob/master/rqt_plot.png)

At the top left corner, the “Topic” entry enables us to add any topic which we want to show on the plot. If we enter ``/turtle1/pose/x``, we should see the turtle’s x position updated with time. Now, notice that we see a line on the graph with the timeline moving forward. If we are not moving the turtle, this line should remain horizontal as our turtle is now static. If we type in ``/turtle1/pose/y`` directly in the “Topic” label to see the turtle’s updated y position in time and hit enter, we should now see a second line plotted in the graph, which corresponds to the turtle’s y coordinates. If the turtle is static, we should see the two lines remain horizontal.

Now, clicking anywhere on the window of the terminal in which we run the turtle_teleop_key command enables us to move our turtle with keyboard presses again. When we move our turtle now, we can see the x and y positions of the turtle now updating with time. If we want to hide any specific topic on the plot, press the minus button on the left which gives you a menu of all the topics now shown on the graph. Pressing on the topic deletes it from the plot. If we press on both “/turtle1/pose/y” and “/turtle1/pose/x”, the plot is now empty and the timeline returns back to its original state.

If you encounter an error with rqt_plot related to something about matplotlib and algebra errors, try entering the following lines, which will update matplotlib, and running it again:

```
sudo apt install python-pip
python -m pip install -U pip
python -m pip install -U matplotlib
```

## Conclusion

Now we have learned what ROS nodes are, how to run them, and how they communicate between each other, even going so far as to write and publish our own messages for the ``turtlesim`` node to read. At this point, we are ready to start writing programs with ROS, as we will do in our [next tutorial](https://github.com/cmu-quadcopter/Kumquad/wiki/Writing-ROS-Nodes).

## Optional Tip: Too Many Terminals!
You've probably noticed that many of these commands will occupy the terminal until you stop them with <kbd>Ctrl-C</kbd>. This means that you have to open a new terminal window whenever you want to run another command. If you find that your desktop gets too cluttered with terminal windows, an alternative is to open the new terminals as tabs under the same window. This lets you have multiple terminals open at once, all organized in one window. Using the keyboard shortcut <kbd>Ctrl-Shift-T</kbd> in a terminal window will create a new tab. In case <kbd>Ctrl-Shift-T</kbd> doesn't work for you, you can either open a new tab through the menubar with ``File > Open Terminal``, or  set a new shortcut with ``Edit > Preferences > Shortcuts``.