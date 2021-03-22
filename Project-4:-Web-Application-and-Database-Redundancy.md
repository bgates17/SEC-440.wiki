# Setup:
## Web01 + Web02
### Install LAMP
```
sudo yum install mariadb-server mariadb
sudo systemctl start mariadb
sudo mysql_secure_installation
sudo systemctl enable mariadb.service
sudo yum install php php-mysql
sudo systemctl restart httpd.service
```
### Configuring Wordpress
```
sudo yum install php-gd
sudo service httpd restart
```
```
cd ~
wget https://wordpress.org/wordpress-5.1.1.tar.gz
tar -xzf wordpress-5.1.1.tar.gz
sudo rsync -avP ~/wordpress/ /var/www/html/
mkdir /var/www/html/wp-content/uploads
sudo chown -R apache:apache /var/www/html/*
cd /var/www/html
cp wp-config-sample.php wp-config.php
nano wp-config.php
```
* Replaced wordpress, username, and password with my configurations
```
sudo yum update
```
```
cd /var/www/html/
sudo cp wp-config-sample.php wp-config.php
sudo nano wp-config.php
```
* Change the DB_NAME(benweb), DB_USER(ben), DB_PASSWORD(password), and DB_HOST(10.0.5.150)

## u1, u2, and u3
### Network Configuration and Basics
```
sudo adduser ben
sudo usermod -aG sudo ben
hostnamectl set-hostname (u1-u3)
sudo nano /etc/netplan/00-installer-config.yaml
```
* IPs will be 10.0.5.(150-152)
* Gateway is 10.0.5.1
* DNS is 10.0.5.1, 10.0.5.2, 10.0.5.3
* DHCP is false
```
sudo netplan apply
```
### Wordpress Backend
```
sudo apt-get update
sudo apt install mariadb-server
sudo mysql_secure_installation
```
* Change the bind-address to 10.0.5.150 in (/etc/mysql/mariadb.conf.d/50-server.cnf)
* I had this previously set to the IP of web01 and web02 which was wrong. I thought it was binding it to the remote web server, but it's binding the IP of the database. This took me about 4 hours to figure out...
```
sudo systemctl restart MySQL
sudo ufw allow MySQL
sudo MySQL -u root -p
CREATE DATABASE benweb;
CREATE USER 'ben'@'localhost' IDENTIFIED BY 'password';
GRANT ALL PRIVILEGES ON benweb.* TO 'ben'@'localhost';
CREATE USER 'ben'@'10.0.5.100' IDENTIFIED BY 'password';
GRANT ALL PRIVILEGES ON benweb.* TO 'ben'@'10.0.5.100';
FLUSH PRIVILEGES;
exit
```
* Testing user login
```
mysql -u ben -p
status;
exit
```
### Setting up KeepAliveD
```
sudo apt-get install keepalived
```
* Configure [keepalived.conf](https://github.com/bgates17/SEC-440/blob/master/keepalived.conf) in /etc/keepalived
```
sudo systemctl enable keepalived
sudo systemctl restart keepalived
```
* The virtual IP is 10.0.5.155/24

# Issues:
* Check WordPress version with `grep wp_version wp-includes/version.php`
* Install PHP version 7.2 on web01/02
* Error establishing database connection (never fixed)

# Resources:
* [Install LAMP](https://www.digitalocean.com/community/tutorials/how-to-install-linux-apache-mysql-php-lamp-stack-on-centos-7)
* [Install Wordpress](https://www.digitalocean.com/community/tutorials/how-to-install-wordpress-on-centos-7)
* [Remote Database](https://www.linode.com/docs/guides/configure-wordpress-remote-database/)