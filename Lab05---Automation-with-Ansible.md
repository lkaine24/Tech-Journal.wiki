In this lab, we used Ansible to automate software installation and command execution. We also configured a windows VM so that it could be automated as well.

We used 3 different VMs in this lab.

controller: 10.0.5.90

ansible1: 10.0.5.91

ansible2: 10.0.5.92

Then we added A and PTR records for these VMs.

**Install Ansible**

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

