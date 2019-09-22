This tutorial follows on from our [Communicating Between ROS Nodes](https://github.com/cmu-quadcopter/Kumquad/wiki/Communicating-Between-ROS-Nodes) tutorial, and is derived from ROS Basic Tutorials [11](http://wiki.ros.org/ROS/Tutorials/WritingPublisherSubscriber%28c%2B%2B%29) and [13](http://wiki.ros.org/ROS/Tutorials/ExaminingPublisherSubscriber)

# Overview 

We’ve seen the effects of how a node can read in a rostopic message and act accordingly. In this tutorial, we learn how we can create our own nodes that communicate with each other. In ros node communication, there are two basic categories of nodes. The publisher node, “talker”, is a node that broadcasts a message through some topic, while the subscriber node listens to that topic and can act accordingly. 

# Setup

Ordinarily, starting to write something entirely new in ROS would require creating a catkin workspace and then creating a project inside that workspace. For this tutorial, we have a premade workspace and package you can download. How to create packages and workspaces will be covered later, since it is something that you’ll only have to do a few times per project, unlike writing code.

This premade package and workspace can be found at [https://github.com/cmu-quadcopter/quad_tutorial](https://github.com/cmu-quadcopter/quad_tutorial)

We can execute the following commands to get the project onto our local computer. Some of these are git commands, which we have not covered. Git is a very powerful tool used for collaborative development and version control, so you can reference
[https://github.com/cmu-quadcopter/wiki-photos/blob/master/git-bootcamp.pdf](https://github.com/cmu-quadcopter/wiki-photos/blob/master/git-bootcamp.pdf)-- a subsection of the 213/513 linux-git tutorial

If you do not already have git, install git with ``sudo apt install git``

In your desired directory, type in:
```
git clone https://github.com/cmu-quadcopter/quad_tutorial
```
A copy of the workspace with the package inside should be downloaded onto your local system, in a folder named ``quad_tutorial``

Navigate to ``quad_tutorial/catkin_ws`` if you run ``ls`` now, you should only see one folder ``src``. This folder contains the package ``quad_tutorials``, which is where we will eventually write our nodes. But first we need to finish setting up the workspace. 

Make sure you are in ``quad_tutorial/catkin_ws`` and run ``catkin_make``. ``catkin_make`` is a command that tells catkin to set up a workspace here, and catkin is what ROS uses to manage all of the various different files of code and packages, as well as the dependances between them, that go into making a complete project.

After you have run this command, you should see the ``build`` and ``devel`` directories in addition to ``src``. These directories contain information specific to your computer, and so we needed to generate them locally rather than prepackaging them on the github. If these don’t now exist inside ``quad_tutorial/catkin_ws``, then something went wrong.

Now enter the command ``source devel/setup.bash``. This is called "sourcing the workspace", which you need to so whenever you open a new terminal, before you're able to run ROS commands in that terminal. This is what tells ROS what context it should understand your terminal commands in, and forgetting to source the correct workspace is one of the most common causes of errors with ROS terminal commands (for example, if you write code but don’t source the workspace it’s in, ROS won’t know it exists). If you often forget this step or find it annoying to manually perform, there's an alternative described at the end of this article.

We are going to be writing our code as a package called ``quad_tutorials``. You might have seen this mentioned in the text output during ``catkin_make``. Let’s make sure this package exists and has been recognized properly.

Run ``rospack depends1 quad_tutorials``. Really we’re just checking to see that ROS believes there exists a package ``quad_tutorials`` (i.e. as long as we don’t get an error, we’re good). But specifically we have asked it to list the things that quad_tutorials is set to depend on: in this case ``roscpp``, ``rospy``, and ``std_msgs`` (ros’s C++ library, ROS’s Python library, and the message type we are going to send).

Now let’s go into our package: navigate to ``quad_tutorial/catkin_ws/src/quad_tutorials``

Then, run ``mkdir src``, which makes a folder called ``src`` in your current directory. It’s common convention that code and such goes in a directory called ``src``

If you type ``ls``, you should be able to see that src now exists.
```
>quad_tutorial/catkin_ws/src/quad_tutorials ls
	CMakeLists.txt package.xml src 
```

# Creating a Publisher Node

## Overview

We will now start by writing the publisher node. This node’s responsibility will be to continuously publish messages to a certain rostopic, where we can later create a subscriber node to read the message.

## How to do it

To start, go into the newly created ``src`` directory and create a new file called ``talker.cpp``. 

Then, open up the file in your favorite code editing software (vim, emacs, etc.).

First, we want to get some ``#includes`` that’ll give us the tools we need to create the publisher node. It’ll be more evident on what these libraries are used for as we proceed.
```
#include “ros/ros.h”
#include “std_msgs/String.h”
#include <sstream> 
```

Next, we need to create our main function, just like a normal c++ program.
```
int main(int argc, char **argv) {
    ...
}
```
The arguments are command line arguments that we don’t need to worry too much about.

In the first line of our main function, write
```
ros::init(argc, argv, "talker");
```
This init function must be called before using any ROS functionality. Notice that ``init`` is part of the ``ros`` class, which is the first include we had. We pass in the command line arguments that it requires, and then give the node a name in the third argument, “talker”.

Next, we include another line of code that allows us to use the ROS system:
```
ros::NodeHandle n;
```
This line constructs a new ``NodeHandle`` object named ``n``.

A NodeHandle is the main access point of communication in ROS. The first one declared fully initializes our node, while the last NodeHandle destructed fully closes down our node. We will use this NodeHandle to help us write a message.

The next line of code is quite complicated:
```
ros::Publisher pub = n.advertise<std_msgs::String>(“chatter”, 1000);
```

Since this is an assignment line of code, let’s analyze the right hand side first. We take the NodeHandle that we created in the previous line and call the function ``advertise``. 

The advertise function tells ROS that we want to start publishing on a certain topic. The argument in the angle brackets, ``std_msgs::String``, tells ROS that we want to publish messages of that type. We are publishing over the topic called ``chatter``, and we will have a buffer of size ``1000``. Essentially, if messages are being published more quickly than we can send them, this number specifies how many messages to store before throwing some away (Whatever that means, we have no idea)

This ``advertise`` function call communicates with the ROS Master node with this information, which will notify any nodes trying to subscribe to this topic name and start a communication connection. The function returns an object of type ``ros::Publisher`` which we can later use to publish messages over the topic.

Afterwards, add the line
```
ros::Rate loop_rate(2);
```
We will use this object to publish 2 messages every second.

We have now set up the tools necessary to publish messages, so we will proceed by setting up a while loop to publish messages. 
```
int count = 0;
while(ros::ok()){
    ...
}
```

The count will be used to vary our messages. The while loop runs while ``ros::ok()``
returns true, which is when the node is still running. Some instances where  ``ros::ok()`` will return false are if we press ``Ctrl + C`` in the terminal, or all ``ros::NodeHandle`` have been destroyed.

In the first line of the while loop, create a ``std_msgs::String`` object by writing
```
std_msgs::String msg;
```
This message type has only one field: data. We can stuff this object with data and then publish it.

Now, inside the loop, 
```
std::stringstream ss;
ss << “Hello World ” << count;
msg.data = ss.str(); 
```

We create a ``std::stringstream`` object to put in our messages; this can be thought of as something similar to ``cout`` and ``cin``. We use this so that we can easily append count
 onto the message. Then we transfer this into the data field of our ``msg`` object.

So now, the line that we are waiting for:
```
pub.publish(msg);
```
This line tells the publisher object to broadcast our message over its specified topic!

Add
```
ROS_INFO("%s", msg.data.c_str());
```
Which is the ROS replacement for cout so that we can also see our message in the terminal.

Next, add
```
ros::spinOnce();
```
This line isn’t important for this node, but it is a good measure to have it in all nodes (Callbacks don’t work without this line)

The second-to-final line of our while loop is
```
loop_rate.sleep();
```
This makes the loop wait for a certain amount of time, in order to achieve a rate of 2 messages per second. Finally, add
```
count++;
```
to increment the variable for the next iteration.

And that’s our subscriber node!

```
#include “ros/ros.h”
#include “std_msgs/String.h”
#include <sstream> 

int main(int argc, char **argv) {
    ros::init(argc, argv, "talker");
    ros::NodeHandle n; 
    ros::Publisher pub = n.advertise<std_msgs::String>(“chatter”, 1000);
    ros::Rate loop_rate(2);

    int count = 0;
    while(ros::ok()){
        std_msgs::String msg;
        std::stringstream ss;
        ss << “Hello World ” << count;
        msg.data = ss.str(); 
        pub.publish(msg);
        ROS_INFO("%s", msg.data.c_str());
        ros::spinOnce();
        loop_rate.sleep();
        count++;
    }
}
```

# Creating a subscriber node

## Contextual

Now that we have a node that publishes messages over some topic, the next step is to create nodes that reads the messages. We call this node the subscriber node, and it listens to a given topic.

## How to do it

It turns out that creating a subscriber node is relatively simple compared to the subscriber. First, we will want to create a new file, called ``listener.cpp``

In this file, we want a couple of includes, namely 
```
#include “ros/ros.h”
#include "std_msgs/String.h”
```
Which we have seen before.

Next, we will create a callback function:
```
void chatterCallback(const std_msgs::String::ConstPtr& msg) {
	ROS_INFO(“I heard: [%s]”, msg->data.c_str());
}
```

This callback function will be used later. Essentially, any time a message is published to a topic, this function will be called with the argument ``msg`` containing the message. The argument is a pointer type, so we need to dereference it with ``->``. It then simply prints out what the message it received was.

Next, we define the main function similarly to any other C++ program:
```
int main(int argc, char **argv) {
    ...
}
```
Inside this main method, we need to call
```
ros::init(argc, argv, “listener”);
```
Remember that we need to call this function at the start of any ROS node in order to use ROS functionalities. We gave this node the name “listener”.

Next, we create the NodeHandle as usual:
```
ros::NodeHandle n;
```

Similarly to the advertise call that we used in the publisher, we will use the analogous subscribe function. 

The line of code is
```
ros::Subscriber sub = n.subscribe(“chatter”, 1000, chatterCallback);
``` 
This subscribe function takes in three arguments. The first is the topic name, which we called “chatter” in the publisher node. The ``1000`` is again the buffer size, which we don’t really need to worry about. In the third argument, we pass in our ``chatterCallback`` function that we created earlier. The master ROS node will call ``chatterCallback`` whenever any message is published to the topic that is subscribing to, which is “chatter”, with the message as the argument.

Finally, add
```
ros::spin();
```
This calls message callbacks as fast as possible, which is how it waits for the messages to arrive. If there isn’t much to do, it won’t use much CPU.

And that’s our subscriber node!

Here is the complete code:
```
#include “ros/ros.h”
#include "std_msgs/String.h”

void chatterCallback(const std::msgs::String::ConstPtr& msg) {
	ROS_INFO(“I heard: [%s]”, msg->data.c_str());
}

int main(int argc, char **argv) {
	ros::init(argc, argv, “listener”);
	ros::NodeHandle n;
	ros::Subscriber sub = n.subscribe(“chatter”, 1000, chatterCallback); 
	ros::spin();
}
```

# Building and Running nodes

## Contextual
We’ve written our two nodes, and now the only thing left is to how to build and run these nodes. 

## How to do it

Your project directory should look something like this:
``catkin_ws/src/quad_tutorials/src/...``

Note that ``catkin_ws/src/`` has a ``CMakeLists.txt``, and ``catkin_ws/src/quad_tutorials/`` also has a ``CMakeLists.txt``. We want to edit the **inner** file (the one in ``catkin_ws/src/quad_tutorials/``)

In ``catkin_ws/src/quad_tutorials/CMakeLists.txt``, scroll all the way to the bottom.

Add the following two lines:
```
add_executable(talker src/talker.cpp)
target_link_libraries(talker ${catkin_LIBRARIES}}
```

The first line instructs catkin to create an executable called ``talker`` from the publisher node that we wrote whenever we make this package. The second line tells catkin the libraries that are needed when compiling this executable (``${catkin_LIBRARIES}`` is a variable standing in for a longer list of libraries that were set as standard for this package higher up in this same file; you don't need to understand this in-depth until you are making your own packages, we took care of it when we created this file for the github starter workspace you downloaded).

These two lines are required for every node that we want to build and run, so do the same thing for the subscriber node and call the executable ``listener``, like so:
```
add_executable(listener src/listener.cpp)
target_link_libraries(listener ${catkin_LIBRARIES}}
```

Now go back to ``catkin_ws/`` and run ``catkin_make``, which will build the project. The last two lines of output after it runs should have
```
Built target listener
Built target talker
```

This means that the project has built successfully. Now let’s run the nodes we wrote!

First run ``source devel/setup.bash`` which is required every time you open a new terminal. Then, run ``roscore``, which will start the master node.

In a new terminal, move to ``catkin_ws/`` and ``source devel/setup.bash`` again. Then run 
``rosrun quad_tutorials talker``, which will start your publisher node. You should see a continuous stream of Hello World prints.

In a new terminal, move to ``catkin_ws/`` and ``source`` the setup file ``devel/setup.bash`` again, and run ``rosrun quad_tutorials listener``. Now, you should see a continuous stream of “I heard...” followed by the output of the other terminal, which means that the two nodes are talking to each other! Congratulations, this concludes the ROS node tutorials!

## [Optional Tip] Automatically Source ``devel/setup.bash``
Having to switch to the ``catkin_ws/`` directory and type ``source devel/setup.bash`` every time can be repetitive and cumbersome. One workaround is to open your ``~/.bashrc`` file with a text editor, and add the following line:
```
source /path/to/catkin_ws/devel/setup.bash
```
Here, ``/path/to/`` should be replaced with the full path to the ``catkin_ws`` workspace on your computer. Save the changes you made to ``~/.bashrc``. Now, any terminal you open will automatically source ``devel/setup.bash``, so you can immediately run commands like ``roscore`` or ``rosrun quad_tutorials talker`` without having to worry about the setup. Keep in mind that you still have to run ``catkin_make`` in the ``catkin_ws/`` directory to compile after making any changes to your code. Also, note that the changes to ``~/.bashrc`` will only take effect on newly opened terminals, not ones that are already open. Either close your current terminal and open a new one, or type ``source ~/.bashrc`` in your current terminal.

If you switch to another catkin workspace later on, you'll have to add a similar line to your ``~/.bashrc`` file, replacing ``/path/to/`` with the path to the new catkin workspace.