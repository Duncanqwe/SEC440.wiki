# Web Application and Database Redundancy

## DB01-3 Setup

### User/Hostname Setup

#### DB01
```
sudo adduser ethan
sudo usermod -aG sudo ethan
sudo hostnamectl set-hostname "db01-ethan"
```

#### DB02
```
sudo adduser ethan
sudo usermod -aG sudo ethan
sudo hostnamectl set-hostname "db02-ethan"
```

#### DB03
```
sudo adduser ethan
sudo usermod -aG sudo ethan
sudo hostnamectl set-hostname "db03-ethan"
```

### Network Setup
```
sudo nano /etc/netplan/00-installer-config.yaml
```
#### DB01
```
# This is the network config written by 'subiquity'
network:
  ethernets:
    ens160:
      addresses:
        - 10.0.5.201/24
      routes:
        - to: default
          via: 10.0.5.1
      nameservers:
          addresses: [10.0.5.1]
  version: 2

```

#### DB02
```
# This is the network config written by 'subiquity'
network:
  ethernets:
    ens160:
      addresses:
        - 10.0.5.202/24
      routes:
        - to: default
          via: 10.0.5.1
      nameservers:
          addresses: [10.0.5.1]
  version: 2

```

#### DB03
```
# This is the network config written by 'subiquity'
network:
  ethernets:
    ens160:
      addresses:
        - 10.0.5.203/24
      routes:
        - to: default
          via: 10.0.5.1
      nameservers:
          addresses: [10.0.5.1]
  version: 2

```