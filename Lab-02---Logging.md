**How to add custom rsyslog config**

Comment lines under UDP and TCP syslog reception in /etc/rsyslog.conf on logging server

Create new file on logging server called /etc/rsyslog.d/03-sec350.conf

`wget http://sec350webserver/sec350/03-sec350.conf`

restart rsyslog service

repeat tests in previous labs

Add line to sec350.conf on web server `authpriv.* @logserverip`

**Send vyos logs to logging server**

In config mode on vyos type `set system syslog host <logserverip> facility authpriv level info`

**Install splunk**

`wget -c http://sec350serverip/sec350/splunk-8.0.5.rpm`

`rpm -ivh splunk-8.0.5.rpm`

`cd /opt/splunk/bin`

`./splunk start --accept-license`

`./splunk enable boot-start`

Allow 8000/tcp through firewall on log server

**Add data to splunk**

Go to Settings → Data Inputs → Files and Directories → New Local File and Directory

File or Directory = /var/log/remote-syslog

Select source of Operating System->linux_messages_syslog

Select segment 4 of the log path

Create new index called remote-syslog

Search for data by using `index="remote-syslog"`

**Enable SSH login of fw1**

`set service ssh listen-address <WAN Port>`