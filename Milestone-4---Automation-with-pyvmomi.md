## Step 1: Import necessary modules

![image](https://user-images.githubusercontent.com/54637271/153681894-1af87851-a9b7-4d9d-888e-ebb166ee47d8.png)

Here we are simply importing some modules for the program's usage including SSL, getpass, pyvmomi, pyvim.connect, and json

## Step 2: Call login/main function
![image](https://user-images.githubusercontent.com/54637271/153681743-53eb8aa5-8084-441f-ae33-528ed1450796.png)

Here we are calling the login function which logs the user in, gathers info regarding the session, and finally passes it to main

## Step 3: Login gets called
![image](https://user-images.githubusercontent.com/54637271/153681789-5ea9a805-2d37-4ca2-8afe-6b5fd205ceb2.png)

Within this login function we are opening our info.json file to get information about the server and the user logging in.

We then ask the user for their password

Next we set the SSL context to TLSv1.2

We then set certificate verification off

Next the connection is made and set to variable "si", and content is set to "si.content"

Finally we return the content as well as the vcenter hostname

## Step 4: Main gets called
![image](https://user-images.githubusercontent.com/54637271/153681813-0c64b12d-42ab-4daf-a4f0-aba458477cf1.png)

Main acts as a menu and performs different operations depending on what the user chooses

1) Prints current session information including username, ipaddress, and vcenter server

2) Gets all information about vms that have been filtered based on user input and presents relevant information to the user via parse_info

3) Prints aboutinfo object, and vcenter version

4) Exits the program

## Step 4.2: Get info regarding all VM hosts
![image](https://user-images.githubusercontent.com/54637271/153681874-4736937f-5782-4760-9655-51df409c294e.png)

This function iterates through each VM based on the user inputted filter and grabs each name, ip, power state, max memory, and CPU count. 

It adds these values to a separate dictionary for each host, and then appends that dictionary to a list called host_info

This is returned to main

## Step 4.2 (continued): Parse that info
![image](https://user-images.githubusercontent.com/54637271/153681853-7dcfd480-02b4-4674-a49c-91f1c263e641.png)

Loops through each VM in the list formed by get_host_info and displays vm's information

## Code links

Full milestone 4 [code](https://github.com/lkaine24/Tech-Journal/blob/master/SYS350/automation/milestone4.py)

Milestone 4 [info.json](https://github.com/lkaine24/Tech-Journal/blob/master/SYS350/automation/info.json)