In this lab, we networked a new box called docker01. This time, it was a bit different because the OS installed on it is Ubuntu 18.04. This OS is new to most of my peers and I, so it took a bit of elbow grease to change the static IP. The bulk of the lab however was creating a container using Docker. A container is basically a whole service bundled up into one package. This container, using docker, will share the kernel of the host system. This is much easier and resource efficient than creating a VM for every service you plan to run.

In Ubuntu, to change the static IP, I first had to vim into "/etc/netplan/50-cloud-init.yaml". The config file looked like this.

**Networking**

network:

  ethernets:

    ens160:

      addresses: [10.0.5.12/24]

      gateway4: 10.0.5.2

      nameservers:

        addresses: [10.0.5.5]

  version: 2

Then execute the command “sudo netplan apply”

**Add Sudo User**

This was also a bit different than in CentOS

adduser "lucas"

echo 'lucas ALL=(ALL) ALL' >> /etc/sudoers

**Change hostname**

We then had to change the hostname of our system using hostnamectl. More specifically the command is hostnamectl set-hostname docker01-lucas.

Reboot

**Install Docker**

sudo apt update

sudo apt install apt-transport-https ca-certificiates curl software-properties-common

curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -

sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu bionic stable"

sudo apt update

apt-cache policy docker-ce

sudo apt install docker-ce

**Run Docker Hello_World as named user**

sudo usermod -aG docker desired_user

docker run hello-world

**Docker Networking**

Running docker run -d -P training/webapp python app.py starts a container, runs int in the background, prints the container ID, and publishes all exposed ports to random ports.

Docker has port forwarding enabled. All traffic coming to port 32768 in my case, would go to the application listening on 5000/tcp. To allow this port through the firewall, you would type...

firewall-cmd --zone=public --permanent --add-port=327698/tcp

firewall-cmd --reload

**Create WordPress Docker**

Make a WordPress directory: mkdir my_wordpress

Configure the file:

version: '3.3'

services:

  db:

    image: MySQL:5.7

    volumes:

      - db_data:/var/lib/MySQL

    restart: always

    environment:

      MYSQL_ROOT_PASSWORD: somewordpress

      MYSQL_DATABASE: wordpress

      MYSQL_USER: wordpress
      
      MYSQL_PASSWORD: wordpress


  wordpress:

    depends_on:

    - db

    image: wordpress:latest

    ports:

      - "8000:80"

    restart: always

    environment:

      WORDPRESS_DB_HOST: db:3306

      WORDPRESS_DB_USER: wordpress

      WORDPRESS_DB_PASSWORD: wordpress

      WORDPRESS_DB_NAME: wordpress

volumes:

  db_data: {}

**Useful Docker Commands**

docker version

docker run

docker-compose version

"docker run --rm" This one runs a container, and then removes it

"docker images" This one shows you the dockers currently running

docker run -d -P

"docker ps" This commands lists the dockers currently running

docker stop


**Challenges**

During this lab, I had some trouble running my WordPress docker. This is because these files are very picky with syntax, and if there is even one tab in the .yml file it will break it. Even if there is a space in the wrong place, the file will break. Due to this it took me a couple tries to correctly format the file so I could use it.

**Items to Research**

[[Docker]]

[[Container]]

[[hostnamectl]]

