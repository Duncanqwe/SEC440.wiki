## Creating a new Linux instance 
![image](https://github.com/Duncanqwe/SEC440/assets/70866959/d930cdc0-4042-411f-a088-fe02350f0d88)
## SSH into new instance
![image](https://github.com/Duncanqwe/SEC440/assets/70866959/d186bdbe-801c-4adf-bbbf-d9b333a7b1f1)
## Wireguard Setup
### Wireguard install (On both machines)
```
sudo apt-get update 
sudo apt-get install wireguard
```
### Creating Keypairs
* Use sudo -i to do as root
* Create them in the /etc/wireguard folder
* Use the wg genkey and wg pubkey commands
### AWS Box
```
[Interface]
ListenPort = 51900
PrivateKey = (AWS Private Key)
Address = 10.0.101.1/24

[Peer]
PublicKey = (440 Public Key)
AllowedIPs = 10.0.101.2/32
Endpoint = 10.0.5.6:51900

ip link add wg0 type wireguard
ip addr add 10.0.101.2/24 dev wg0
wg set wg0 private-key /etc/wireguard/aws-priv-key
wg set wg0 listen-port 51900
ip link set wg0 up
wg set wg0 peer (AWS Public Key) allowed-ips 10.0.101.1/32 endpoint (AWS Public IP DNS):51900
wg showconf wg0 | tee /etc/wireguard/wg0.conf
```
### SEC 440 Box
```
[Interface]
ListenPort = 51900
PrivateKey = (440 Linux Private Key)
Address = 10.0.101.2/24

[Peer]
PublicKey = (AWS Public Key)
AllowedIPs = 10.0.101.1/32
Endpoint = (AWS Public IP DNS):51900
PersistentKeepalive = 25

ip link add wg0 type wireguard
ip addr add 10.0.101.2/24 dev wg0
wg set wg0 private-key /etc/wireguard/privatekey
wg set wg0 listen-port 51900
ip link set wg0 up
wg set wg0 peer (AWS Public Key) allowed-ips 10.0.101.1/32 endpoint (AWS Public IP DNS):51900
wg showconf wg0 | tee /etc/wireguard/wg0.conf
```
![image](https://github.com/Duncanqwe/SEC440/assets/70866959/c1f6cb3b-11ef-495c-9ba4-87eb9857a6c6)

## Successful SSH from AWS box to SEC 440 BOx
![image](https://github.com/Duncanqwe/SEC440/assets/70866959/0d17beb7-1c65-4c4c-830b-869892cd51b3)

## Successful curl of a webserver on AWS Box
![image](https://github.com/Duncanqwe/SEC440/assets/70866959/fcf8949d-70c5-4778-a83f-2eea596f9aa3)

## AWS - Web via 440 LAN (Web Forwarding)
### AWS Box wg0.conf changes
```
PostUp = iptables -A FORWARD -i %i -j ACCEPT; iptables -A FORWARD -o %i -j ACCEPT; iptables -t nat -A POSTROUTING -o eth0 -j MASQUERADE 
PostDown = iptables -D FORWARD -i %i -j ACCEPT; iptables -D FORWARD -o %i -j ACCEPT; iptables -t nat -D POSTROUTING -o eth0 -j MASQUERADE 
AllowedIPs = 10.0.101.2/32,10.0.6.0/24
```
![image](https://github.com/Duncanqwe/SEC440/assets/70866959/319be7bb-8d61-41a8-835d-c9bf1f23d070)

### 440 LAN Box wg0.conf changes
```
PostUp = iptables -A FORWARD -i %i -j ACCEPT; iptables -A FORWARD -o %i -j ACCEPT; iptables -t nat -A POSTROUTING -o ens160 -j MASQUERADE 
PostDown = iptables -D FORWARD -i %i -j ACCEPT; iptables -D FORWARD -o %i -j ACCEPT; iptables -t nat -D POSTROUTING -o ens160 -j MASQUERADE 
```
![image](https://github.com/Duncanqwe/SEC440/assets/70866959/22dfc644-3fb4-4ed3-8e07-194749b11e55)

### After you restart both boxes and enable IP forwarding
```
sysctl -w net.ipv4.ip_forward=1
sysctl -p
wg-quick down wg0
wg-quick up wg0
```

## Checking connectivity 
* (Having issues with my webserver so it just says server unreachable)
![image](https://github.com/Duncanqwe/SEC440/assets/70866959/0f9eff2f-04d4-48e6-aa6c-23a310161767)
