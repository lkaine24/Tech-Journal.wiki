**How to add custom rsyslog config**

Comment lines under UDP and TCP syslog reception in /etc/rsyslog.conf on logging server

Create new file on logging server called /etc/rsyslog.d/03-sec350.conf

`module(load="imudp")`

`input(type="imudp" port="514" ruleset="RemoteDevice")`

`template(name="DynFile" type="string"`

	string="/var/log/remote-syslog/%HOSTNAME%/%$YEAR%.%$MONTH%.%$DAY%.%PROGRAMNAME%.log"
`)`

`ruleset(name="RemoteDevice"){`

	`action(type="omfile" dynaFile="DynFile")`

`}`