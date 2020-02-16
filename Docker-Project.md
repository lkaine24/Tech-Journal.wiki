Prerequisites: docker has to be installed

**Make a directory for redmine**

mkdir redmine

cd redmine

**Create and edit .yml file**

vim stack.yml

Original source: https://hub.docker.com/_/redmine

My customized file: [[stack.yml]]

**Add port 8080 to firewall**

firewall-cmd --zone=public --permanent --add-port=8080/tcp

firewall-cmd --reload

**Compose stack.yml**

Inside of the "redmine" directory, execute the command:

docker-compose -f stack.yml up

**Access GUI**

From mgmt01 I accessed this gui by using this URL: http://docker01-lucas:8080

default user/password: admin/admin

You can now use Redmine to manage projects!!!
