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

# Resources:
* [Install LAMP](https://www.digitalocean.com/community/tutorials/how-to-install-linux-apache-mysql-php-lamp-stack-on-centos-7)
* [Install Wordpress](https://www.digitalocean.com/community/tutorials/how-to-install-wordpress-on-centos-7)
* [Remote Database](https://www.linode.com/docs/guides/configure-wordpress-remote-database/)