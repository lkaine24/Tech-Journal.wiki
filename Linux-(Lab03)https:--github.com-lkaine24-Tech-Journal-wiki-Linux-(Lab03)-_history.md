* Lab 03. In this lab we set up and configured dhcp01. DHCP stands for Dynamic Host Configuration Protocol, and will automatically assign IP addresses to the workstation. We used many new [[linux commands]] such as cd and ls. 

First I connected the dhcp01 to my LAN.
Next I signed in using root as the username and the default password: Ch@mpl@1n!19.

I then configured the dhcp network settings using the nmtui method:

IP Address = 10.0.5.3/24

Gateway = 10.0.5.2

DNS = 10.0.5.5

Search domain = lucas.local

hostname = dhcp01-lucas

=======================================================================================================
I added a user named "lucas.kaine" and changed the password.

   useradd lucas.kaine
   passwd lucas.kaine

I then added this new user to the admin group on linux. I used the command "usermoad -aG wheel"

Added an A record and a PTR record for dhcp01 on DNS manager. (Described in previous entries)

I also connected remotely to dhcp01 from ad01 using the ssh command. In my case the command looks like "ssh lucas@dhcp01-lucas".

Mistakes and reflection:

This is the first lab that I did without any problems. Linux is pretty new to me and I didn't know most of the [[linux commands]], but I am learning a lot. The pwd command helps a lot to let me know where I am in the directory, and probably was one of the most useful commands I learned in this lab.