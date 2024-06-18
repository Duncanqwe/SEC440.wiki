# Project 2 - Web and Proxy Redundancy
## Setup Plan
1. Web02
> 1. Basic setup like web01
2. HA01/02
> 1. Basic Box setup
3. Set up HAProxy on HA01/02
> 1. Add WEB01/02 to HAProxy
> 2. Setup keepalived on HA01/02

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


* 
* Make sure to restart `sudo systemctl restart haproxy` both haproxy after setup, use `sudo ss -tulnp | grep :80`to see if its listening

[HA Proxy Setup](https://www.haproxy.com/documentation/haproxy-configuration-tutorials/core-concepts/backends/)

[HA Proxy Setup RedHat](https://access.redhat.com/documentation/en-us/red_hat_enterprise_linux/7/html/load_balancer_administration/install_haproxy_example1)

[HA Proxy Backend](https://www.haproxy.com/blog/haproxy-configuration-basics-load-balance-your-servers)


## Keepalive setup

### FW01-02

`delete nat destination rule 10`

```
config
set nat destination rule 20 description 'HTTP from WAN --> HA'
set nat destination rule 20 destination address '10.0.17.103'
set nat destination rule 20 destination port '80'
set nat destination rule 20 inbound-interface 'eth0'
set nat destination rule 20 protocol 'tcp'
set nat destination rule 20 translation address '10.0.6.10'
set nat destination rule 20 translation port '80'
commit
```

### HA01

```
sudo apt update
sudo apt install keepalived -y
```

Next in `/etc/keepalived/keepalived.conf`

When configuring make sure to change `priority` from 200 to 100 on HA02
```
vrrp_instance ha {
    state MASTER
    interface ens160
    virtual_router_id 30
    priority 200
    advert_int 1
    authentication {
        auth_type PASS
        auth_pass ethan
    }
    virtual_ipaddress {
      10.0.6.10/24
    }
}
```
```
sudo systemctl restart keepalived
sudo systemctl status keepalived
```

```
sudo systemctl enable haproxy
sudo systemctl enable keepalived
```

### HA02

```
sudo apt update
sudo apt install keepalived -y
```

Next in `/etc/keepalived/keepalived.conf`

When configuring make sure to change `priority` from 200 to 100 on HA02
```
vrrp_instance ha {
    state BACKUP
    interface ens160
    virtual_router_id 30
    priority 200
    advert_int 1
    authentication {
        auth_type PASS
        auth_pass ethan
    }
    virtual_ipaddress {
      10.0.6.10/24
    }
}
```
```
sudo systemctl restart keepalived
sudo systemctl status keepalived
```

```
sudo systemctl enable haproxy
sudo systemctl enable keepalived
```


[Installing keepalived on ubuntu 20.04](https://www.questioncomputer.com/how-to-install-and-lab-keepalived-on-ubuntu-20-04-and-rocky-linux-8-5/)

[HA Cluster with keepalived](https://www.learnitguide.net/2021/11/configure-ha-cluster-using-keepalived.html)
