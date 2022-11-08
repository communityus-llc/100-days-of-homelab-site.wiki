[We are setting up a homelab similar to Techno Tim](https://www.youtube.com/watch?v=UoOcLXfa8EU&t=268s)
```
sudo apt update
sudo apt install mariadb-server-10.3 -y
sudo mysql_secure_installation
sudo mysql -u root
CREATE DATABASE `k3s`;
GRANT ALL PRIVILEGES ON `k3s`.* TO 'rancher'@'%' IDENTIFIED BY 'K3S@Passw0rd';
FLUSH PRIVILEGES;
exit
sudo nano /etc/mysql/mariadb.conf.d/50-server.cnf
#bind-address            = 127.0.0.1
sudo /etc/init.d/mysql restart
exit
```