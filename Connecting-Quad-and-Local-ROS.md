First make sure you have sourced the correct file on the quad
```
$quad>>cd sandbox/quadcopter
$quad>>source devel/setup.bash
```
Then give the quad the IP address it should use to talk to your computer

**_NOTE: Repeat this step for every new local terminal_**
```
$quad >> export ROS_IP=10.0.0.1
```

Next give your computer the info to know where to look for ROS information

### Ethernet:
```
$local >> export ROS_MASTER_URI=http://10.0.0.1:11311
```
### Wifi:
```
$local >>export ROS_MASTER_URI=http://EFANG_ODROID.WV.CC.CMU.EDU:11311 #idk maybe this one
$local >>export ROS_MASTER_URI=http://quad-wleemoor.WV.CC.CMU.EDU:11311 #idk maybe this one
```

Then you should see locally all topics from ROS on the quad
```
$quad >> roscore
$local >> rostopic list
        (a few topics)
$quad>>roslaunch kumquad iris_bluefox_fisheye.launch
$local >> rostopic list
        (many topics)
```