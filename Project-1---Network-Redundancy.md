# Setup:
## Vyos1
* Before launch, make sure all 3 network adapters are correct (WAN, LAN, OPT).
* Login using default Vyos user with given password
* `configure`
* `del interfaces ethernet eth0 address dhcp`
* `set interfaces ethernet eth0 address 10.0.17.13/24`
* `set interfaces ethernet eth0 description 'wan'`
* `set interfaces ethernet eth1 address 10.0.5.2/24`
* `set interfaces ethernet eth1 description 'lan'`
* `set protocols static route 0.0.0.0/0 next-hop 10.0.17.13`
* `commit`
* `save`