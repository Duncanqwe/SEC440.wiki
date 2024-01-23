# Initial Setup
## Vyos 1 & 2
### Vyos 1
Network Information
| ETH0  | Netmask | ETH1  | Netmask |
| ------------- | ------------- | ------------- | ------------- |
|  10.0.17.13 | /24 | 10.0.5.2 | /24 |

```

```

### Vyos 2
Network Information
| ETH0  | Netmask | ETH1  | Netmask |
| ------------- | ------------- | ------------- | ------------- |
|  10.0.17.73 | /24 | 10.0.5.3 | /24 |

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