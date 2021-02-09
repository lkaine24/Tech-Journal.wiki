**Useful Vyos Commands**

Change hostname: `set system host-name <hostname>`

View interfaces: `show interfaces`

Remove DHCP config: `delete interfaces ethernet <interface_name> address dhcp`

Set static ip: `se interfaces ethernet <interface_name> address <ip/cidr>`

Set description on interface: `set interfaces ethernet <interface_name> description <description>`

Set static route: `set protocols static route 0.0.0.0/0 next-hop <next-hop>`

Set name server: `set system name-server <ip of name server>`

Configure fw for NAT:

`set nat source rule 10 description <NAT FROM DMZ to WAN>`

`set nat source rule 10 outbound-interface eth0`

`set nat source rule 10 source address <netid/cidr>`

`set nat source rule 10 translation address masquerade`

View nat config:

`show nat source rule 10`

Configure fw for DNS forwarding:

`set service dns forwarding listen-address <ip>` (in my case this was listening on the DMZ interface)

`set service dns forwarding allow-from <netid/cidr>` (in my case this was allowing from DMZ IP range)

**How to set static route on rw**

Edit the wired connection

Go to the IPv4 settings tab

Click on routes

Address will be net id of dmz, netmask in my case was /29, gateway is firewall wan interface

**Configure rsyslog services on logging server**

Allow UDP and TCP 514 through the firewall

Edit the /etc/rsyslog.conf file and uncomment lines under UDP and TCP syslog reception

**Configure rsyslog client on web server (or any other server)**

create file /etc/rsyslog.d/sec350.conf

Add line `user.notice @log_server_ip`

Restart rsyslog

Test that rsyslog is working by running `logger -t test TESTFROMWEB`

Then run `sudo tail /var/log/messages` on log01