# About

This page will teach you how to download all of our code onto your computer so that you can run it using recorded ros data (bag files) and see how our code responds. You can even edit the code and see how the response changes (although, of course, your laptop isn't a quadcopter, so you won't get to see how the flight changes).

This page assumes you have a basic understanding of Linux, ROS Nodes, ROS Workspaces, ROS Bags, and Git. If you aren't sure if you know these topics, then consider reviewing them if any of the instructions below don't make sense to you.

# Getting our code set up

This is the hard part. ROS workspaces are inextricably linked with the computer they are created on, so we cannot simply bundle up the workspace and let you download it. You will need to create the workspace and then download all of the required packages into it.

## Create a Workspace

This is an abreviated version of [this ROS tutorial](http://wiki.ros.org/catkin/Tutorials/create_a_workspace)

First choose/create the directory you want your workspace to be in. The workspace will be entirely contained in a folder in this directory called ``catkin_ws``

Navigate to where you want your workspace to go in the terminal, then type the following command:

```
mkdir -p ./catkin_ws/src
```

This will create the folder ``catkin_ws`` with the folder ``src`` inside it.

Navigate into the workspace (``cd catkin_ws``) and run the following command:

```
catkin build
```

<details><summary>No LSB modules available error</summary><p>

If you encounter this error, run 

```
sudo apt-get install lsb-core
```

then try ``catkin build`` again

</p></details>

This will set up the needed files and directories for this to be a catkin workspace. You should see new folders ``build`` and ``devel`` as well as the new file ``CMakeLists.txt`` in the ``src`` folder. You can now source this workspace with the command ``source devel/setup.bash`` and if you run ``echo $ROS_PACKAGE_PATH`` you will see it includes the directory of this workspace.

Normal ROS commands like ``roscore`` will work now, but this directory doesn't include any of our code yet, so they are all equivalent to just running the commands from your base ROS installation. So let's add our code now.

## Install Required Packages

Catkin is advanced enough that we can add our code by just dropping it into the ``src`` folder as packagees and then running ``catkin_make`` again to compile everything.

Specifically, we need to put the following packages into the ``src`` folder 

```
apriltags      bluefox2     kumquad           
apriltags-cpp  camera_base  image_undistort  nlopt    
```

These can be found at the following locations:

* apriltags: [https://github.com/cmu-quadcopter/apriltags](https://github.com/cmu-quadcopter/apriltags)
* apriltags-cpp: [https://github.com/cmu-quadcopter/apriltags-cpp](https://github.com/cmu-quadcopter/apriltags-cpp)
* kumquad: [https://github.com/cmu-quadcopter/Kumquad](https://github.com/cmu-quadcopter/Kumquad)
* bluefox2: [https://github.com/KumarRobotics/bluefox2](https://github.com/KumarRobotics/bluefox2)
* camera_base: [https://github.com/KumarRobotics/camera_base](https://github.com/KumarRobotics/camera_base)
* image_undistort: [https://github.com/ethz-asl/image_undistort](https://github.com/ethz-asl/image_undistort)
* nlopt: [https://github.com/ethz-asl/nlopt](https://github.com/ethz-asl/nlopt)

With everything installed, it's time to compile it all and hope!

## Compile Everything

To compile, just run the following command (note, you have to run this in ``catkin_ws``, not ``catkin_ws/src`` or any other subfolder):

```
catkin build
```

If you don't see any obvious error messages and it looks like the eight packages you just added were found and compiled, then chances are the command worked properly! You may see warnings like 'CGAL not found' or 'nlopt not found', but this should be fine as long as it compiles. If you see errors, check the debugging information below:

### Debuging

<details><summary>Could not find a package configuration file provided by "mavros" with any of the following names:</summary><p>

If you get this error:

```
-- Could not find the required component 'mavros'. The following CMake error indicates that you either need to install the package with the same name or change your environment so that it can be found.
CMake Error at /opt/ros/kinetic/share/catkin/cmake/catkinConfig.cmake:83 (find_package):
  Could not find a package configuration file provided by "mavros" with any
  of the following names:

    mavrosConfig.cmake
    mavros-config.cmake

  Add the installation prefix of "mavros" to CMAKE_PREFIX_PATH or set
  "mavros_DIR" to a directory containing one of the above files.  If "mavros"
  provides a separate development package or SDK, be sure it has been
  installed.
Call Stack (most recent call first):
  CMakeLists.txt:11 (find_package)
```

Then you need to install the mavros package for ros. Try the following command to do so:

```
sudo apt-get install ros-kinetic-mavros ros-kinetic-mavros-extras
```

</p></details>

<details><summary>Failed to process package 'image_undistort'</summary><p>

If you get this error:

```
[ 66%] Building CXX object CMakeFiles/image_undistort_nodelet.dir/src/undistorter.cpp.o
c++: internal compiler error: Killed (program cc1plus)
Please submit a full bug report,
with preprocessed source if appropriate.
See <file:///usr/share/doc/gcc-5/README.Bugs> for instructions.
CMakeFiles/image_undistort_nodelet.dir/build.make:254: recipe for target 'CMakeFiles/image_undistort_nodelet.dir/src/image_undistort.cpp.o' failed
make[2]: *** [CMakeFiles/image_undistort_nodelet.dir/src/image_undistort.cpp.o] Error 4
make[2]: *** Waiting for unfinished jobs....
CMakeFiles/Makefile2:794: recipe for target 'CMakeFiles/image_undistort_nodelet.dir/all' failed
make[1]: *** [CMakeFiles/image_undistort_nodelet.dir/all] Error 2
Makefile:138: recipe for target 'all' failed
make: *** [all] Error 2
<== Failed to process package 'image_undistort': 
  Command '['/home/(user)/sandbox/quadcopter/catkin_ws/devel_isolated/bluefox2/env.sh', 'make', '-j4', '-l4']' returned non-zero exit status 2

Reproduce this error by running:
==> cd /home/(user)/sandbox/quadcopter/catkin_ws/build_isolated/image_undistort && /home/(user)/sandbox/quadcopter/catkin_ws/devel_isolated/bluefox2/env.sh make -j4 -l4

Command failed, exiting.

```

Then you need to install opencv for ROS, which image-undistort relies on. You can do so with the following command:

```
sudo apt-get install libopencv-dev 
```

</p></details>

<details><summary>cmake the source does not match the source used to generate cache</summary><p>

If you get this error:

```
CMake Error: The source "/home/(user)/(path)/catkin_ws/src/(package)/CMakeLists.txt" does not match the source "/home/(user)/(path)/catkin_ws/src/(package)/CMakeLists.txt" used to generate cache.  Re-run cmake with a different source directory.
```

Then you have an outdated ``build/CMakeCache.txt` or ``build_isolated/catkin_make_isolated.cache`` folder. Remove it (or the entire ``build`` folder) and try again; the correct one will automatically generate when you rerun the make command

</p></details>

<details><summary>c++: internal compiler error: Killed (program cc1plus)</summary><p>

If you get this error:

```
c++: internal compiler error: Killed (program cc1plus)
Please submit a full bug report,
with preprocessed source if appropriate.
See <file:///usr/share/doc/gcc-5/README.Bugs> for instructions.
```

Then you probably ran out of memory during compiling. Try allocating your vm more memory or running ```catkin build -p2 -j8``` instead. This limits the number of build processes run in parallel so the VM doesn't run out of RAM during the build command.

</p></details>

# Conclusion

Now you're ready to [run our code](https://github.com/cmu-quadcopter/Kumquad/wiki/How-to-Launch-our-Code)!