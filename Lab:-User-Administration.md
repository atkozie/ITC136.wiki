### Who has logged in?  (via ssh and via the terminal)

Use the **last** command to display a list of everyone who has logged in to your machine.![](https://raw.githubusercontent.com/atkozie/ITC136/master/IMG_6825.JPG)


### Who is currently logged in?

Find out who is currently logged into your machine with the **who -u** command. This will include your own account. It will display the username and the pid (over on the right).

### Disable a user

cd to /etc/skel, and use the **vipw** command to open the passwd file with vim or nano. It will display all the users in the file. 

Replace /bash with /nologin on these user lines in the file. Save the file. This will disable their ability to log into your machine.![](https://raw.githubusercontent.com/atkozie/ITC136/master/IMG_6824.JPG)


### Log a user out of your machine (without disabling their account... pretend they left for vacation and forgot to log out.)

The **who -u** command will display the user's pid. Use the **kill <pid>** command to log that pid/user out.
![](https://raw.githubusercontent.com/atkozie/ITC136/master/IMG_6823.JPG)

### Remove a user from the system along with their home dir

First, kill the user's processes if any with the **killall -9 -u <username>** command.
![](https://raw.githubusercontent.com/atkozie/ITC136/master/IMG_6826.JPG)

Then, use the **deluser --remove-home <username>** command to remove the user and their home directory from your machine. You'll need to use sudo to do this as root.
![](https://raw.githubusercontent.com/atkozie/ITC136/master/IMG_6828.JPG)

### If you wanted a file to be automatically copied to the home dir of every new user you create, where would you put it?

To have any new user have a file or folder automatically, simply put that file or folder into the /etc/skel directory.

### If you wanted a script to execute each time a user logged in, where would you put it?

You would add it to the /etc/profile.d directory.