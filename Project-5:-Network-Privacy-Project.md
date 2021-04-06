# Traefik Reverse Proxy on Ubuntu using Docker:

### VMs Needed:
* Ubuntu 20.04
* xUbuntu 
* CentOS 7
* VyOS
* Server 2019 GUI

### Assigned IP's and Hostnames:
* Vyos WAN = 10.0.17.53/24
* Vyos LAN = 10.0.5.1/24
* xUbuntuJB-WAN = 10.0.17.105/24
* srv19-jb = 10.0.5.10/24
* ubuntu-jb = 10.0.5.100/24
* centos7-jb = 10.0.5.50/24

### Resources:
* https://www.digitalocean.com/community/tutorials/how-to-use-traefik-as-a-reverse-proxy-for-docker-containers-on-ubuntu-20-04
* https://doc.traefik.io/traefik/
* https://www.digitalocean.com/community/tutorials/how-to-use-traefik-1-7-21-as-a-reverse-proxy-for-docker-containers-on-centos-7-2

# Configuring Machines:
## Vyos Firewall
* Network Adapter 1 = WAN, Network Adapter 2 = LAN
### Interfaces
```
configure
del interfaces ethernet eth0 address dhcp
set interfaces ethernet eth0 address 10.0.17.53/24
set interfaces ethernet eth0 description 'WAN'
set interfaces ethernet eth1 address 10.0.5.1/24
set interfaces ethernet eth1 description 'LAN'
set protocols static route 0.0.0.0/0 next-hop 10.0.17.2
commit
save
```
### DNS Forwarding
```
set service dns forwarding system
set service dns forwarding listen-address 10.0.5.1
set service dns forwarding allow-from 10.0.5.0/24
```
### NAT from LAN to WAN
```
set nat source rule 10 outbound-interface eth0
set nat source rule 10 source address 10.0.5.0/24
set nat source rule 10 translation address masquerade
set nat source rule 10 description "LAN to WAN"
```

## xUbuntu1
* Network Adapter 1 = WAN
```
IP = 10.0.17.105/24
Gateway/DNS = 10.0.17.2
Hostname = sudo hostnamectl set-hostname xUbuntuJB-WAN
```

## Server 2019 GUI
### Initial Config
* Network Adapter 1 = LAN
* We could have done an MGMT network for this, but since our focus wasn't on active directory we kept the network simple
```
IP = 10.0.5.10/24
Gateway/DNS = 10.0.5.1
Hostname = srv19-jb
```
### Active Directory Config
* Install active directory domain services in the manage tab and add DNS manager
* Deploy the new domain by adding a new forest called "benjosh.local" and give it a password
* Use defaults for the rest of the configuration
* Now right click on the active directory and click on users and computers
* Add a user to the users folder named "BenJosh-adm" and add them to the administrators group and domain admins
* In computers add any other machine on the network to access through the domain
* In DNS Manager create A and PTR records for all computers
* For Traefik add A records for (db-admin.benjosh.local, blog.benjosh.local, and monitor.benjosh.local)

## Ubuntu 20.04 for Traefik
### Initial Config
* Log in as champuser
```
adduser benjosh
usermod -aG sudo benjosh
hostnamectl set-hostname "ubuntu-jb"
```
### Interface Config
```
sudo nano /etc/netplan/00-installer-config.yaml
```
```
network:
  ethernets:
    ens160:
      dhcp4: false
      addresses:
        - 10.0.5.100/24
      gateway4: 10.0.5.1
      nameservers:
          addresses: [10.0.5.10]
          search: [benjosh.local]
  version: 2
```
```
sudo netplan apply
```
### Firewall
```
ufw allow openssh
ufw enable
ufw status
```
### Docker Install
```
sudo apt update
sudo apt install apt-transport-https ca-certificates curl software-properties-common
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -
sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu focal stable"
sudo apt update
apt-cache policy docker-ce
sudo apt install docker-ce
sudo systemctl status docker
```
### Docker Compose Install
```
sudo curl -L "https://github.com/docker/compose/releases/download/1.27.4/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose
sudo chmod +x /usr/local/bin/docker-compose
docker-compose --version
```
### Traefik Install and Configuration
```
sudo apt-get install apache2-utils
htpasswd -nb admin admin
```
* Save the output for later
```
Output:
admin:$apr1$VYQQP9WO$J1aOwsX81k83jcTIPz51J/
```
```
nano traefik.toml
```
* Configure the file as shown [here](https://github.com/bgates17/SEC-440/blob/master/traefik.toml)
```
docker network create web
touch acme.json
chmod 600 acme.json
```
```
docker run -d \
  -v /var/run/docker.sock:/var/run/docker.sock \
  -v $PWD/traefik.toml:/traefik.toml \
  -v $PWD/acme.json:/acme.json \
  -p 80:80 \
  -p 443:443 \
  -l traefik.frontend.rule=Host:monitor.benjosh.local \
  -l traefik.port=8080 \
  --network web \
  --name traefik \
  traefik:1.7-alpine

```
### Creating Containers with Traefik
```
nano docker-compose.yml
```
* Configure the file as shown [here](https://github.com/bgates17/SEC-440/blob/master/docker-compose.yml)
```
export WORDPRESS_DB_PASSWORD=admin
export MYSQL_ROOT_PASSWORD=admin
docker-compose up -d
```
## Centos7 for Traefik
* Use nmtui to configure network