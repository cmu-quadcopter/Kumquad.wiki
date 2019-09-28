# About

This page will teach you how to download all of our code onto your computer so that you can run it using recorded ros data (bag files) and see how our code responds. You can even edit the code and see how the response changes (although, of course, your laptop isn't a quadcopter, so you won't get to see how the flight changes).

This page assumes you have a basic understanding of Linux, ROS Nodes, ROS Workspaces, ROS Bags, and Git. If you aren't sure if you know these topics, then consider reviewing them if any of the instructions below don't make sense to you.

# Getting our code set up

This is the hard part. ROS workspaces are inextricably linked with the computer they are created on, so we cannot simply bundle up the workspace and let you download it. You will need to create the workspace and then download all of the required packages into it.

_**(WIP)**_

The quad has the following packages, but I don't think we need _all_ of them:
```
apriltags      bluefox2     catkin_simple*    kumquad  orb_slam_2_catkin*  teraranger*
apriltags-cpp  camera_base  image_undistort  nlopt    pangolin_catkin*
```