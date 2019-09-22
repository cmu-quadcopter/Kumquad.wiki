## Getting Started with Ubuntu and Terminal

In the following sections, and in the future, almost all development work will be done within the Ubuntu environment with substantial usage of the unix terminal. If you are not familiar with either of those, I encourage you to check out the Ubuntu and Terminal guides listed above. For now, here are a few tips, tricks, and notes:

### Ubuntu

* (For Mac users) All <kbd>CMD</kbd> based keyboard shortcuts in Ubuntu uses <kbd>CTRL</kbd> instead. e.g. <kbd>CMD</kbd>+<kbd>C</kbd> -> <kbd>CTRL</kbd>+<kbd>C</kbd>
* The Dashboard on the top left can be opened to search for applications and files similar to Windows Menu SearchBar or Mac Spotlight Search.
* The terminal can be opened by the keyboard shortcut: <kbd>CTRL</kbd>+<kbd>ALT</kbd>+<kbd>T</kbd>
* Applications can be locked to the Launcher by right-clicking on their icon, in a similar fashion as both other OS's.

### Terminal

* man [name of command] -> brings you to the documentation of any command

![man!](https://raw.githubusercontent.com/eric1221bday/CMU_Quadcopter_Documentation/master/gif/man.gif)

* ls [-a] -> lists out all elements in the current directory, -a reveals hidden files.

![look!](https://raw.githubusercontent.com/eric1221bday/CMU_Quadcopter_Documentation/master/gif/ls.gif)

* cd [..]/[~/Downloads] -> changes directory, .. denotes one directory upwards, and ~ denotes the home directory, typically /home/username/

![look!](https://raw.githubusercontent.com/eric1221bday/CMU_Quadcopter_Documentation/master/gif/cd.gif)

* rm [-rf] -> deletes files, -rf deletes directories

![look!](https://raw.githubusercontent.com/eric1221bday/CMU_Quadcopter_Documentation/master/gif/rm.gif)

* mkdir [-p] -> make directories(folders), -p allows for creation of nested directories

![look!](https://raw.githubusercontent.com/eric1221bday/CMU_Quadcopter_Documentation/master/gif/mkdir.gif)

* sudo -> run with root permission, use with caution and only when needed

![look!](https://raw.githubusercontent.com/eric1221bday/CMU_Quadcopter_Documentation/master/gif/sudo.gif)

* [sudo] apt install [package] -> As of 16.04 the command to install packages and programs in Ubuntu, may require sudo
* pressing the up and down arrow keys shows all previous commands, helpful with repeating long commands
* incomplete commands or file paths can be autocompleted by pressing <kbd>TAB</kbd>, two <kbd>TAB</kbd> presses will reveal multiple options if there are any
* copying and pasting in terminal uses <kbd>CTRL</kbd>+<kbd>SHIFT</kbd>+<kbd>C</kbd> and <kbd>CTRL</kbd>+<kbd>SHIFT</kbd>+<kbd>V</kbd>
* <kbd>CTRL</kbd>+<kbd>C</kbd> in terminal stops any program running on the current terminal
* <kbd>CTRL</kbd>+<kbd>SHIFT</kbd>+<kbd>T</kbd> opens a new tab on the terminal
* ~/.bashrc -> the bashrc file is a bash script that executes every time a new terminal instance is opened, useful for storing environmental variables or commonly run setup scripts

