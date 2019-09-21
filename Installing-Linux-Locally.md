# *Use Ubuntu 16.04*

ROS Kinetic works with Ubuntu 16.04. If you're running Linux, but not 16.04, check whether ROS Kinetic is compatable with what you're running before going further.

# Linux Install for CMU Quadcopter Group

for original documentation, consult:

* [Official ROS Installation Guide](http://wiki.ros.org/kinetic/Installation/Ubuntu)
* [ROS Documentation](http://wiki.ros.org)
* [Ubuntu Installation on VMWare Workstation](https://betanews.com/2012/08/29/how-to-install-ubuntu-on-vmware-workstation/)
* [Ubuntu Installation on VMWare Fusion](http://hplgit.github.io/teamods/ubuntu/vmware/mac.html)
* [Official Ubuntu 16.04 Desktop Guide](https://help.ubuntu.com/lts/ubuntu-help/index.html)
* [Unix Terminal Quickstart](http://www.stat.rice.edu/~bhatticr/tutorials/UnixQuickStart.pdf)

Tutorials are available for multiple different methods of installing Linux locally. Generally, methods that are more commonly used and have been used more recently are more likely to work without errors.

## List of Methods on this Wiki:
Pick one of these and complete it, then read on:

* [Installing Linux Locally (VMWare)](https://github.com/cmu-quadcopter/Kumquad/wiki/Installing-Linux-Locally-(VMWare)): VMWare is a paid virtual machine application that CMU provides students with for free. It is faster and generally has fewer errors than VirtualBox. We don't know of any issues with working on the quadcopter project in this environment. Versions are available for Mac and Windows.
* [Installing Linux Locally (WSL)](https://github.com/cmu-quadcopter/Kumquad/wiki/Installing-Linux-Locally-(WSL)): Windows Subsystem Linux is a beta product from Microsoft allowing Linux commands and programs to work inside the Windows operating system. It is a terminal by default, and can be extended with programs like XMing to show Linux program GUIs. At time of writing, there are 2 known obscure bugs that a user of WSL will encounter when trying to work on the quadcopter project. Workarounds for both exist and will eventually be added to this wiki.
* [WINDOWS: A Simpler Way to Install Ubuntu (and checking if it works)](https://github.com/cmu-quadcopter/Kumquad/wiki/WINDOWS:-A-Simpler-Way-to-Install-Ubuntu-(and-checking-if-it-works)): The windows store offers an application version of Linux to run in Windows. This takes only 1-2 minutes to get working, and we don't know of any issues with working on the quadcopter project in this environment.

## Once you're done

### How to check if you got it working

**Check your version:**

Try typing ``lsb_release -a`` into the terminal and pressing return. You should see something like the following:
```
user@COMPUTER:~$ lsb_release -a
No LSB modules are available.
Distributor ID: Ubuntu
Description:    Ubuntu 16.04.3 LTS
Release:        16.04
Codename:       xenial
```
"Release: **16.04**" is what we're looking for. ROS Kinetic may not run on other Ubuntu releases.

**Try installing an app:**

Let's check if you can install new software, since this will be important for [Installing ROS](https://github.com/cmu-quadcopter/Kumquad/wiki/Installing-ROS). We use apt in that installation, so lets try to use that to install ``sl`` (steam locomotive)

1. Type ``sl`` into the console. You should see some kind of error message, since sl isn't installed yet.
2. Type ``sudo apt-get install sl`` into the console.
3. Enter your password if necessary.
4. You should see several lines of output as Ubuntu starts to install the software, then it may ask you if you want to install it. Enter ``y`` if asked and wait for the installation to finish.
5. Type ``sl`` into the console. You should now see a lovely animation of a steam locomotive as a result.

(What is ``sl`` for anyways? The reason ``sl`` was created is because ``ls`` is one of the most common commands in Linux, so ``sl`` is one of the most common typos. The steam locomotive is a joke application that plays an animation of a steam locomotive whenever you make that typo. There are a few variations on the animation that you can try to find if you want)

### Where to go next

If you're new to working with Linux, consider visiting the [Useful Notes About Ubuntu and Terminal](https://github.com/cmu-quadcopter/Kumquad/wiki/Useful-Notes-About-Ubuntu-and-Terminal) page. 

If you generally know how to navigate and work in a Linux terminal, then you're ready for [Installing ROS](https://github.com/cmu-quadcopter/Kumquad/wiki/Installing-ROS).