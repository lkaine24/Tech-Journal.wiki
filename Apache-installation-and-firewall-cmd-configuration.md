- In this lab we configured the web01 box to be a web server. To do this we installed apache, made our own webpage, and put a PHP script on that webpage.

- First, use nmtui to change the IP and hostname of web01.
- Next created a named sudo user.
- Next, make sure you disable root ssh access. For this you go to /etc/ssh/sshd_config and change PermitRootLogin to "no".
- Next, install httpd (apache) by using the command "yum install httpd"
- Next, to add port 80 to the firewall, use the command "sudo firewall-cmd --zone=public --add-port=80/tcp --permanent". To add port 443 just replace 80 with 443.
- Remove the welcome file and add a new one to /var/www/html/ called index.html
- Install PHP with the command "yum install php"
- Restart httpd
- Write any script in the file /var/www/html/index.php

Mistakes:
After adding the ports I tried to restart the network with the command "systemctl restart httpd.service". While this command did restart httpd, it didn't restart my firewall so my new ports were not being added. I ended up figuring this out and used the command "sudo firewall-cmd –reload". My new ports then showed up.





