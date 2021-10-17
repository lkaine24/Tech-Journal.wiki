### 1.)

**Problem 1:** All traffic is allowed through my VyOS firewalls.

**Solution 1:** Create firewall zones including LAN-to-WAN, WAN-to-LAN, OPT-to-WAN, WAN-to-OPT, OPT-to-LAN, and LAN-to-OPT. In each zone, make sure that by default traffic is dropped. Then create firewall rules only allowing essential traffic between each zone.

### 2.)

**Problem 2:** MySQL traffic to and from my wordpress instances is not encrypted.

**Solution 2:** Research methods to encrypt MySQL communication between Wordpress instances. Implement any configuration changes needed to encrypt MySQL traffic without compromising redundancy.

### 3.)

**Problem 3:** MySQL group replication traffic is not encrypted. This means that someone could potentially snoop on that traffic to see what users are posting on Wordpress. They could also potentially view new users that are created, new plugins that are added, and more by snooping the traffic between each MySQL instance.

**Solution 3:**  Research methods to encrypt replication traffic between each MySQL instance. Implement the changes required to enable this encryption without compromising redundancy. Also, as a stretch goal, find out how to do this the fastest way possible so replication speed does not decrease too dramatically.