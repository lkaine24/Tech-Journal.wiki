## Prerequisites

Three Ubuntu 20.04 servers. MySQL will be installed on each of these machines.

## MySQL Installation Steps

#### Install MySQL on each server

`sudo apt install mysql-server`

#### Set root password and change default security settings on each server

`sudo mysql_secure_installation`

#### Login to your first server and generate a UUID. MAKE SURE TO ONLY DO THIS ONCE

`mysql> SELECT UUID();`

## Wordpress Installation Steps

## MySQL Configurations

## Wordpress Configurations