In this lab, we installed snmp services on our fw01, web01, and ad01. We received a new box, called nmon01 which we used as a network monitoring system.

**Web01 Networking**

First, we networked web01:

IP: 10.0.5.200

DNS 10.0.5.5

hostname: web01-lucas

gateway: 10.0.5.2

**Enable SNMP services on Firewall**

I then had to enable SMP services on the firewall. To do this, I went to the web gui for my firewall and clicked on the services dropdown. I clicked on SNMP, and it brought me to the snmp page. I checked the enable box, entered the polling port as 161, System location was Lakeside, system contact is Lucas Kaine, and the community string is SYS265. I left the SNMP traps box unchecked, checked all the snmp modules, and used Lan as the interface. Then, I restarted the SNMP service.

**Nmon01 config**

I then configured my nmon01 machine. I gave it an IP of 10.0.5.11, default gateway of 10.0.5.2, and DNS of 10.0.5.5. I set the hostname as nmon01-lucas. I made sure to add a sudo user, lucas, and disabled root SSH.

**SNMP server installation on web01**

The next step in this lab was to install a SNMP server on web01. I copied the snmpd.conf into /etc/snmp/snmpd.conf/backup/snmpd.conf.bk. Then, I entered this into the config file-

-------------------------------------------------

com2sec myNetwork 10.0.5.0/24 SYS265

group myROGroup v2c myNetwork

view all included .1 80

access myROGroup "" any noauth exact all none none

-------------------------------------------------

After this, you enable and start the snmpd service with systemctl start snmpd and systemctl enable snmpd

You then allow port 161/udp through the firewall with "firewall-cmd --zone=public --permanent --add-port=161/udp

**SNMP SERVICE AND TOOLS**

Add the SNMP service on ad01 through the add roles and features wizard, and SNMP tools on mgmt01 with the same method.

**FIREWALL FIX**

To be able to use the snmp remote manager you have to start a Powershell session with ad01 from mgmt01. To do this, you enter the command, "Enter-PSSession ad01-lucas". Then to change the firewall rules, enter the command "Set-Net-FirewallRule - DisplayGroup "Remote Event Log Management". Then you can use the remote computer management. Select the services and applications dropdown, and select services. Right click on snmp service and select properties. Go to the security tab and enter the community string, which in this case is SYS265. Allow snmp packets from nmon01-lucas. Finally restart the SNMP service on ad01. All done!

**Items to Research**

[[Management Information Base]]

[[Cacti]]

[[SNMP Traps]]
