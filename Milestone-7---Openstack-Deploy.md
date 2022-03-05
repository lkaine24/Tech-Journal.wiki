** Openstack Installation

Openstack's installation is very simple. Run the following commands:

`sudo snap install microstack --devmode --beta`

`sudo microstack init --auto --control`

Once the installation is complete, you can grab admin's password with the following command:

`sudo snap get microstack config.credentials.keystone-password`

Navigate to the URL https://10.20.20.1 in your favorite web browser. Login with that password that you just generated

![image](https://user-images.githubusercontent.com/54637271/156895605-7ae21e6a-4f7b-4cca-94bf-152198f8f6a3.png)

On the top right of the page you can see the admin drop down. Go to settings and then change password. The automatically generated password is too long to remember.

## Reflection

Openstack appears to be much easier to install than Vcenter, it only requires 2 commands total to launch. It was relatively quick as well. So installing OpenStack wasn't difficult, but getting Xubuntu to install on my supermicro was tedious until a USB with its ISO was plugged into my supermicro directly. After that, the installation was a breeze.