This page explains how to use VMWare to create a local version of Linux. Instructions are available for Windows and Mac. Virtual Machines run slower than most other methods of running Linux locally, but they are much easier to set up than a dual boot and avoid some of the obscure errors associated with applications like WSL.

## Installing the Ubuntu on a VM

First, head to [Ubuntu 16.04.5 LTS (Xenial Xerus)](http://releases.ubuntu.com/16.04/) page, and download Ubuntu 16.04.2 LTS Desktop, or whichever is the most recent LTS release, WITH THE VERSION BEGINNING WITH "16.04". The downloaded file should be an iso. (We need a virtual machine to be able to use this file, don't worry because it doesn't do anything by itself.)
It is better to download the Desktop version, the server version is possible, but it is basically a single terminal.

Second, go to [CMU Computing Services for VMWare](https://www.cmu.edu/computing/software/all/vmware/index.html). Then click on the quick links on the right to access the VMWare Campus Webstore.

### For Windows

After login, add **VMWare Workstation 15** to cart, and "buy" it. After which you should be given a download link and a license key. Install the program as normal and enter the license key. If you have trouble, look below for pictures. After installation, follow below steps:

1. Open VMware Workstation and click on "New Virtual Machine".
2. Select "Typical (recommended)" and click "Next".
3. Select "Installer disc image (ISO)", click "Browse" to select the Ubuntu ISO file, click "Open" then "Next".
4. You have to type in "Full name", "User name" that must only consist of lowercase and numbers then you must enter a password. After you finished, click "Next".
5. You can type in a different name in "Virtual machine name" or leave as is and select an appropriate location to store the virtual machine by clicking on "Browse" that is next to "Location" -- you should place it in a drive/partition that has at least 20GB of free space. After you selected the location click "OK" then "Next".
6. In "Maximum disk size" **you should allocate at least 20GB** for ROS and it's attendant libraries. Some files we will be dealing with (ROSBags) may be large
7. Select "Store virtual disk as a single file" for optimum performance and click "Next".
8. Click on "Customize" and go to "Memory" to allocate more RAM -- 2GB is the minimum, if possible allocate half your available RAM.
9. Go to "Processors" and select the "Number of processors" that for a normal computer is 1 and "Number of cores per processor" that is 1 for single core, 2 for dual core, 4 for quad core and so on -- this is to insure optimum performance of the virtual machine.
10. Click "Close" then "Finish" to start the Ubuntu install process.

## For Mac

After login, add **VMWare Fusion 11 (for Mac OS X)** to cart, and "buy" it. After which you should be given a download link and a license key. Install the program as normal and enter the license key. If you have trouble, look below for pictures. After installation, follow below steps:

1. Launch VMWare Fusion
2. Click on File - New and choose to Install from disc or image.
3. Click on Use another disc or disc image and choose your .iso file with the Ubuntu image.
4. Choose Easy Install, fill in password, and check the box for sharing files with the host operating system.
5. Choose Customize Settings and make the following settings (these settings can be changed later, if desired).
6. Processors and Memory: Set a minimum of 2 GB, preferably half of your total RAM. Also give it half of your processors
7. Hard Disk: Choose how much disk space you want to use inside the virtual machine (20 GB is considered a minimum).
8. Choose where you want to store virtual machine files on the hard disk. The default location is usually fine. The directory with the virtual machine files needs to be frequently backed up so make sure you know where it is.
9. Ubuntu will now install itself without further dialog, but it will take some time.
10. After installation, if you are on a Mac with retina display, go to Virtual Machines -> Settings -> Display, and check "Use full resolution for Retina Display". Now you may adjust window size at will and resolution wil compensate.

Note: There may be a problem after installing VMWare and Ubuntu where when you tried to open Ubuntu, it would load indefinitely and the whole application could only be closed through the Task Manager. This was resolved by restarting the computer. 

### Pictures
Key can be found under the view details after the purchase page.
![How did you get to the wiki?](https://github.com/cmu-quadcopter/wiki-photos/blob/master/Screen%20Shot%202019-01-26%20at%204.38.37%20PM.png)

![](https://github.com/cmu-quadcopter/wiki-photos/blob/master/Screen%20Shot%202019-01-26%20at%204.39.25%20PM.png)
![](https://github.com/cmu-quadcopter/wiki-photos/blob/master/Screen%20Shot%202019-01-26%20at%204.39.48%20PM.png)

## Extra
(can copy from orig computer to vmware and vice versa, if not isolated)
(if does not work, reboot the vm, like restart the vm not just quit and reopen)   
Ctrl + Shift + v => paste in terminal  
Ctrl + v => paste not in terminal  
Ctrl + Shift + c => copy in terminal  
Ctrl + v => copy not in terminal