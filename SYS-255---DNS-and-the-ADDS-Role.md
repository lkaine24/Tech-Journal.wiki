* In this lab we set up the active directory and DNS server on ad-01. As a general overview, we set all the proper settings onto the local server, installed ADDS Role and DNS Roles, added forward and reverse lookup zones, promoted ad-01 to a domain controller, created domain users, and joined the wks01 to the new domain.

I added ADDS roles and DNS roles by going to manage->add roles and features->and pick active directory domain services. This gives the server manager active directory tools and is the backbone of our new domain.

I then promoted the server manager to a primary domain controller. MAKE SURE YOU SET THE HOSTNAME RIGHT. I made this mistake and it cost me much of my time. [[How to change hostname of primary domain controller]]

When you promote the active directory to domain controller with a .local domain you get an error saying "A Delegation for this DNS server cannot be created because the authoritative parent zone cannot be found". This is normal and is because of the .local domain. 

You have to create both forward lookup zones and reverse lookup zones so you can resolve both the domain name to the IPv4 addresses and vice versa. If you forget to add a reverse lookup zone, you will not be able to resolve IPv4 addresses to a domain name.

To create users on the domain all you have to do is right click on the AD DS and click Active Directory Users and Computers. Then you can add users. I made sure to add (ADM) to the end of one of their full names so I could differentiate it from the user that wasn't an admin. I also added the (ADM) user to the Domain Admins group. This ensured that they had privileges that the other account did not.

Finally, I added the workstation to the new domain. To do this you go to control panel -> System and Security -> System. I clicked on change settings and joined it into the new domain.

[[Mistakes ADDS]]