# Problems in Ubuntu

### I have installed ROS, and roscore used to work. However, now it does not.
Look at your bash file. Type vim ~/.bashrc and check if the following line is in the bash file (should be at the end): 

source /opt/ros/kinetic/setup.bash

If it is not, add it. If it is and there are lines after it, comment out the lines after it.
Then type <esc> :wq to exit vim. In Ubuntu, run source ~/.bashrc

Then try running roscore again. 

# Problems elsewhere