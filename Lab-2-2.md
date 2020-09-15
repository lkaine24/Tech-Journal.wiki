**NMAP command for host discovery**

sudo nmap -Pn -sS -T5 192.168.4.240/28

-Pn: No ping. Every IP specified is scanned

-sS: TCP SYN scan. SYN packets are sent to ports specified. Open ports respond with SYN/ACK while closed ports respond with RST.

-T5: Insane speed

**Parameters for future reference**

-iL: Target specification

-sV: Service version

-p: Port specification

-O: OS detection

Troubleshooting issues:
For some reason I could not find the 7th host with an open TCP port. I tried using every different port scanning technique, put still couldn't find the open TCP port. If I were to guess, the 7th host is probably netsec5 because it is the only netsec machine not responding with an open port. 