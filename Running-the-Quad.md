# Running the Quad
## Start Code on the Drone
```
$quad>>cd sandbox/quadcopter
$quad>>source devel/setup.bash
```
Connect between quad’s ros and yours
```
$quad >> export ROS_IP=10.0.0.1
$quad >> roscore
```
### Ethernet:
```
$local >> export ROS_MASTER_URI=http://10.0.0.1:11311
$local >>rostopic list
```
### Wifi:
```
$local >>export ROS_MASTER_URI=http://EFANG_ODROID.WV.CC.CMU.EDU:11311 #idk maybe this one
$local >>export ROS_MASTER_URI=http://quad-wleemoor.WV.CC.CMU.EDU:11311 #idk maybe this one

$local >>rostopic list
```
## Running the quad:
Open another terminal and ssh into quad
```
$quad>>cd sandbox/quadcopter
$quad>>source devel/setup.bash
$quad >> export ROS_IP=10.0.0.1
$quad>>roslaunch kumquad iris_bluefox_fisheye.launch
```
### To Visualize:
```
$local>>rosrun rviz rviz
```
Ignore the error messages for:
```
[ INFO] [1550959257.610205306]: rviz version 1.12.16
[ INFO] [1550959257.610343057]: compiled against Qt version 5.5.1
[ INFO] [1550959257.610388689]: compiled against OGRE version 1.9.0 (Ghadamon)
[ INFO] [1550959258.168824301]: Stereo is NOT SUPPORTED
[ INFO] [1550959258.169098639]: OpenGl version: 3 (GLSL 1.3).
Couldn't find an AF_INET address for [robot-UP-CHT01]
```
### For April Tag:
1. add -> TF
2. add -> image
