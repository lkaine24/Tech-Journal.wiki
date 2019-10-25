* In this lab, someone walked out of our building with our entire DHCP server. Obviously, this causes some major problems that needed to be fixed as soon as possible. We were tasked with installing the DHCP server in windows and making sure that it works in exactly the same way as the old DHCP server.

- First, I gave my workstation a static IP so it had internet until DHCP went up.


- Next, I installed the server role on fs01-lucas.
- Next, I installed the DHCP administrator tools on ad02-lucas.
- I then authenticated DHCP with those tools and created a new scope.
- Finally, I set my workstation to automatically get assigned IP addresses.

Mistakes:
At first I didn't know whether or not to install the DHCP admin tools on the active directory or on the file server. I installed them on the file server first, found out quickly that I made the wrong choice, and then installed them on the active directory. Everything started working the way it was supposed to.