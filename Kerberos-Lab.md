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