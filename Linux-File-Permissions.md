* In this assignment, I made two groups called marketing and management. I created 3 users, Bob, Fred, and Alice. I put Bob and Fred in the marketing group and Alice in the management group. I then created a file called "newproducts.txt" in the marketing directory. I changed the group's permission to read only. Fred can read and write on the file while Bob can only read it. I also created a file called bobreview.txt in the management directory, and changed the permissions so only Alice can read and write on that file.

su [user] logs in to user if you are root

sudo -i logs you in as root for extended period of time

"ls -ld [directory]" lists directory

"ls -l [directory]" lists files in directory

"ls /home" lists users in home directory

TO CREATE GROUP: groupadd [group]

TO ADD USER TO GROUP: usermod -aG [group name] [user]

TO ADD DIRECTORY FOR GROUP: mkdir /[directory]

TO APPLY GROUP PERMISSIONS TO DIRECTORY: chgrp [group] /[directory]

TO CHANGE PERMISSIONS: chmod [u, g, or o] [- or +] [r, w, or x] /[directory]/ (add a star at the end to change permissions of all files in a directory.)

TO CHANGE WHICH GROUP OWNS A FILE: 
chgrp [group] [file]

read = 100 in binary, write = 010 in binary, and execute = 001 in binary.