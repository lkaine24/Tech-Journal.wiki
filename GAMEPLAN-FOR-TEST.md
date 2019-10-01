DNS WILL BE FW01 UNTIL DNS IS CONFIGURED
FW01 IP WILL ALWAYS BE GATEWAY FOR WKS, DHCP, and AD

FIRST: CONFIG FIREWALL

Network adapter 1 = WAN
Network adapter 2 = LAN

The default username and password for opnsense is root/Ch@mpl@1n!19

Step 1. Assign Interfaces
- Press 1
- WAN -em0
- LAN -em1

Step 2. Set interface IP address

- Select 2 to Set interface IP Address
- Select 2 again to pick the WAN interface
- Do not use DHCP to configure the WAN IPv4 address
- Enter your address of 10.0.17.x, where X is your assigned /24 octet
- You are using a 24 bit subnet mask
- For the WAN, your upstream gateway is 10.0.17.2
- Use the gateway as your IPv4 name server as well
- We will not be using IPv6, respond no when asked about DHCP.
- Press <ENTER> to bypass IPv6 configuration
- When asked about HTTP for the GUI, respond no (we want to use secure https)

- Select 2 again to configure the other Interface's IP Address
- Select 1 to pick the LAN interface
- We are not using DHCP
- Your LAN IP Address is 10.0.5.2.  This is the same for every student.
- You are using a 24 bit subnet mask
- You do not have an upstream LAN gateway (you are the gateway for the LAN).  Press <ENTER>
- No DHCP
- Press <ENTER> to bypass IPv6 configuration
- Do not enable a LAN DHCP Server
- Do not revert to HTTP

NEXT: GO TO WORKSTATION

- IP 10.0.5.100
- Default Gateway and DNS 10.0.5.2
- Set hostname for wks01-lucas

NEXT: CONFIG GUI

- Enter (https://IP of default gateway) into search bar. Also default gateway is basically the firewall
- The default username and password for opnsense is root/Ch@mpl@1n!19
- General Information -> (hostname: fw01-lucas) and (domain: lucas.local)
- Configure WAN Interface -> RFC1918 Networks: Uncheck "Block private networks from entering via WAN"

NEXT: ADDS Setup

- Go to server manager
- IP Address:  10.0.5.5
- Netmask: 255.255.255.0
- Gateway 10.0.5.2 (Make sure fw01 is running).
- DNS 10.0.5.2
- Eastern Time
- Computer name: ad01-lucas

REBOOT

INSTALL ADDS ROLE

- Manage -> Add Roles and Features
- Server Roles -> Add Features. Active Directory Domain Services
- Choose restart destination server option and select yes on the confirmation dialog
- Reboot?

PROMOTE AND CREATE NEW FOREST

- Select "Promote this server to a domain controller"
- name forest: lucas.local
- REBOOT

DNS

- Go to DNS Manager
- Should have entry for ad01.lucas
- Right click lucas.local and select new host
- Name = fw01-lucas and IP = 10.0.5.2. Check "Create associated (PTR)"
- Right click on reverse lookup zones and select new zone
- Network ID: 10.0.5.0
- Go back to A records, uncheck and apply PTR
- **Later on I have to add dhcp A and PTR record**

CREATE USERS

- Right click ADDS and select Active Directory Users and Computers
- Right click users under lucas.local -> select new -> select user
- Admin User: (Fullname - Lucas Kaine (ADM)) (User logon name: lucas.kaine-adm)
- Right click on new user and add it to the "Domain Admins" group.
- Create one more user without Admin privelages. (Fullname - Lucas Kaine) (User logon name - lucas.kaine

JOIN WKS TO DOMAIN

- Go to IPv4 properties
- Change preferred DNS server to 10.0.5.5 (AD01's IP)
- hostname, whoami, ping fw01-lucas, nslookup 10.0.5.2, nslookup fw01-lucas.lucas.local, ping lucas.local
- Control panel -> System and Security -> System
- Computer Name/Domain Changes
- Set Computer name to wks01-lucas
- REBOOT

DHCP CONFIG (DO THIS WHILE REBOOTING ADO1)

- Connect dhcp01 VM to LAN
- The default name and password for CentOS is root/Ch@mpl@1n!19
- enter command "nmtui"
- IP address: 10.0.5.3, Gateway: 10.0.5.2, DNS: 10.0.5.5, domain: lucas.local, hostname: dhcp01-lucas
- Enter command "systemctl restart network"
- useradd lucas.kaine passwd lucas.kaine
- I then added this new user to the admin group on linux. I used the command "usermod -aG wheel"

SSH TO DHCP01 FROM AD01 USING PUTTY

- Disable IE Enhanced Security Configuration
- Download PUTTY
- Open PUTTY and put dhcp01-lucas in the hostname box
- Enter command "sudo yum install dhcp"
- Enter command "sudo -i"
- Enter command "nano /etc/dhcp/dhcpd.conf"
- Enter subnet 10.0.5.0 netmask 255.255.255.0 {
-               option routers 10.0.5.2;
-               option subnet-mask 255.255.255.0;
-               option domain-name "lucas.local"; **Actual quotes here**
-               option domain-name-servers 10.0.5.5;
-               range 10.0.5.100 10.0.5.150;
- Start dhcp by typing "systemctl start dhcpd" as root
- Enable service to start at boot by typing "systemctl enable dhcpd"

CONFIGURE FIREWALL TO ALLOW DCHP REQUESTS

- Type "firewall-cmd --add-service=dhcp --permanent"
- Type "firewall-cmd --reload"
- Type "firewall-cmd --list-all"
- Make sure services has dhcp listed

ADD WKS TO DHCP

- Go to workstation
- Go to IPv4 settings and move from manual IP addressing to automatic IP addressing

