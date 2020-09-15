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
fping: