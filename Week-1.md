# Initial Setup
## Vyos 1 & 2
### Vyos 1
Network Information
| ETH0  | Netmask | ETH1  | Netmask |
| ------------- | ------------- | ------------- | ------------- |
|  10.0.17.13 | /24 | 10.0.5.2 | /24 |

```
set high-availability vrrp group langroup0 address 10.0.5.1/24
set high-availability vrrp group langroup0 interface 'eth1'
set high-availability vrrp group langroup0 priority '200'
set high-availability vrrp group langroup0 vrid '10'
set high-availability vrrp group optgroup0 address 10.0.6.1/24
set high-availability vrrp group optgroup0 interface 'eth2'
set high-availability vrrp group optgroup0 priority '200'
set high-availability vrrp group optgroup0 vrid '20'
set high-availability vrrp group wangroup3 address 10.0.17.103/24
set high-availability vrrp group wangroup3 interface 'eth0'
set high-availability vrrp group wangroup3 priority '200'
set high-availability vrrp group wangroup3 vrid '153'
set interfaces ethernet eth0 address '10.0.17.13/24'
set interfaces ethernet eth0 description 'sec440-wan'
set interfaces ethernet eth1 address '10.0.5.2/24'
set interfaces ethernet eth1 description 'ethan-lan'
set interfaces ethernet eth2 address '10.0.6.2/24'
set interfaces ethernet eth2 description 'OPT'
set nat destination rule 10 description 'Port Forwarding: HTTP to WEB01-2'
set nat destination rule 10 destination address '10.0.17.103'
set nat destination rule 10 destination port '80'
set nat destination rule 10 inbound-interface 'eth0'
set nat destination rule 10 protocol 'tcp'
set nat destination rule 10 translation address '10.0.5.100'
set nat destination rule 15 description 'Port Forwarding: SSH to WEB01-2'
set nat destination rule 15 destination address '10.0.17.103'
set nat destination rule 15 destination port '22'
set nat destination rule 15 inbound-interface 'eth0'
set nat destination rule 15 protocol 'tcp'
set nat destination rule 15 translation address '10.0.5.100'
set nat source rule 10 description 'NAT FROM LAN to WAN'
set nat source rule 10 outbound-interface 'eth0'
set nat source rule 10 source address '10.0.5.0/24'
set nat source rule 10 translation address 'masquerade'
set nat source rule 15 description 'NAT from LAN to WAN'
set nat source rule 15 outbound-interface 'eth0'
set nat source rule 15 source address '10.0.5.0/24'
set nat source rule 15 translation address 'masquerade'
set service dns forwarding allow-from '10.0.5.0/24'
set service dns forwarding listen-address '10.0.5.1'
set service dns forwarding system
set service ssh listen-address '0.0.0.0'
set system host-name 'fw01-ethan'
set system name-server '10.0.17.2'
```

### Vyos 2
Network Information
| ETH0  | Netmask | ETH1  | Netmask |
| ------------- | ------------- | ------------- | ------------- |
|  10.0.17.73 | /24 | 10.0.5.3 | /24 |

```
set high-availability vrrp group langroup0 address 10.0.5.1/24
set high-availability vrrp group langroup0 interface 'eth1'
set high-availability vrrp group langroup0 priority '100'
set high-availability vrrp group langroup0 vrid '10'
set high-availability vrrp group optgroup0 address 10.0.6.1/24
set high-availability vrrp group optgroup0 interface 'eth2'
set high-availability vrrp group optgroup0 priority '100'
set high-availability vrrp group optgroup0 vrid '20'
set high-availability vrrp group wangroup3 address 10.0.17.103/24
set high-availability vrrp group wangroup3 interface 'eth0'
set high-availability vrrp group wangroup3 priority '100'
set high-availability vrrp group wangroup3 vrid '153'
set interfaces ethernet eth0 address '10.0.17.73/24'
set interfaces ethernet eth0 description 'sec440-wan'
set interfaces ethernet eth1 address '10.0.5.3/24'
set interfaces ethernet eth1 description 'ethan-lan'
set interfaces ethernet eth2 address '10.0.6.3/24'
set interfaces ethernet eth2 description 'OPT'
set nat destination rule 10 description 'Port Forwarding: HTTP to WEB01-2'
set nat destination rule 10 destination address '10.0.17.103'
set nat destination rule 10 destination port '80'
set nat destination rule 10 inbound-interface 'eth0'
set nat destination rule 10 protocol 'tcp'
set nat destination rule 10 translation address '10.0.5.100'
set nat destination rule 10 translation port '80'
set nat destination rule 15 description 'Port Forwarding: SSH to WEB01-2'
set nat destination rule 15 destination address '10.0.17.103'
set nat destination rule 15 destination port '22'
set nat destination rule 15 inbound-interface 'eth0'
set nat destination rule 15 protocol 'tcp'
set nat destination rule 15 translation address '10.0.5.100'
set nat destination rule 15 translation port '22'
set nat source rule 10 description 'NAT FROM LAN to WAN'
set nat source rule 10 outbound-interface 'eth0'
set nat source rule 10 source address '10.0.5.0/24'
set nat source rule 10 translation address 'masquerade'
set nat source rule 15 description 'NAT from LAN to WAN'
set nat source rule 15 outbound-interface 'eth0'
set nat source rule 15 source address '10.0.5.0/24'
set nat source rule 15 translation address 'masquerade'
set protocols static route 0.0.0.0/0 next-hop 10.0.17.2
set service dns forwarding allow-from '10.0.5.0/24'
set service dns forwarding listen-address '10.0.5.1'
set service dns forwarding system
set service ssh listen-address '0.0.0.0'
set system host-name 'fw2-ethan'
set system name-server '10.0.17.2'
```

## XUbuntu WAN & LAN
### XUbuntu WAN


### XUbuntu LAN


## Web01





### Resetting Centos 7 Root Password
[Link](https://www.tecmint.com/reset-forgotten-root-password-in-centos-7-rhel-7/)

## Redundant WAN

HA in [Vyos](https://docs.vyos.io/en/latest/configuration/highavailability/index.html)

### Basic Setup

* VRRP groups are created with the `set high-availability vrrp group $GROUP_NAME`
* `set high-availability vrrp group Foo vrid 10`
* `set high-availability vrrp group Foo interface eth0`
* `set high-availability vrrp group Foo address 192.0.2.1/24`
> * verify VRRP group status with `run show vrrp`

### Address

* `set high-availability vrrp group Foo address 192.0.2.1/24`
* `set high-availability vrrp group Foo address 203.0.113.22/24 interface eth2`
* `set high-availability vrrp group Foo address 198.51.100.33/24 interface eth3`

### Disabling a VRRP group

* `set high-availability vrrp group Foo disable`

### Exclude address

* `set high-availability vrrp group Foo excluded-address '203.0.113.254/24'`
* `set high-availability vrrp group Foo excluded-address '2001:db8:aa::1/64'`
* `set high-availability vrrp group Foo excluded-address '2001:db8:22::1/64'`

### Setting VRRP group priority

* `set high-availability vrrp group Foo priority 200`