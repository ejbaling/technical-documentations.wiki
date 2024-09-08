OS: ubuntu-24.04lts
Database: MySQL

## Create a new database and a new user

```
sudo mysql -u root

mysql> CREATE DATABASE traccar;
mysql> CREATE USER "traccar"@"localhost" IDENTIFIED BY "newpassword";
mysql> CREATE USER "traccar"@"%" IDENTIFIED BY "newpassword";
mysql> GRANT ALL PRIVILEGES ON traccar.* TO "traccar"@"localhost";
mysql> GRANT ALL PRIVILEGES ON traccar.* TO "traccar"@"%";
mysql> FLUSH PRIVILEGES;
```
## Install Traccar - Docker
1. Create work directories and files:
```
sudo mkdir -p /opt/traccar/logs /opt/traccar/conf
sudo touch /opt/traccar/conf/traccar.xml
sudo touch /opt/traccar/traccar.xml
sudo chmod R 755 /opt/traccar/traccar.xml
sudo chown -R emmanuel:emmanuel /opt/traccar/traccar.xml 
```
2. Get default traccar.xml:
```
sudo docker run --rm --entrypoint cat traccar/traccar:latest /opt/traccar/conf/traccar.xml > /opt/traccar/traccar.xml
```



