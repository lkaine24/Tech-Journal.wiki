**Add Admin User to Vyos**

`set system login user <username> full-name "<full_name>"`

`set system login user <username> authentication plaintext-password <password>`

**Set up public key authentication**

Create key pair on sec350.cyber.local: `ssh-keygen -t rsa -C "<description>"`

SCP public key to firewall

Load public SSH key into VyOS: `loadkey <username> <pubkeyfile>`