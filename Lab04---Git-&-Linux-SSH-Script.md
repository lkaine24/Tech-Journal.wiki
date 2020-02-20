In this lab, we added configurations, source files, and scripts to our repository using Git. We also created a script that adds a user and allows them to login via SSH without a password.

**Git and order of operations**

To install git, execute 

"sudo apt-get install git" on ubuntu

"sudo yum install git" on centos

Pull a repository "git clone https://github.com/lkaine24/Tech-Journal"

Then we created a directory structure. Mine looks like ~/Tech-Journal/SYS265/docker01

To create a file from text into a README, just execute

"echo "docker01 configuration" >> README.md

To add files and file changes to your local repository and prepare them for commitment, execute the command

"git add ." - This command adds every file and file that has changed since your last commit.

To check the status of your git commit execute the command "git status".

To tell git who you are, execute "git config user.email <your_email>" and "git config user.name <your_name>"

To commit these changes to your GitHub repository, execute "git commit -m "desired_message""

If you want to recover a file deleted locally, execute "git checkout ."

We did this same process on mgmt01 and web01.

**Part 2: Hardening SSH**

To generate a RSA key pair execute "ssh-keygen -t rsa -C "sys265""

Do not set a password on it and then copy the public key to the public-keys directory by executing "cp ~/.ssh/id_rsa.pub"

Push that to GitHub by using the commands in Part1.

We then created scripts to allow passwordless sign in through ssh. We were able to do this by creating directory /home/$user/.ssh and then putting the public key in the authorized_keys file. We had to set the proper permissions on the directory and file to enable passwordless sign in. The way that this works is that when someone tries to sign in using ssh without a password, the server will check the authorized_keys of the user signing in. Then, it will use this public key and prove that the client system has the private key associated with the public key. This allows for passwordless sign in through ssh.

For reference, here is my script that I wrote: https://github.com/lkaine24/Tech-Journal/blob/master/SYS265/linux/centos7/secure-ssh.sh

**Challenges**

I didn't have any trouble doing this lab up until we had to write scripts. I don't have much experience writing scripts, so doing this helped me familiarize myself a bit more with the process. Also, I kept trying to execute the script on web01 instead of docker01, causing some confusion. I also originally created the key pair with a passphrase, but figured out how to remove it. Everything worked smoothly after that.

**Items To Research**

[[Git]]

[[SSH]]

[[RSA]]
 
