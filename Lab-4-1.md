**Configuring DNS**

Go to services tab on the DNS server

Check "On" at the top of the window

Enter the name and the address of the record you want to enter (A, PTR, etc)

Click "Add"

Make sure to update DHCP server with the DNS server's IP

**Troubleshooting**

After updating my DHCP server with the IP of the DNS server, the PC's were not getting updated with that information. After a couple minutes I realized that every PC had outdated DHCP leases. To quickly solve this problem, all I had to do was close and relaunch Packet Tracer. Every PC then had the correct DHCP settings.