# Initial Setup
## XUbuntu WAN & LAN
### XUbuntu WAN
```
sudo hostnamectl set-hostname UbuntuWan-Ethan
adduser ethan
sudo passwd
sudo usermod -aG sudo ethan
```
![image](https://github.com/Duncanqwe/SEC440/assets/70866959/a5ac8844-cd19-48e8-86ce-b19fbc1ea7bc)


### XUbuntu LAN
```
sudo hostnamectl set-hostname UbuntuLan-Ethan
adduser ethan
sudo passwd
sudo usermod -aG sudo ethan
```
![image](https://github.com/Duncanqwe/SEC440/assets/70866959/13d67bc6-6f8f-4fea-9d6a-d9c837b0aba4)


## Web01
```
nmtui
useradd ethan
passwd ethan
usermod -aG wheel ethan
sudo firewall-cmd --permanent --zone=public --add-port=80/tcp
sudo firewall-cmd --permanent --zone=public --add-port=22/tcp
sudo firewall-cmd --reload
```
[This](https://www.digitalocean.com/community/tutorials/how-to-set-up-multi-factor-authentication-for-ssh-on-centos-7) is how you set up 2 auth and ssh.

*When setting up 2fa use `ssh-keygen -t rsa -b 4096` to generate the keypair 

![image](https://github.com/Duncanqwe/SEC440/assets/70866959/0d8299d2-2983-4458-9a68-23c2362dcb63)

[This](https://www.digitalocean.com/community/tutorials/how-to-install-the-apache-web-server-on-centos-7) is how you set up a webserver on centos7

![image](https://github.com/Duncanqwe/SEC440/assets/70866959/58db1adc-162b-495f-ab83-fe49568c84b1)

### Resetting Centos 7 Root Password
[Link](https://www.tecmint.com/reset-forgotten-root-password-in-centos-7-rhel-7/)

## Vyos 1 & 2
### Vyos 1
Network Information
| Hostname | ETH0  | Netmask | ETH1  | Netmask | ETH2  | Netmask |
| ------------- | ------------- | ------------- | ------------- | ------------- | ------------- | ------------- |
| FW01 | 10.0.17.13 | /24 | 10.0.5.2 | /24 | 10.0.6.2 | /24 |

### Setting Hostname
```
set system host-name 'fw01-ethan'
```

### Setting Interfaces
```
set interfaces ethernet eth0 description WAN
set interfaces ethernet eth1 description LAN
set interfaces ethernet eth2 description OPT
```

### Setting Interface Addresses
```
set interfaces ethernet eth0 address '10.0.17.13/24'
set interfaces ethernet eth0 description 'sec440-wan'
set interfaces ethernet eth1 address '10.0.5.2/24'
set interfaces ethernet eth1 description 'ethan-lan'
set interfaces ethernet eth2 address '10.0.6.2/24'
set interfaces ethernet eth2 description 'OPT'
set protocols static route 0.0.0.0/0 next-hop 10.0.17.2
set system name-server 10.0.17.2
```

## LAN to WAN
### Setting DNS
```
set service dns forwarding allow-from 10.0.5.0/24
set service dns forwarding listen-address 10.0.5.1
set service dns forwarding system
```

### Setting NAT
```
set nat source rule 10 description 'NAT FROM LAN to WAN'
set nat source rule 10 outbound-interface 'eth0'
set nat source rule 10 source address '10.0.5.0/24'
set nat source rule 10 translation address 'masquerade'
```

## Setting Port Forwarding
### Webserver (Port 80)
```
set nat destination rule 10 description 'Port Forwarding: HTTP to WEB01-2'
set nat destination rule 10 destination address '10.0.17.103'
set nat destination rule 10 destination port '80'
set nat destination rule 10 inbound-interface 'eth0'
set nat destination rule 10 protocol 'tcp'
set nat destination rule 10 translation address '10.0.5.100'
set nat destination rule 10 translation port '80'
```

### SSH (Port 22)
```
set nat destination rule 15 description 'Port Forwarding: SSH to WEB01-2'
set nat destination rule 15 destination address '10.0.17.103'
set nat destination rule 15 destination port '22'
set nat destination rule 15 inbound-interface 'eth0'
set nat destination rule 15 protocol 'tcp'
set nat destination rule 15 translation address '10.0.5.100'
set nat destination rule 15 translation port '22'
```
## Setting VRRP
### Setting WAN
```
set high-availability vrrp group wangroup3 address 10.0.17.103/24
set high-availability vrrp group wangroup3 interface 'eth0'
set high-availability vrrp group wangroup3 priority '200'
set high-availability vrrp group wangroup3 vrid '153'
```

### Setting LAN
```
set high-availability vrrp group langroup0 address 10.0.5.1/24
set high-availability vrrp group langroup0 interface 'eth1'
set high-availability vrrp group langroup0 priority '200'
set high-availability vrrp group langroup0 vrid '10'
```

### Setting OPT
```
set high-availability vrrp group optgroup0 address 10.0.6.1/24
set high-availability vrrp group optgroup0 interface 'eth2'
set high-availability vrrp group optgroup0 priority '200'
set high-availability vrrp group optgroup0 vrid '20'
```

### Master List of configs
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
set protocols static route 0.0.0.0/0 next-hop 10.0.17.2
set service dns forwarding allow-from '10.0.5.0/24'
set service dns forwarding listen-address '10.0.5.1'
set service dns forwarding system
set service ssh listen-address '0.0.0.0'
set system host-name 'fw01-ethan'
set system name-server '10.0.17.2'
```


### Vyos 2
Network Information
| Hostname | ETH0  | Netmask | ETH1  | Netmask | ETH2  | Netmask |
| ------------- | ------------- | ------------- | ------------- | ------------- | ------------- | ------------- |
| FW02 | 10.0.17.73 | /24 | 10.0.5.3 | /24 | 10.0.6.3 | /24 |

### Setting Hostname
```
set system host-name 'fw2-ethan'
```

### Setting Interfaces
```
set interfaces ethernet eth0 description WAN
set interfaces ethernet eth1 description LAN
set interfaces ethernet eth2 description OPT
```

### Setting Interface Addresses
```
set interfaces ethernet eth0 address '10.0.17.73/24'
set interfaces ethernet eth0 description 'sec440-wan'
set interfaces ethernet eth1 address '10.0.5.3/24'
set interfaces ethernet eth1 description 'ethan-lan'
set interfaces ethernet eth2 address '10.0.6.3/24'
set interfaces ethernet eth2 description 'OPT'
set protocols static route 0.0.0.0/0 next-hop 10.0.17.2
set system name-server 10.0.17.2
```

## LAN to WAN
### Setting DNS
```
set service dns forwarding allow-from 10.0.5.0/24
set service dns forwarding listen-address 10.0.5.1
set service dns forwarding system
```

### Setting NAT
```
set nat source rule 10 description 'NAT FROM LAN to WAN'
set nat source rule 10 outband-interface eth0
set nat source rule 10 source address 10.0.5.0/24
set nat source rule 10 translation address masquerade
```

## Setting Port Forwarding
### Webserver (Port 80)
```
set nat destination rule 10 description 'Port Forwarding: HTTP to WEB01-2'
set nat destination rule 10 destination address '10.0.17.103'
set nat destination rule 10 destination port '80'
set nat destination rule 10 inbound-interface 'eth0'
set nat destination rule 10 protocol 'tcp'
set nat destination rule 10 translation address '10.0.5.100'
set nat destination rule 10 translation port '80'
```

### SSH (Port 22)
```
set nat destination rule 15 description 'Port Forwarding: SSH to WEB01-2'
set nat destination rule 15 destination address '10.0.17.103'
set nat destination rule 15 destination port '22'
set nat destination rule 15 inbound-interface 'eth0'
set nat destination rule 15 protocol 'tcp'
set nat destination rule 15 translation address '10.0.5.100'
set nat destination rule 15 translation port '22'
```

## Setting VRRP
### Setting WAN
```
set high-availability vrrp group wangroup3 address 10.0.17.103/24
set high-availability vrrp group wangroup3 interface 'eth0'
set high-availability vrrp group wangroup3 priority '100'
set high-availability vrrp group wangroup3 vrid '153'
```

### Setting LAN
```
set high-availability vrrp group langroup0 address 10.0.5.1/24
set high-availability vrrp group langroup0 interface 'eth1'
set high-availability vrrp group langroup0 priority '100'
set high-availability vrrp group langroup0 vrid '10'
```

### Setting OPT
```
set high-availability vrrp group optgroup0 address 10.0.6.1/24
set high-availability vrrp group optgroup0 interface 'eth2'
set high-availability vrrp group optgroup0 priority '100'
set high-availability vrrp group optgroup0 vrid '20'
```

### Master List of configs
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
set protocols static route 0.0.0.0/0 next-hop 10.0.17.2
set service dns forwarding allow-from '10.0.5.0/24'
set service dns forwarding listen-address '10.0.5.1'
set service dns forwarding system
set service ssh listen-address '0.0.0.0'
set system host-name 'fw2-ethan'
set system name-server '10.0.17.2'
```

## Reflection

MAKE SURE TO TRIPLE CHECK YOUR VYOS COMMANDS
SAVE THE GITHUB

Besides forgetting to save my GitHub and having to rewrite all of my documentation, the setup for this lab was more daunting at the start then once I was able to break it down and begin working on it. Once I got into the flow of it there wasn't too many setbacks I encountered.