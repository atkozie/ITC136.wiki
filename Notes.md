# ITC136: Intro to Linux Notes

## This is a place for code, notes, releases etc. for the **ITC136** class at SCC.

![](http://apprize.info/linux/pic.jpg)

-----------

### Terminal commands:

who: **whoami**

where: **pwd** (print working directory)

what: **ls** (list)

navigation: **cd** (change directory)

**ps**: process - displays all program processes running, such as Firefox etc.

**ps aux**: shows all the processes running

**ps aux | more**: shows all the processes running, and much more info:

   PID = process ID

   CPU - percentage of processor the process is using

   TTY - if outputting to a console it will have a TTY associated with it

   START = start time, in UNIX

   COMMAND - the command that initiated the process

**top**: lists processes by their load on the CPU, with other info

**ps aux | grep firefox**: will search in the processes for firefox

**kill 2083**: will kill process with PID of 2083. Find the PID using **ps aux**

**more**: command for paging through results one screenful at a time, with spacebar.

**ctrl-c**: press this to end a task, or simply pressing q

**[up arrow]** will bring up the last command entered

**lsof**: list of open files

**lsof | more**

**exit** - stop whatever it is you're doing, return to user prompt (i.e. from root prompt by sudo su etc.)

To launch a program:

**whereis libreoffice**: shows the path of the binary and other parts of the app.

**/usr/bin/libreoffice**: will start the libreoffice program. This is the binary path that is needed.

**man more**: man stands for _manual_. Takes you to the man page, where usable terminal calibration commands are listed.

**apt-get install git** - installs the git program.

**last** - shows who has logged in.

**top** - shows top 10 processes in order of CPU consumption.

**git** - displays all the git associated terminal commands.

**git clone https://github.com/atkozie/ITC236.git** - to establish and clone the repo on your local.

**git config** - sets things, for instance **git config user.name "atkozie"** - this will only work if you're in a cloned repo already, so clone and navigate to the repo on local first.

in results, you can search with a **[forward slash]**. Example: **/terminal** searches for terminal, it will be highlighted.

**ls /**: will show all the files in the root directory.
**ls -l**: will show all the top level file folders

**sudo** = superuser do
**sudo su** - command that gets to a root prompt

**cd ..** - change directory, goes up a directory

**man -help** or **man man** - manual help, or a manual of the manual command.
----------

general hierarchy of a computer:
______________
Hardware
OS -> kernel
Apps
User interface

System calls/libraries

Kernel, the core of the OS, controls:
CPU time
memory allocation
processes
additional resources such as ports, etc.
-Kernel is a prime target for security threats. 

Linux uses a monolithic kernel. A Monolithic kernel is an OS architecture where the entire operating system (which includes the device drivers, file system, and the application IPC) is working in kernel space.

----------

UNIX - created by Bell labs, which as a monopoly was not allowed to copyright UNIX. They collaborated with Berkeley among other organizations on UNIX. When Bell Labs was broken up, it put a hefty copyright on UNIX, preventing it from being free anymore. Berkeley rewrote something to replace UNIX, called BSD. Though similar, BSD kernel is not the same as the Linux kernel.

---------

Many different types of Linux OS. We're using Ubuntu, designed to be easy to install and use. Derived from a different type of Linux, called Debian, whose ethos is "militantly free tech support."

Ubuntu is owned by Canonical. You can buy licenses for it.

---------
Red Hat - another type of Linux, used on many large servers these days. Paid service, and stable. Likewise for Centos.

Fedora is a cutting edge Linux version, latest everything but less stable. Somewhat similar to Ubuntu in these respects.

Debian is a nice stable version, but not up to date and not exciting.

Ubuntu is cutting edge with lots of bells and whistles. Less emphasis on stability.

FreeBSD, openBSD, NetBSD. Very hands-off with support, for experts only. OSX uses BSD.
---------
When installing something on a Linux OS, your installation shifts with repositories of things to install, using package managers such as Zypper, Apt-Get and Yum. 

1. Zypper - works with Suse, OpenSuse
1. *Apt-Get - works with Debian and Ubuntu*
1. Yum - works with Red Hat, Fedora and Centos 

Ubuntu uses RPM packaging for downloads.
------
A properly configured Linux server is more secure than a Windows server. This is because it's tiny without much installed, so there's less to target.
---------
[Ubuntu user environments](https://renewablepcs.wordpress.com/about-linux/kde-gnome-or-xfce/)

For instance, *Gnome* essentially reproduces the Windows registry.
*Rat Poison* - a mouseless interface
-------

*Installing Ubuntu and a user environment*

Open the Hyper-V and the virtual machine we made
Search for and open Terminal
command sudo su to run at root in terminal, enter pw when prompted
command whoami confirms that you're operating as user root
to run an update, command **apt-get update**
to install, command **apt-get install**
**apt-get install kde-baseapps** = installs kde user environment

sudo stands for 'superuser do'

To remove: apt-get remove kubuntu-desktop
------
Installing packages on Linux: sudo apt-get update first, and then sudo apt-get install [whatever you're after]
Removing packages: apt-get remove [package to remove]
You can search for a package name using apt-cache search [keyword]
For instance, apt-cache search pdf would return all the packages that involved PDFs

----------
# Week 3 Notes
----------
## Licenses

GNU GPL - [here](https://tldrlegal.com/license/gnu-general-public-license-v3-(gpl-3)) is a human-readable version.

[Creative Commons License](https://en.wikipedia.org/wiki/Creative_Commons_license) - more commonly used for audio or video. Must include attribution. Artistic, not technical license, but relevant to technical work when artistic elements are included in a website, for example.

Generating a license: [this link](https://choosealicense.com/) is a tool for choosing the correct software license for a project.

Summary of MIT license: _a short license for software, which allows others to use your work, as long as they attribute it to you. They can make any modifications that they like to our work. You as the author take no responsibility for anything that they do with the work._

### The full text of the MIT license:

_Copyright (c) 2017 Adam Kozie_

_Permission is hereby granted, free of charge, to any person obtaining a copy_
_of this software and associated documentation files (the "Software"), to deal_
_in the Software without restriction, including without limitation the rights_
_to use, copy, modify, merge, publish, distribute, sublicense, and/or sell_
_copies of the Software, and to permit persons to whom the Software is_
_furnished to do so, subject to the following conditions:_

_The above copyright notice and this permission notice shall be included in all_
_copies or substantial portions of the Software._

_THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR_
_IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,_
_FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE_
_AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER_
_LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,_
_OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE_
_SOFTWARE._

To license a piece of work, a license.txt file or similar might be included into the release, put on a server for a website, etc. and made visible to the public.
--------

In Unix, everything is a file. Communication between apps/files happens through text. 
Swap refers an alt process to a part of the hard drive that's set aside for memory usage. 

Processes starting other processes is referred to as bootstrapping

CD Desktop/ - change directories to the desktop
echo "test" >> test.text: this will echo the word "test", and then redirect it with the >> symbols into a text file called "test.text", which is created in the working directory (in this case on the desktop).

-------------
## Week 4 Notes
------------
**SCP** - Secure Copy Protocol, similar to SFTP (secure file transfer protocol), securely encrypted, constant pipeline from server, etc. to your computer. Easy on Linux.

**SShd** = SSH, run on a service, or the SSh daemon.
a daemon is a computer program that runs as a background process, rather than being under the direct control of an interactive user.

**SSH** = Secure Shell. Gets you a login shell, probably BASH, on another computer. For operating network services securely over an unsecured network.[1] The best known example application is for remote login to computer systems by users.

**Perl and Python** - Interpreted scripted languages, the duct tape behind much of the internet. Perl is used for system administration, network programming, finance, bioinformatics, and other applications, such as for GUIs. It has been nicknamed "the Swiss Army chainsaw of scripting languages." Python is much more readable, however.

**C vs C++** - C++ is an OOP version of C. Both are compiled languages. 

**Java** is a general-purpose computer programming language that is concurrent, class-based, object-oriented, and specifically designed to have as few implementation dependencies as possible.

**dpkg** - (depackage) is a package manager for Debian-based systems. It can install, remove, and build packages.
**rpm** - is a command-line driven package management system capable of installing, uninstalling, verifying, querying, and updating computer software packages.

-------

## Week 5 Notes

**VIM** = VI Improved, a text editor

When viewing a configuration file in terminal, pressing the **x** key is a hotkey that will delete one letter.

**systemctl restart sshd** - will restart SSHD server. Or use **systemctl start** to start a program from command line.

**systemctl status sshd** - will tell you if the server is running, etc.

**q** - hitting the q key will quit a process in what's running in terminal
-------------
### Installing and configuring SSH

_apt-get install vim_

_apt-get install openssh-server_

_ls -ltra_

_vim sshd_config _

  _cp sshd_config sshd_config.orig_

  _vim sshd_config_

   _pwd_

   _ls -l_
 
  _diff sshd_config sshd_config.orig_

  _ls -ltra_
---------
### Adding Users

**sudo adduser bob** - will prompt for a new password.

**sudo visudo** - visudo combination of vim and sudo commands, will allow to edit a file called /etc/sudoers.tmp, which gives permissions for who gets to log in, do things, etc.

in the file, root is the root user and will generally have All permissions.

user1 for example could have a list of what they are allowed to do:

**user1 ALL= (root, bin, itc-136: admin, wheel) /bin/kill, /bin/systemctl**

**cd /etc/**  the passwd file is in the /etc folder

**cat passwd | less** view the password file

**cat shadow | less** the password is in this file

**man -k passwd** man -k allows a search for anything in a man (manual) page. k stands for keyword. So **man -k passwd** will return all files that have passwd as a keyword in them. You can then select further:

**man 5 passwd** - brings up a manual/index for the password file

---------------
## Week 6 Notes

To get to a computer when it has a dynamic IP address that has changed, you can still use the DNS. 

**adduser tom -c "he's really good"** - adds user with a comment.

**useradd** - does not create a home directory by default. Adding **-d** to the command will do this on Kubuntu.

difference: useradd is a component of adduser, whereas useradd will do the entire add task. You can confiugre what happens when you use the adduser command, in /etc/adduser.conf file. Get there with **vim /etc/adduser.conf**.

Add a user to all the machines on your network with the **LDAP** service. Stands for Lightweight Directory Access Protocol. Add user via LDAP and they become available on every machine. Likewise for removal.

RFC = request for comments.

IETF = [Internet Engineering Task Force](https://www.ietf.org/). They define the LDAP protocol. 

**ssh <username>@<ip address>** - to log in through SSH using the command line. **logout** to log out as this user. Linus uses cryptographic hashes to identify passwords and other info used during these connections. These hashes are in a file in/ssh folder.

'vim' is the text editor installed everywhere, so it's good to know. **vim** command is used to open files

**cd ~** is the command to get to your home (root) folder, no matter where you are, regardless of what the directory's name is. Become root.

**cd /etc/skel** - this is the directory used for cross-user actions.  

-------------------

### Week 7 Notes

**/var/log** contains logs for just about everything. For example it will show when you've sudo'ed, etc. 

**lastlog** - displays all the users on the server and when they logged in.

## Navigating VIM Editor

**cd Desktop** -> **history >> history.desktop** -> vim **history.desktop** - this will put the history, the last 1000 lines you've used in terminal, into a file called history.desktop. _if you use only one > symbol, it will rewrite over an existing file called history.desktop, so be careful!_

### Command Mode - starts with colon (:)

getting to a line: **:20** will take you to line 20, when in command mode.

**$** - the dollar sign key will take you to the end of a line. **0** - zero key brings you to start of line. **gg** will take you to the top of the file. **:$** takes you to the bottom.

**dd** - will delete a whole line. **u** will undo this. 

**/sudo** will search for all instances of 'sudo' in the file. **/** is the search function. **n** will take you to the next search match instance after searching.

**:split** will take you into a two-file, split screen workflow display. It will default to the top half of the terminal. So for instance typing **:split ~/.bashrc** will open your bashrc file in a window above the existing window, in this case the history.desktop file.

To get to the bottom half or to toggle between the two (or more if you split multiple times), command is **ctrl-ww**. 

**:%s/8/eight/gc** - this is a search and replace command. It will replace all '8' instances with 'eight'. **%s** is the search and replace command, followed by it parameters. **gc** stands for global confirmation. The confirmation will prompt you to confirm each change in order. Each of these substitutions can be undone with **u**. Without the **c** it will simply make all of the substitutions.

**:hide** will close the file in the window you're currently in, in a split.

Until exiting the program fully with **:q!**, all changes will be saved in the buffer only. While in the VIM editor, you're not editing history.desktop, you're editing history.desktop.swp. This is because the file is running. 

**w** will write without quitting.

### Insert Mode 

Press 'i' to enter insert mode. In this mode you can type freely in the file. Press **esc** key, and then **:wq** will write the changes. **:q!** will close without writing changes. You'll then be back in command mode. **!** is a force function, so **:wq!** will write and quit no matter what, even if there are errors.

### Paste Mode

Enter paste mode with **:set paste**. This mode allows for copying and pasting with formatting intact. Then press **i** and enter to paste the text.


--------

**top** - gives you a list of processes running on your system, their process ID (PID), and useful information on those processes, like how many CPU and memory resources they're using.

vi vs. vim = vi was the original editor, vim is an improved version.

*tcc -o hello hello.c** - this command tells the tiny C compiler to compile the 'hello.c' file code and output to 'hello'.

**./** - means 'in this directory'. So **./hello** will run the hello file that we just made in the current directory.

-----------
## Week 8 Notes

### Scripting

type **iamavar="look, I'm a variable!"** - this command in terminal will create a variable called iamavar. **echo $iamavar** will then echo the assigned string. 

This variable only exists in the current terminal as long as it's open. **export $iamavar** 

**df -h** - will tell you how much space you have used and still available on each file system. **du -h** shows the disk usage of the current directory or a specific file.

**df -h | grep "/dev/sda1" | awk '{print s5}'** - this will globally find all files with the /dev/sda1 characters in them, and then print (in the terminal) the 5th column of the line with that character string from the file.

**env | less** - the environment command will show all global exported variables.

---------
The shebang line = the first line of a bash script, it looked like **#!/bin/bash** in our new itc136 bash script file example.

**chmod** - change mode. We changed the mode of our itc136 file with **chmod +x /usr/local/bin/itc136**. The +x means we're making it executable, rather than just read/write. 

**echo $PATH** and then change it with **PATH="<new path>"**

-------
**free -m** - shows free memory and swap. **free -mh | grep Mem:** will show only free memory.

We make a variable out of the terminal command **free -mh | grep Mem:**. The command to set the variable is: **memfree=$( free -mh | grep Mem: | awk '{print $7}' )**. Then **echo $memfree** will display the free memory as if the whole terminal command line was typed.

**netstat** - shows all connections. **netstat | grep tcp** will show tcp connections only.
----------------
### Simple Scripting Screenshots:

![](https://raw.githubusercontent.com/atkozie/ITC136/master/IMG_6893.JPG)

![](https://raw.githubusercontent.com/atkozie/ITC136/master/IMG_6894.JPG)
----------------
**sudo mv stats.desktop /usr/shared/applications** - this will move (**mv**) the path of the stats.desktop script file.

-------------
## Week 10 Notes

Two types of scripts: those that do all their work within themselves and the existing machine environment; and those that work with user input.

script syntax: if, then, elif, exit

**cp /usr/local/bin/* .** - this will copy everything in /usr/local/bin directory into the _current_ working directory.

adding **./** before a script to run tells terminal to run it in the current directory. Example **./example_for_loop.sh** (from the ~/Desktop/ITC136 directory on my virtual machine).

**..** - means go up one level. Example **cd ../** will change to the above directory.

**.** - means current level.

If tests: [here](http://tldp.org/LDP/Bash-Beginners-Guide/html/sect_07_01.html) is a list of bash if tests.

-------------
## Week 10 Notes

### Important Directories

In the /home/ directory is where a bunch of common directories are located: Desktop, Videos, Music, etc. Each user will have their own /home/ directory, to lock each one down. This is generally all that needs to be backed up to prevent file loss. 

Users can write files to their own home directory without additional permissions. They can also write to the /tmp/ directory.

The /var/ directory stores the /log/ folder, mail, etc. Files that are semi-permanent but are constantly being manipulated. For example the printing queue.

/etc/ - stores config, ssh server, other important deep system stuff. skel, passwd, ssh, shadow etc.

/boot/ - stores boot-up items

/bin/ - stores user binaries

/sbin/ - stores system binaries

/lib/ - libraries

/dev/ - devices and device drivers

/share/ - fonts, pics, icons etc that are used by all users across a machine.

/opt/ - optional, more commonly found on Solaris machines or BSD.

/usr/local/ - will have bin, lib, sbin, ssh

-------
### Finding Files

To find where a binary file called ifconfig is: **whereis ifconfig**. 

Some machines also have the **locate** command. It will accurately find the latest requested instance. This may _not_, however, show all instances of the file if there are multiples. 

**which ifconfig** which command gives complete information, but only one output, of what is in the path. Useful because it is bounded to the current path.


