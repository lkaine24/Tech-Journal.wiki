# Vyos2 Week 3 Configuration Changes

## Addition of OPT interface

```
set interfaces ethernet eth2 address '10.0.6.3/24'
set interfaces ethernet eth2 description 'OPT'
```

## OPT VRRP setup

```
set high-availability vrrp group SEC440-OPT interface 'eth2'
set high-availability vrrp group SEC440-OPT preempt-delay '10'
set high-availability vrrp group SEC440-OPT priority '100'
set high-availability vrrp group SEC440-OPT virtual-address '10.0.6.1/24'
set high-availability vrrp group SEC440-OPT vrid '20'
```

## NAT masquerading for OPT network

```
set nat source rule 20 description 'NAT FROM OPT to WAN'
set nat source rule 20 outbound-interface 'eth0'
set nat source rule 20 source address '10.0.6.0/24'
set nat source rule 20 translation address 'masquerade'
```

## Set DNS listener for OPT network and listen on OPT virtual interface

```
set service dns forwarding listen-address '10.0.6.1'
set service dns forwarding allow-from '10.0.6.0/24'
```

## Change NAT destination rule to Port Forward to HA's instead of web01

`set nat destination rule 10 translation address '10.0.6.10'`

## Configuration File
[vyos2.week3.txt](https://github.com/lkaine24/Tech-Journal/blob/master/docs/SEC440/week3/vyos2.week3.txt)