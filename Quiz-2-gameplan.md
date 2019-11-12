Lucas Kaine


1. Networking

nmtui, set up IP in 10.0.4.x range, default gateway etc

2. Create sudo user

useradd [name_goes_here]
usermod -aG wheel [name_goes_here]

3. Secure SSH

You gotta be root for this so sudo -i
nano /etc/ssh/sshd_config
change PermitRootLogin to “no”

4. Domain Join (Could work with nmtui but idk *shrug*)

sudo yum install realmd samba samba-common oddjob oddjob-mkhomedir sssd

realm join --user=your-domain-admin-username@yourdomain.local yourdomain.local realm list

User is the user that you want to use, the username of the domain admin, and then the domain is the order of how you enter that command.

5. Adjust DNS

Add A and PTR records.

6. Install HTTP server

sudo yum install httpd
sudo systemctl start httpd.service
sudo systemctl enable httpd.service
sudo firewall-cmd --zone=public --add-port=80/tcp --permanent
sudo firewall-cmd --zone=public --add-port=443/tcp --permanent
sudo systemctl restart httpd
To find public IP if you can’t, type : ip addr show eth0 | grep inet | awk '{ print $2; }' | sed 's/\/.*$//'

7. Install MySQL

sudo yum install mariadb-server mariadb
sudo systemctl start mariadb
sudo systemctl enable mariadb.service

8. Install PHP

sudo yum install epel-release yum-utils
sudo yum install http://rpms.remirepo.net/enterprise/remi-release-7.rpm
(rpm -Uvh "https://rpms.remirepo.net/enterprise/remi-release-7.rpm") maybe?
yum-config-manager --enable remi-php71
sudo yum-config-manager --enable remi-php72
yum-config-manager --enable remi-php73
yum install php php-mysql php-gd
sudo systemctl restart httpd.service
firewall-cmd --reload

9. Test if PHP setup was successful (optional)

Nano /var/www/html/info.php
<?php phpinfo(); ?>
Go to workstation and type in http://your_server_ip/info.php
If it works you did it right if not yikes
‘Php -v’ should show version 7

10. Create MySQL Database and User for Wordpress

Mysql -u root -p (just press enter when it asks for a password)
CREATE DATABASE wordpress;
CREATE USER wordpressuser@localhost IDENTIFIED BY ‘password’;
GRANT ALL PRIVILEGES ON wordpress.* TO wordpressuser@localhost IDENTIFIED BY ‘password’;
FLUSH PRIVILEGES;
Exit

11. Install wordpress

Sudo yum install php-gd (eh?)
Sudo service httpd restart
Cd ~
Wget http://wordpress.org/latest.tar.gz
Tar xzvf latest.tar.gz
Rsync -avP ~/wordpress/ /var/www/html/
Mkdir /var/www/html/wp-content/uploads
Chown -R apache:apache /var/www/html/*

12. Configure wordpress

Cd /var/www/html
Cp wp-config-sample.php wp-config.php
Nano wp-config.php
Fill in params with the info for the database you created

13. Complete installation through the web interface

Go to workstation and type in https://ip_of_server /wp-admin/install.php
