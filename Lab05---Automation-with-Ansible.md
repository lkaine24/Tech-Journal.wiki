In this lab, we used Ansible to automate software installation and command execution. We also configured a windows VM so that it could be automated as well.

We used 3 different VMs in this lab.

controller: 10.0.5.90

ansible1: 10.0.5.91

ansible2: 10.0.5.92

Then we added A and PTR records for these VMs.

**Install Ansible on controller**

sudo apt-add-repository ppa:ansible/ansible

sudo apt-get update

sudo apt-get install sshpass ansible -y

sudo apt-get install python-pip python-setuptools -y

sudo pip install wheel pywinrm pywinrm[kerberos]

**Create sudo users on ansible1 and ansible2**

create this file "/etc/sudoers.d/sys265"

put this in it: "deployer     ALL=(ALL)     NOPASSWD: ALL"

This will allow the deployer user to elevate to root without a password

**Create RSA keypair on controller**

ssh-keygen -t rsa -C "sys265"

**Add public key to ansible 1 and 2**

ssh-copy-id -i ./id_rsa.pub deployer@ansible1-lucas

ssh-copy-id -i ./id_rsa.pub deployer@ansible2-lucas

**Decrypt private key allowing for passwordless ssh**

eval $(ssh-agent)

ssh-add -t <amount_of_seconds>

**Prepare Ansible**

From home directory of deployer on controller: mkdir -p ansible/roles

cd ansible

nano inventory.txt

add "ansible1-lucas" and "ansible2-lucas" on the first and second line

**Test Ansible Functionality**

ansible all -m ping -i inventory.txt

ansible all -a hostname -i inventory.txt

ansible all -a df -i inventory.txt

**Add role to ansible systems**

To do this, enter the role in brackets above the entry in inventory.txt

For example you would add [webmin] above ansible2-lucas for the next part of this lab.

To test it, execute this command: "ansible webmin -m ping -i inventory.txt"

**Using Ansible Galaxy to download scripts**

ansible-galaxy install semuadmin.webmin -p roles/

"semuadmin" is the author of the script, and "webmin" is the role of the script

**Create and execute playbook**

in the roles directory, create a file called webmin.yml

My webmin.yml file: https://github.com/lkaine24/Tech-Journal/blob/master/SYS265/ansible/webmin.yml

Execute the playbook: ansible-playbook -i inventory.txt roles/webmin.yml

You should be able to access the webmin webpage by using the url: "ansible2-lucas.lucas.local:10000"

We then assigned a different role to ansible2. I used prometheus for this.

My prometheus.yml file: https://github.com/lkaine24/Tech-Journal/blob/master/SYS265/ansible/prometheus.yml

**Prepare Windows Machine For Ansible**

Run Powershell as admin

wget https://raw.githubusercontent.com/ansible/ansible/devel/examples/scripts/ConfigureRemotingForAnsible.ps1 -outfile ansible1.ps1

Unblock-File .\ansible.ps1

.\ansible.ps1 -Verbose

Create a new role called windows for the windows machine you are automating in the inventory.txt file, and add the variables for that role as well. For example, here is my inventory.txt file: https://github.com/lkaine24/Tech-Journal/blob/master/SYS265/ansible/inventory.txt

**Software deployment using win_chocolatey**

Create windows_software.yml file in the roles directory. Here is mine: https://github.com/lkaine24/Tech-Journal/blob/master/SYS265/ansible/windows_software.yml

Execute the playbook: ansible-playbook -i inventory.txt roles/windows_software.yml --ask-pass

To uninstall software, change the state in the windows_software.yml file to "absent" instead of "present"

**Challenges**

I had a tough time installing a new role onto ansible1. Finding a role that fit the assignment criteria was difficult, but I just had to make a couple changes to the prometheus.yml file and eventually got it working correctly.

**Items To Research**

[[webmin]]

[[prometheus]]

[[ansible]]