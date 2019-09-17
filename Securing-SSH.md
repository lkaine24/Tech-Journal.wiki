* In this lab I secured SSH from remote root access on centOS.

The first thing I did was login as the root user on dhcp01.

Then I entered the command, "nano /etc/ssh/sshd_config"

I scrolled down and changed PermitRootLogin from "yes" to "no".

To test this, I tried to remotely login to dhcp01 via ssh on ad01.

I then checked the logs by doing the command, "cat /var/log/secure | grep "not met"".

Users are not allowed to login remotely to dhcp01 if their userid is lower than 1000.