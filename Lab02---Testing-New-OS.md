A new version of CentOS came out! Hooray! With a new version of an OS, there always comes some changes, and this lab is meant to test some of them out. This lab focused mainly on Cockpit, a web interface GUI that can remotely control the primary server it is installed on, and even other secondary servers as well.

First things first, we had to create a sudo user. "User add lucas.kaine-adm" 

Add a password with "passwd lucas.kaine-adm"

finally add the user to the wheel group with "usermod -aG wheel lucas.kaine-adm"

To disable root ssh access do "vi /etc/ssh/sshd_config"

Make sure the line for permit root login is uncommented and looks like "PermitRootLogin no"

We were given a new VM called centos8-sys265. Just like any other VM, we had to network it. To change the hostname of the VM, nmtui was used. The hostname was changed to test-lucas. Unlike other VMs, we networked this one using a new command nmcli. 

**Networking using nmcli**

The command I used was "nmcli con mod ens192 ipv4.addresses 10.0.5.234/24". 

Also a weird thing about centOS8 is that network.service no longer exists. To reset the network now, you have to use the command "nmcli networking off" and then "nmcli networking on".

**Cockpit Start**

To start the cockpit service enter the command "sudo systemctl enable --now cockpit.socket"

**Join test-lucas to domain**

To join a Linux machine to the domain, there are a couple of commands that must be executed. Listing them here,

sudo dnf install realmd sssd oddjob oddjob-mkhomedir adcli samba-common samba-common-tools krb5-workstation

realm join lucas.local -U Administrator

**Add Windows Domain Admins group to sudoers**

Enter command "sudovi"

Under the line "## Allows people in grouip wheel to run all commands", write this new line:

%domain\ admins@lucas.local ALL=(ALL) ALL

**How To Add Dashboard Feature and new test system**

To add a dashboard feature, all you have to do is download it. You use the command "yum install cockpit-dashboard". That does the trick

Adding the test system isn't that bad either. Enter these sets of commands:

sudo yum install cockpit

sudo systemctl enable --now cockpit.socket

sudo firewall-cmd --permanent --zone=public --add-service=cockpit

sudo firewall-cmd --reload

These commands install and enable cockpit, and allow it through the firewall.

Now, go to the dashboard, and click the blue plus button next to servers.

Enter the IP of the server you want to monitor, and enter the username and password that will be used to ssh in.

All done!

**Challenges**

This is one of those labs where you spend 4 hours trying to figure something out and in the end it was a really simple fix. It took me a very long time to figure out how to add the dashboard onto the GUI. I tried adding a json file for the server to read, adding the server in /etc/hosts, and others but nothing was working. All the documentation online had the dashboard when they first booted the GUI up. Turns out, in centOS8, the dashboard isn't installed by default. So all I had to do was simply "yum install cockpit-dashboard" and that was it. Laughed to myself when I figured this out.

**Items to Research**

[[CentOS8 Changes]]

[[nmcli]]

[[Cockpit]]