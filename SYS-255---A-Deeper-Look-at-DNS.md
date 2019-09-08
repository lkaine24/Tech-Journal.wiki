In this lab, we went on our workstation and downloaded wireshark. We captured 3 different pings with wireshark, and analyzed the DNS requests and responses.

3 Cases:

1st- Ping a non existent site. I pinged lucas_abc.edu

2nd- Ping an existing local site. I pinged fw01-lucas.

3rd- Ping an existing remote site. I pinged champlain.edu

- DNS uses port 53. You can see this in the User Datagram Protocol Header.
- DNS can use TCP and UDP. Usually uses UDP but can use TCP when transferring zone data or when the data is more that 512 bytes. (UDP limit)
- You can see the authoritative name servers if the packet has one in the Domain Name System header. This header has most of the important information about the DNS properties of the packet.
- Much more information about the packet can also be seen in the Domain Name System Header as well including where the packet went, which DNS servers it past through, and whether or not the packet received a valid response.


It took me a while to figure out which server was the authoritative name server for step 4. I didn't know if it was the server listed in the Primary Name Server field or if it was the one listed in the authoritative mailbox field. In the end I chose the Primary Name Server because I'm fairly certain that it is the authoritative name server for edu domains. I got a reply that said "No such name" but that is normal because the server that I pinged doesn't exist.

Common DNS record types source: https://ns1.com/resources/dns-types-records-servers-and-queries
