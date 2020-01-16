Lucas Kaine

Professor Paden

SYS 265

16 January 2020

** In this lab we basically recreated our environments from the end of SYS255's class. We configured a firewall (fw01-lucas), a workstation (wks01-lucas), an active directory box (ad01-lucas), and a management box (mgmt01-lucas). The firewall was connected to a WAN and a LAN, and the rest of the VM's were connected to a 10.0.5.0/24 subnet mask. The workstation and the management box were joined to the domain and some remote server administration tools were added to mgmt01-lucas. This allows for remote management of active directory. Two users were added, lucas.kaine and lucas.kaine-adm. The lucas.kaine-adm account was added as a domain admin. Finally, A and PTR records were created for all computers in the domain.

**Firewall Config:**

Hostname - fw01-lucas

WAN - 10.0.17.18/24

LAN - 10.0.5.2

**Workstation config:**

Hostname - wks01-lucas

IPv4 - 10.0.5.100/24

Gateway - 10.0.5.2

DNS - 10.0.5.5

**Active Directory Config**

(Use the command "sconfig")

Hostname - ad01-lucas

IPv4 - 10.0.5.5/24

Gateway - 10.0.5.2

DNS - 10.0.5.2

Command to install AD is "Install-WindowsFeature AD-Domain-Services -IncludeManagementTools"

Command to create forest is "Install-ADDSForest -DomainName lucas.local"

**Mgmt01 config**

Hostname - mgmt01-lucas

IPv4 - 10.0.5.10/24

Gateway - 10.0.5.2

DNS - 10.0.5.5

**Deliverables**

Learned some new commands including Get-ADComputer, Get-ADUser, Get-DnsClientServerAddress, Get-DnsServerResourceRecord, and Test-NetConnection.

**Challenges**

The main challenge I had in this lab was deliverable 5. For a while I was trying to use the command "Get-DnsServerResourceRecord" and changed the RRType parameter to PTR, but no records were showing up. Turns out all I had to do was change the ZoneName parameter to "5.0.10.in-addr.arpa". This time it worked.

**Items to Research**

[[sconfig]]

[[Containerization]]

[[Cross Platform Authentication]]
