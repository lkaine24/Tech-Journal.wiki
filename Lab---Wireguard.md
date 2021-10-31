### Prerequisites

- AWS Instance

- Ubuntu machine on a private subnet

- Webserver on the same private subnet

### Install Wireguard

On Ubuntu: 

sudo apt-get update

sudo apt-get install wireguard

On Centos: 

sudo yum install wireguard

### Create keys on both machines in /etc/wireguard

umask 077; wg genkey | tee privatekey | wg pubkey > publickey

### Configure Wireguard

On AWS:

```
ip link add wg0 type wireguard
ip addr add 10.0.101.1/24 dev wg0
wg set wg0 private-key privatekey
wg set wg0 listen-port 51900
ip link set wg0 up
```

On Ubuntu LAN:
```
ip link add wg0 type wireguard
ip addr add 10.0.101.2/24 dev wg0
wg set wg0 private-key privatekey
wg set wg0 listen-port 51900
ip link set wg0 up
```

### Configure peers

On AWS:

wg set wg0 peer <ubuntu_lan_public_key> allowed-ips 10.0.101.2/32 endpoint `ubuntu_lan_ip_address`:51900

On Ubuntu LAN:

wg set wg0 peer <aws_public_key> allowed-ips 10.0.101.2/32 endpoint `aws_public_dns`:51900

### Security Group

Edit security group on AWS to allow udp 51900

### Save configurations on both machines

wg showconf wg0 | tee /etc/wireguard/wg0.conf

### Add the following configurations for NAT forwarding

PostUp = iptables -A FORWARD -i %i -j ACCEPT; iptables -A FORWARD -o %i -j ACCEPT; iptables -t nat -A POSTROUTING -o `interface` -j MASQUERADE

PostDown = iptables -D FORWARD -i %i -j ACCEPT; iptables -D FORWARD -o %i -j ACCEPT; iptables -t nat -D POSTROUTING -o `interface` -j MASQUERADE

### Restart wg0 interface

wg-quick down wg0

wg-quick up wg0

### Final configs

AWS:

```
[Interface]
ListenPort = 51900
PrivateKey = hidden
Address = 10.0.101.1
PostUp = iptables -A FORWARD -i %i -j ACCEPT; iptables -A FORWARD -o %i -j ACCEPT; iptables -t nat -A POSTROUTING -o eth0 -j MASQUERADE
PostDown = iptables -D FORWARD -i %i -j ACCEPT; iptables -D FORWARD -o %i -j ACCEPT; iptables -t nat -D POSTROUTING -o eth0 -j MASQUERADE
[Peer]
PublicKey = MgkCjJ4pvJ6xECj0VvV/rGwfEzcryqkiP68GmXSkyQM=
AllowedIPs = 10.0.101.2/32, 10.0.6.0/24
Endpoint = 10.0.5.6:51900
```

Ubuntu_lan:

```
[Interface]
ListenPort = 51900
PrivateKey = hidden
Address = 10.0.101.2
PostUp = iptables -A FORWARD -i %i -j ACCEPT; iptables -A FORWARD -o %i -j ACCEPT; iptables -t nat -A POSTROUTING -o ens160 -j MASQUERADE
PostDown = iptables -D FORWARD -i %i -j ACCEPT; iptables -D FORWARD -o %i -j ACCEPT; iptables -t nat -D POSTROUTING -o ens160 -j MASQUERADE
[Peer]
PublicKey = iUnaZrRf23HqtLPAGfvaFHgEvI+MkS1J2b7lJErRDxY=
AllowedIPs = 10.0.101.1/32
Endpoint = ec2-52-90-113-17.compute-1.amazonaws.com:51900
PersistentKeepAlive = 25
```

### Reflection

For some reason, the AWS instance really wanted to route traffic to 10.0.6.0/24 through the eth0 interface instead of the wg0 interface. This took a lot of troubleshooting, and eventually I was able to fix this issue by deleting the problematic static route using `ip route`

