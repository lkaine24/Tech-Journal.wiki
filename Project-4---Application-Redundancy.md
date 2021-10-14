## Prerequisites

Three Ubuntu 20.04 servers. MySQL will be installed on each of these machines.

## MySQL Installation Steps

#### Install MySQL on each server

`sudo apt install mysql-server`

#### Set root password and change default security settings on each server

`sudo mysql_secure_installation`

#### Login to your first server and generate a UUID. MAKE SURE TO ONLY DO THIS ONCE

`mysql> SELECT UUID();`

#### Append the following to /etc/mysql/my.cnf

```
[mysqld]

server_id=1
bind-address=0.0.0.0
gtid_mode=ON
enforce_gtid_consistency=ON
binlog_checksum=NONE

plugin_load_add='group_replication.so'
group_replication_single_primary_mode=OFF
loose-group_replication_group_name="00000000-1111-2222-3333-444444444444"
loose-group_replication_start_on_boot=OFF
loose-group_replication_local_address= "192.0.2.1:33061"
loose-group_replication_group_seeds="<server_1_IP>:33061, <server_2_IP>:33061, <server_3_IP>:33061"
loose-group_replication_bootstrap_group=OFF
report_host=192.0.2.1
```

## Wordpress Installation Steps

## MySQL Configurations

## Wordpress Configurations