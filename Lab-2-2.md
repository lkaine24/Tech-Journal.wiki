**NMAP command for host discovery**

sudo nmap -Pn -sS -T5 192.168.4.240/28

-Pn: No ping. Every IP specified is scanned for open ports

-sS: TCP SYN scan. SYN packets are sent to ports specified. Open ports cause the host to respond with SYN/ACK while closed ports respond with RST.

-T5: Insane speed

**Other Useful Flags**

-PA: Sends ACK packet to specified ports. If open, the host will respond with a RST packet.

-PU: Sends UDP packet to specified ports. If the port is closed, the host will respond with an ICMP unreachable packet. This means the host is up.

**Parameters for future reference**

-iL: Target specification

-sV: Service version

-p: Port specification

-O: OS detection

**fping**

fping is similar to ping except that it can be used to ping more than 1 machine at once. Instead of waiting for a reply, fping will move onto the next target. A useful flag to use with fping is -g. With this flag, someone can specify an IP and netmask and fping will generate a target list by pinging every IP on the subnet. Any host that responds is considered up and will be added to the list.

**Troubleshooting issues**

For some reason I could not find the 7th host with an open TCP port. I tried using every different port scanning technique, put still couldn't find the open TCP port. If I were to guess, the 7th host is probably netsec5 because it is the only netsec machine not responding with an open port. 