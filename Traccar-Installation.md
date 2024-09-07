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
## Install Traccar
Download the latest installer
```
wget https://www.traccar.org/download/traccar-linux-64-latest.zip
```



