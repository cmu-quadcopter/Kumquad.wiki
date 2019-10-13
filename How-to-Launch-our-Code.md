# Disclaimer

"How to launch the code" is a concept that might change frequently. Check when this page was last updated, and if its been a while, be warned that this might be out of date.

# Alternate Version

Mitchell wrote an alternate version of this article which combines the previous step (linking the quad and your local terminal) and this step (actually running the code). This article explains the theory behind why you do the steps, but Mitchell's is more useful for quick reference. Check out his article at [https://github.com/cmu-quadcopter/Kumquad/wiki/Running-the-Quad](https://github.com/cmu-quadcopter/Kumquad/wiki/Running-the-Quad)

# How to Launch What

## Sourcing

For every new terminal you open, remember to source the workspace. Technically, you might be able to skip this step if the terminal is only for visualization, like rviz, but it's best to just always do it.

### If running on the quad

```
$quad>>cd sandbox/quadcopter
$quad>>source devel/setup.bash
```

Also, make sure that all of the quad's terminals are connected to your computer and yours are connected to the quad (if you're running the code on the quad). [Guide](https://github.com/cmu-quadcopter/Kumquad/wiki/Connecting-Quad-and-Local-ROS)

### If running locally

```
$local>>cd <path to workspace>/catkin_ws
$local>>source devel/setup.bash
```

## Roscore

Once you've sourced our workspace, run roscore. This will occupy the terminal while it is running, forcing you to open other terminals to run other commands. Fortunately, there are programs like Terminator that allow us to run multiple  Consult the [installation guide](https://github.com/cmu-quadcopter/Kumquad/wiki/Installing-Terminator) to run terminator 

Alternatively, you can make roscore run as a background program. Even as a background program, it will output text to the terminal whenever it wants. To avoid this, pipe its output to dev/null. See the linux guide for how to do these things (editors note: we haven't written this part of the guide yet. It would be great if someone would write it)

### If running on the quad
```
$quad >> roscore
```

### If running locally
```
$local >> roscore
```

## Our Code

Now launch our code via the following command. Again, this will occupy the terminal while it is running, forcing you to open other terminals to run other commands. To avoid this, you can make it a background program. Even as a background program, it will output text to the terminal whenever it wants. To avoid this, pipe its output to dev/null. See the linux guide for how to do these things (editors note: we haven't written this part of the guide yet. It would be great if someone would write it)

### If running on the quad
```
$quad >> roslaunch kumquad iris_bluefox_fisheye.launch
```

### If running locally
```
$local >> roslaunch kumquad iris_bluefox_fisheye.launch live:=false
```

If you're running locally, now would probably be a good time to launch the [rosbag](https://github.com/cmu-quadcopter/Kumquad/wiki/Using-rosbags) with the recorded data (try [this one from our github](https://drive.google.com/open?id=17OPD3U8_VAkad4Tuwb0aOpisMewRWCKe)).

## A Visualization of the Output

There are multiple ways to visualize the output. At the lowest level, you can use rostopic echo to see the data raw. Slightly higher up, you can use image_view to see images. And at the highest level, rviz can show images and transforms and lots more in beautiful visualizations. (editors note: it would be great if we had tutorials for all of these things and links to them here)

In specific, there are two topics that we will be most likely interested in:

```
/mv_25000820/image_raw - these are the pictures from the fisheye camera
/tf - the transform (displacement) between the apriltag and the camera+quad
```