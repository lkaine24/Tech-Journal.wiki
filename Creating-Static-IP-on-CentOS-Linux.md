* Creating Static IP on CentOS Linux

- You can use two different methods. 1st method = command line. 2nd method = nmtui method. I used the nmtui method.



*** Creating Static IP With nmtui Method ***

1. First you want to know your IP Address, the Netmask, Gateway IP address, DNS IP address, and your domain name.

2. Once these are known enter the command "nmtui". This will open a GUI.

3. Press enter on "Edit a connection"

4. Press enter on the connection you want to edit

5. Change IPv4 config from Automatic to Manual

6. Enter the IP Address, gateway IP address, DNS server IP address, and your domain. Then press ok.

7. Finally, exit the GUI and restart the network with the command "systemctl restart network".
