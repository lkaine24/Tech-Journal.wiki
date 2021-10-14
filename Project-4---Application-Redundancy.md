## Prerequisites

Three Ubuntu 20.04 servers. MySQL will be installed on each of these machines.

## MySQL Installation Steps

#### 1.) Install MySQL on each server

`sudo apt install mysql-server`

#### 2.) Set root password and change default security settings on each server

`sudo mysql_secure_installation`

#### 3.) Login to your first server and generate a UUID. MAKE SURE TO ONLY DO THIS ONCE

`mysql> SELECT UUID();`

#### 4.) Append the following to /etc/mysql/my.cnf

```
[mysqld]

server_id=1
bind-address=0.0.0.0
gtid_mode=ON
enforce_gtid_consistency=ON
binlog_checksum=NONE

plugin_load_add='group_replication.so'
group_replication_single_primary_mode=OFF
loose-group_replication_group_name="<UUID>"
loose-group_replication_start_on_boot=OFF
loose-group_replication_local_address= "192.0.2.1:33061"
loose-group_replication_group_seeds="<server_1_IP>:33061, <server_2_IP>:33061, <server_3_IP>:33061"
loose-group_replication_bootstrap_group=OFF
report_host=<server_1_IP>
```

Server_id, local address, and report host changes depending on the server you are configuring

#### 5.) Restart mysql, login as root, and execute the following commands

```
mysql> SET SQL_LOG_BIN=0;
mysql> CREATE USER 'replication_user'@'%' IDENTIFIED WITH mysql_native_password BY 'EXAMPLE_PASSWORD';
mysql> GRANT REPLICATION SLAVE ON *.* TO 'replication_user'@'%';
mysql> FLUSH PRIVILEGES;
mysql> SET SQL_LOG_BIN=1;
mysql> CHANGE MASTER TO MASTER_USER='replication_user', MASTER_PASSWORD='EXAMPLE_PASSWORD' FOR CHANNEL 'group_replication_recovery';
mysql> SET GLOBAL group_replication_bootstrap_group=ON;
mysql> START GROUP_REPLICATION;
mysql> SET GLOBAL group_replication_bootstrap_group=OFF;
```

#### 6.) Ensure that server 1 joined the replication group successfully

`mysql> SELECT MEMBER_ID, MEMBER_HOST, MEMBER_STATE FROM performance_schema.replication_group_members;`

You should see your member ID, your member host, and the member_state should be online

#### 7.) Repeat steps 4-6 on server1 and server2

#### 8.) Create a database and ensure that it successfully replicates

## Wordpress Installation Steps

#### 1.) Install Wordpress on 2 CentOS machines

`wget https://wordpress.org/latest.tar.gz`

`tar -xzf latest.tar.gz`

#### 2.) Navigate to the Wordpress directory and create a backup of the sample config

`cp wp-config-sample.php wp-config.php`

#### 3.) Copy wordpress directory to web root and change permissions so apache can read/write to them

`cp -r wordpress/* /var/www/html`

`chown -R apache /var/www`

`chgrp -R apache /var/www`

`sudo chmod 2775 /var/www`

`find /var/www -type d -exec sudo chmod 2775 {} \;`

`find /var/www -type f -exec sudo chmod 0664 {} \;`

#### 4.) Change httpd configuration at /etc/httpd/conf/httpd.conf to allow /var/www/html overrides.

Find the configuration for /var/www/html in the conf file, and change the following:

`AllowOverride None` -> `AllowOverride All`

#### 5.) Update PHP repo and install Wordpress dependencies

`sudo yum install epel-release yum-utils`

`sudo yum install http://rpms.remirepo.net/enterprise/remi-release-7.rpm`

`yum-config-manager --enable remi-php73`

`yum install php php-common php-opcache php-mcrypt php-cli php-gd php-curl php-mysqlnd`

Ensure php is the correct version with `php -v`

#### 6.) Edit the following settings 

```
// ** MySQL settings - You can get this info from your web host ** //
/** The name of the database for WordPress */
define( 'DB_NAME', 'database_name_here' );
/** MySQL database username */
define( 'DB_USER', 'username_here' );
/** MySQL database password */
define( 'DB_PASSWORD', 'password_here' );
/** MySQL hostname */
define( 'DB_HOST', 'virtual_ip_of_databases_here' );
```

#### 7.) Enable http communication with mysql via selinux and restart apache

`setsebool -P httpd_can_network_connect_db 1`

`systemctl restart httpd`

## MySQL Configurations

## Wordpress Configurations