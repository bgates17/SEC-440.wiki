# Setup:

## Vyos1 + Vyos2
### Configure Interfaces
* Before launch, make sure all 3 network adapters are correct (WAN, LAN, OPT).
* Login using default Vyos user with given password
* `configure`
* `del interfaces ethernet eth0 address dhcp`
* `set interfaces ethernet eth0 address 10.0.17.13/24` (Vyos2 = 10.0.17.53/24)
* `set interfaces ethernet eth0 description 'wan'` 
* `set interfaces ethernet eth1 address 10.0.5.2/24` (Vyos2 = 10.0.5.3/24)
* `set interfaces ethernet eth1 description 'lan'`
* `set interfaces ethernet eth2 address 10.0.6.2/24` (Vyos2 = 10.0.6.3/24)
* `set interfaces ethernet eth2 description 'opt'`
* `set protocols static route 0.0.0.0/0 next-hop 10.0.17.2`
* `commit`
* `save`

### DNS Forwarding
* `set service dns forwarding system`
* `set service dns forwarding listen-address 10.0.5.2` (Vyos2 = 10.0.5.3)
* `set service dns forwarding allow-from 10.0.5.0/24`
* `set service dns forwarding listen-address 10.0.6.2` (Vyos2 = 10.0.6.3)
* `set service dns forwarding allow-from 10.0.6.0/24`
* `commit`
* `save`

### NAT Config
* `set nat source rule 10 outbound-interface eth0`
* `set nat source rule 10 source address 10.0.5.0/24`
* `set nat source rule 10 translation address masquerade`
* `set nat source rule 10 description "LAN to WAN"`

* `set nat source rule 20 outbound-interface eth0`
* `set nat source rule 20 source address 10.0.6.0/24`
* `set nat source rule 20 translation address masquerade`
* `set nat source rule 20 description "OPT to WAN"`
* `commit`
* `save`

### Port Forward
* `set nat destination rule 30 description "HTTP to WEB"`
* `set nat destination rule 30 translation address 10.0.5.100`
* `set nat destination rule 30 inbound-interface eth0`
* `set nat destination rule 30 destination port 80`
* `set nat destination rule 30 protocol tcp`

* `set nat destination rule 40 description "SSH to WEB"`
* `set nat destination rule 40 translation address 10.0.5.100`
* `set nat destination rule 40 inbound-interface eth0`
* `set nat destination rule 40 destination port 22`
* `set nat destination rule 40 protocol tcp`
* `commit`
* `save`

### VRRP WAN
* `set high-availability vrrp group wangroup3 vrid 153`
* `set high-availability vrrp group wangroup3 interface eth0`
* `set high-availability vrrp group wangroup3 virtual-address 10.0.17.73/24`
* `commit`
* `save`

### VRRP LAN
* `set high-availability vrrp group langroup3 vrid 100`
* `set high-availability vrrp group langroup3 interface eth1`
* `set high-availability vrrp group langroup3 virtual-address 10.0.5.1/24`
* `commit`
* `save`

### VRRP OPT
* `set high-availability vrrp group optgroup3 vrid 200`
* `set high-availability vrrp group optgroup3 interface eth2`
* `set high-availability vrrp group optgroup3 virtual-address 10.0.6.1/24`
* `commit`
* `save`

## xUbuntu-wan 
### Configure Network
* Make sure network is set to WAN before starting
* Login using champuser and given password
* `sudo hostnamectl set-hostname xubuntu-wan`
* Go to wired connect 1 and configure it manually
* `IP = 10.0.17.33/24`
* `Gateway = 10.0.17.2`
* `DNS = 10.0.17.2`

## xUbuntu-lan
### Configure Network
* Make sure network is set to LAN before starting
* Login using champuser and given password
* `sudo hostnamectl set-hostname xubuntu-lan`
* Go to wired connection 1 and configure it manually
* `IP = 10.0.5.6/24`
* `Gateway = 10.0.5.1`
* `DNS = 10.0.5.1, 10.0.5.2, 10.0.5.3`

## Web01
* [Files](https://github.com/bgates17/SEC-440/tree/master/web01)
### Configure Network
* Make sure web01 is on LAN before starting
* Login using root and given password
* Create a named sudo user for later
* `nmtui`
* `Hostname = web01`
* `IP = 10.0.5.100/24`
* `Gateway = 10.0.5.1`
* `DNS = 10.0.5.1, 10.0.5.2, 10.0.5.3`
* `systemctl restart network`

### Enable SSH and HTTP
* `sudo yum -y install openssh-server openssh-clients`
* `yum install httpd`
* `systemctl start httpd`
* `systemctl enable httpd`
* `systemctl start sshd`
* `systemctl enable sshd`
* `firewall-cmd --add-port=80/tcp --permanent`
* `firewall-cmd --add-port=22/tcp --permanent`
* `firewall-cmd --reload`
* `nano /etc/ssh/sshd_config`
* Change PermitRootLogin to no
* `nano /var/www/html/index.html`
* Write a message for the web page

### Multi-Factor Authentication
* `sudo yum install https://dl.fedoraproject.org/pub/epel/epel-release-latest-7.noarch.rpm`
* `sudo yum install google-authenticator`
* `google-authenticator`
* `y,y,y,n,y`
* `sudo nano /etc/pam.d/sshd`
* Add "auth required pam_google_authenticator.so nullok" under -session
* `sudo nano /etc/ssh/sshd_config`
* Change "ChallengeResponseAuthentication" to yes
* `sudo systemctl restart sshd.service`

## Sources:
* https://docs.vyos.io/en/latest/configuration/highavailability/
* https://technologyrss.com/port-forward-using-vyos-router/
* https://phoenixnap.com/kb/how-to-enable-ssh-centos-7
* https://www.digitalocean.com/community/tutorials/how-to-set-up-multi-factor-authentication-for-ssh-on-centos-7