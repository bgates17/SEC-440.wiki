# Configuration:
## AWS Ubuntu 20.04
* Create a key-pair called "SEC-440"
* Save the key-pair to a folder on your desktop
* In the AWS classroom console, launch a VM called Ubuntu Server 20.04 LTS (64-bit x86)
* Make sure the public IP is auto-assigned
* Create a security group that allows UDP 51900 with the source IP being "my IP"
* Test connectivity with an SSH from host computer `ssh -i Desktop/sec440-keys/sec-440.pem ubuntu@ec2-34-239-207-85.compute-1.amazonaws.com`
* (Note: IP and ec2 number may change when the instance is restarted.)

## Installing WireGuard on AWS and xUbuntu-LAN
```
sudo apt-get update
sudo apt-get install wireguard
sudo -i 
cd /etc/wireguard
umask 077; wg genkey | tee privatekey | wg pubkey > up
```
### On AWS
```
ip link add wg0 type wireguard
ip addr add 10.0.101.1/24 dev wg0
wg set wg0 private-key privatekey
wg set wg0 listen-port 51900
ip link set wg0 up
```
### On xUbuntu-LAN
```
ip link add wg0 type wireguard
ip addr add 10.0.101.2/24 dev wg0
wg set wg0 private-key privatekey
wg set wg0 listen-port 51900
ip link set wg0 up
```
### On AWS and xUbuntu
```
wg set wg0 peer (public_ip_of_peer)
wg showconf wg0 | tee /etc/wireguard/wg0.conf
wg-quick down wg0
wq-quick up wg0
```
* Also edit wg0.conf as shown [here](https://github.com/bgates17/SEC-440/tree/master) (may need to do a down and up again)
### On AWS
* sysctl -w net.ipv4.ip_forward=1
* sysctl -p

## Configuring RDP Windows Server
* Use image "Microsoft Windows Server 2019 Base"
* Make sure subnet and vpc are the same as the Ubuntu box.
* Disable public IP and add to wireguard security group
* Use SEC440 key pair
### Add rules to security group
* Allow RDP port 3389 to the source of the security group
* Allow ICMP IPv4 to the source of security group

## Test Tunnel
* Trying pinging 10.0.101.1 from 10.0.101.2 and vice versa
* From xUbuntu-LAN use remmina to RDP into Windows Server Private IP