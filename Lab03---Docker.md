In this lab, we networked a new box called docker01. This time, it was a bit different because the OS installed on it is Ubuntu 18.04. This OS is new to most of my peers and I, so it took a bit of elbow grease to change the static IP. The bulk of the lab however was creating a container using Docker. A container is basically a whole service bundled up into one package. This container, using docker, will share the kernel of the host system. This is much easier and resource efficient than creating a VM for every service you plan to run.

In Ubuntu, to change the static IP, I first had to vim into "/etc/netplan/50-cloud-init.yaml". The config file looked like this.

network:

  ethernets:

    ens160:

      addresses: [10.0.5.12/24]

      gateway4: 10.5.0.2

      nameservers:

        addresses: [10.0.5.5]

  version: 2

**Change hostname Ubuntu**

We then had to change the hostname of our system using hostnamectl. More specifically the command is hostnamectl set-hostname docker01-lucas.
