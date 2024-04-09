# Project 2 - Web and Proxy Redundancy
## Web02
* Followed the same steps taken in the week 1 setup of [web01](https://github.com/Duncanqwe/SEC440/wiki/Week-1#web01)

## HA01 & 02
### HA01
```
sudo adduser ethan
sudo usermod -aG sudo ethan
```
![image](https://github.com/Duncanqwe/SEC440/assets/70866959/783408bc-b8f2-410a-bf6c-c88980a949bb)
`sudo netplan try`

### HA02
```
sudo adduser ethan
sudo usermod -aG sudo ethan
```
![image](https://github.com/Duncanqwe/SEC440/assets/70866959/6c27b9f4-588d-439a-91ea-68fe5f76541d)
`sudo netplan try`

## FW01 & 02
### FW01
```
set nat source rule 20 description 'NAT FROM OPT to WAN'
set nat source rule 20 outbound-interface eth0
set nat source rule 20 source address 10.0.6.0/24
set nat source rule 20 translation address masquerade
set service dns forwarding allow-from 10.0.6.0/24
set service dns forwarding listen-address 10.0.6.1
commit
save
```

### FW02
```
set nat source rule 20 description 'NAT FROM OPT to WAN'
set nat source rule 20 outbound-interface eth0
set nat source rule 20 source address 10.0.6.0/24
set nat source rule 20 translation address masquerade
set service dns forwarding allow-from 10.0.6.0/24
set service dns forwarding listen-address 10.0.6.1
commit
save
```

## HAProxy Setup
### HA01

`sudo nano /etc/haproxy/haproxy.cfg`

```
frontend HA
    bind *:80
    default_backend servers

backend servers
    balance roundrobin
    server web01 10.0.5.100:80 check
    server web02 10.0.5.101:80 check
```

### HA02

`sudo nano /etc/haproxy/haproxy.cfg`

```
frontend HA
    bind *:80
    default_backend servers

backend servers
    balance roundrobin
    server web01 10.0.5.100:80 check
    server web02 10.0.5.101:80 check
```
`sudo systemctl start haproxy`
`sudo systemctl status haproxy`


[HA Proxy Setup](https://www.haproxy.com/documentation/haproxy-configuration-tutorials/core-concepts/backends/)

[HA Proxy Setup RedHat](https://access.redhat.com/documentation/en-us/red_hat_enterprise_linux/7/html/load_balancer_administration/install_haproxy_example1)

[HA Proxy Backend](https://www.haproxy.com/blog/haproxy-configuration-basics-load-balance-your-servers)

