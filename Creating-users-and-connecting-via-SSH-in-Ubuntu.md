## Configuring the SSH Server

**apt-get install vim** will install the VIM editor if needed

**apt-get install openssh-server** will install Open SSH

Change directories to /etc/ssh, the **cp sshd_config sshd_config.orig** to make a copy of the config file to work from.
  
**vim sshd_config** to open the file in VIM. On line 52, remove the hash mark from <#PasswordAuthentication yes> to uncomment it.

Restart with **systemctl restart sshd**

## Adding Users

In terminal on the virtual machine, enter command **sudo adduser [new user name]** - This will create a new user. It will prompt for a new password and other info.

![](https://raw.githubusercontent.com/atkozie/ITC136/master/unnamed.jpg)

Then, find your virtual machine's IP address with the **ifconfig** terminal command. 

## Connect from another machine and login as the new user: 

Open the Putty app. Enter the IP address from the virtual machine in the field and press enter. 

![](https://raw.githubusercontent.com/atkozie/ITC136/master/Putty.png)

You will be prompted to enter a username to login as. When entered it will want your password as well.

![](https://raw.githubusercontent.com/atkozie/ITC136/master/enter%20username%20on%20SSH.png)

Connected!
![](https://raw.githubusercontent.com/atkozie/ITC136/master/connect%20via%20SSH.png)
