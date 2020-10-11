
###  Official Instructions: [ROS Wiki](http://wiki.ros.org/kinetic/Installation) 
#### 1) Navigate to Microsoft Store
#### 2) Search for "Ubuntu 16.04"
#### 3) Scroll down and click on the app named "Ubuntu 16.04 LTS" 
###      NOTE: THIS SOFTWARE SHOULD BE FREE 
![Microsoft Store](https://github.com/cmu-quadcopter/wiki-photos/blob/master/Microsoft%20Store.PNG?raw=true)
#### 4) Install, Launch, and set your password (Remember it because you will need it later).
#### 5) You should be done! Now proceed to "[Installing ROS](https://github.com/cmu-quadcopter/Kumquad/wiki/Installing-ROS)"


# Checking if this works for our purposes:

## ROS INSTALLATION
This works exactly the same way that one would install ROS as per the page "Installing ROS"

## ROS TUTORIALS
This setup has so far been working for the ROS Tutorials. There are some things you have to do if you would like to run any graphical software (GUIs), however. See "GUIs with Ubuntu on Windows".

## RUNNING THE QUADCOPTER
To be determined!

## GUIs with Ubuntu on Windows
If you would like to run any nodes which use GUIs (e.g. turtlesim) using Ubuntu, you will most likely get an error that says something like:

QXcbConnection: Could not connect to display
Aborted (core dumped)

The reason for this, on a really high level, is that Ubuntu is not the native terminal for Windows, so it cannot directly access all native graphics rendering capabilities. You will need to use an auxiliary software to access these capabilities.

This software is some form of XServer for Windows. There are different ways you can get (or may already have) this software.

(1) If you have installed MobaXTerm, or another software that has an 'X' in it and is used for bash-related purposes, you may see the following symbol in the program:

![XServerImage](https://github.com/cmu-quadcopter/wiki-photos/blob/master/XServerImage.JPG?raw=true)

If so, then you may wish to try clicking on that symbol and discovering whether you can control an XServer being on or off using settings in this program. If so, set the setting to "on" and leave that program running while you use Ubuntu with GUIs.

(2) Download the XServer software by either:

(a) Downloading MobaXterm. This may be helpful if you wish to have another software to allow you to SSH in the future. Please download the free version, not the one you have to pay money for!
Site: [https://mobaxterm.mobatek.net/download.html](https://mobaxterm.mobatek.net/download.html)

(b) Downloading XMing XServer. Site for Directions: [https://sourceforge.net/projects/xming/](https://sourceforge.net/projects/xming/)
1. After downloading from sourceforge, choose multiple windows and display number = 0 (then press next button)
2. Then start no client (press next button)
3. Don't touch anything on the this page
4. Your done, it will be running in the background (can tell by pressing the little arrow on the bottom right of the taskbar)

Disclaimer: Please Please Please, for any software you ever download, make an informed decision of what software to download onto your computer and when! Know which version to download, what this may conflict with, and make sure you trust the software provider.


## Now, before you run any GUI programs, do the following in Ubuntu, and you should be solid! 
Look at your Xserver software to see the IP (in MobaXTerm you can hover over the XServer button on the top right or go digging through the XServer files) and enter the following line
export DISPLAY=<YOUR IP HERE>
with <YOUR IP HERE> replaced with your IP.