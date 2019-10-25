- In this lab we joined web01 to our domain. (lucas.local)

- First you have to install the tools to join the domain with the command "sudo yum install realmd samba samba-common oddjob oddjob-mkhomedir sssd"
- Next, join the domain with the command "realm join --user=your-domain-admin-username@yourdomain.local yourdomain.local
realm list" User is the user that you want to use, the username of the domain admin, and then the domain is the order of how you enter that command.
- You can check if you did this right if you look at the active directory users and computers on the domain controller. If it all went smoothly, you should see web01 listed under computers.

Mistakes:
No mistakes on this lab. Fairly straightforward.