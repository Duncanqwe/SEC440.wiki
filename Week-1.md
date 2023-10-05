## Redundant WAN

HA in [Vyos](https://docs.vyos.io/en/latest/configuration/highavailability/index.html)
### Basic Setup
* VRRP groups are created with the `set high-availability vrrp group $GROUP_NAME`
* `set high-availability vrrp group Foo vrid 10`
* `set high-availability vrrp group Foo interface eth0`
* `set high-availability vrrp group Foo address 192.0.2.1/24`
> * verify VRRP group status with `run show vrrp`
