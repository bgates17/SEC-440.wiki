# Hostnames and IP's:
```
WAN:
xubuntu-wan = 10.0.17.33
vyos = 10.0.17.53

LAN:
vyos = 10.0.5.2
ad01-ben = 10.0.5.5
wks1-ben = 10.0.5.150
fs1-ben = 10.0.5.7
web01 = 10.0.5.100
xubuntu-lan = 10.0.5.6
```
# Prerequisites:
## AD/DS DNS and DHCP on AD01
### Network/Hostname
```
Hostname = ad01-ben
IP = 10.0.5.5
Gateway = 10.0.5.2
DNS = 10.0.5.2, 8.8.8.8
DNS = will be local after setting up
```
### Installing tools
* Manage -> Add roles a features -> ADDS, DHCP, DNS roles -> Install
### Configure Domain
* Deploy the domain by clicking on configure under the flag
* Add a new forest called ben.local
* Create a password and then default the rest
* Add computers to the domain config
* Add users for domain admin and regular user
### Configure DNS
* In DNS manager create reverse zones for the network and add any computers configured into the forward lookup zone
### Configure DHCP
* Add a scope for the LAN network
* Range should be 10.0.5.150 - 10.0.5.200
* Gateway should be 10.0.5.2
* Domain should be ben.local

## Wks1
* Set the network adapter to LAN and launch the box
* Password is the default Champlain password from last year, not this year
* DHCP should complete the network configurations for us
* Join the domain and change the hostname to wks1-ben
* Make sure to add DNS and Domain records on ad01-ben

## fs1-ben
### Network Config
```
netsh interface ipv4 set address name="Ethernet0" static 10.0.5.7 255.255.255.0 10.0.5.2 store=persistent
netsh interface ipv4 set address name="Ethernet0" source=static address="10.0.5.5"
netdom renamecomputer WIN-GKOQER02U1V /Newname "fs1-ben"
netsh interface ipv4 show config
```
* Reboot the machine and then we can join the domain
```
netdom join fs1-ben /domain:ben.local /UserD:ben-adm /PasswordD:password
```
* Reboot again and we should be domain joined
* Add DNS and domain records on ad01-ben
### Setting up the share
```
mkdir c:\kerberos-share
echo "Message" > kerberos-share.txt
NET SHARE kerberos-share=c:\kerberos-share "/GRANT:Everyone,FULL"
```