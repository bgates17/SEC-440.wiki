# Setup:

## Web02
### Initial Configuration
* Make sure web02 is on LAN
* Make a named sudo user
* `nmtui`
* `Hostname = web02`
* `IP = 10.0.5.101/24`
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
* Write a message for the web02 page

## ha1 + ha2 (Proxies)
### Initial Configuration
* Set to OPT network before starting up the machines.
* Make a named sudo user
* Change hostname
* Edit the network file: `sudo nano /etc/netplan/00-installer-config.yaml`
* `ens160:`
> * `dhcp4: false`
> * `addresses: [10.0.6.100/24]` (10.0.6.101/24 for ha2)
> * `gateway4: 10.0.6.1`
> * `nameservers:`
>> * `addresses: [10.0.6.1, 10.0.6.2, 10.0.6.3]`
* Now just do a `sudo netplan apply`

### Setting up HAProxy
* `sudo add-apt-repository ppa:vbernat/haproxy-1.7`
* `sudo apt update`
* `sudo apt install -y haproxy`

* Edit the configuration file for HAProxy `sudo nano /etc/haproxy/haproxy.cfg`
* At the bottom of the file add the following

* `frontend http_front`
> * `bind *:80`
> * `stats uri /haproxy?stats`
> * `default_backend http_back`

* `backend http_back`
> * `balance roundrobin`
> * `server web01 10.0.5.100:80 check`
> * `server web02 10.0.5.101:80 check`


## Sources:
* https://upcloud.com/community/tutorials/haproxy-load-balancer-ubuntu/