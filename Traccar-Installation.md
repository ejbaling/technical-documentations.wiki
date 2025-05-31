OS: ubuntu-24.04lts

Database: MySQL Ver 8.0.39-0ubuntu0.24.04.2 for Linux on x86_64 ((Ubuntu))

Reference: https://github.com/traccar/traccar-docker#readme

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
3. Update /opt/traccar/traccar.xml
```
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE properties SYSTEM 'http://java.sun.com/dtd/properties.dtd'>
<properties>

    <!-- Documentation: https://www.traccar.org/configuration-file/ -->

    <entry key='database.driver'>com.mysql.cj.jdbc.Driver</entry>
    <entry key='database.url'>jdbc:mysql://10.0.0.132:3306/traccar?zeroDateTimeBehavior=round&amp;serverTimezone=Pacific/Auckland&amp;allowPublicKeyRetrieval=true&amp;useSSL=false&amp;allowMultiQueries=true&amp;autoReconnect=true&amp;useUnicode=yes&amp;characterEncoding=UTF-8&amp;sessionVariables=sql_mode=''</entry>
    <entry key='database.user'>traccar</entry>
    <entry key='database.password'>your-database-password</entry>

</properties>
```
4. Create container
```
sudo docker run --name traccar --hostname traccar --detach --restart unless-stopped --publish 80:8082 --publish 5000-5150:5000-5150 --publish 5000-5150:5000-5150/udp --volume /opt/traccar/logs:/opt/traccar/logs:rw --volume /opt/traccar/traccar.xml:/opt/traccar/conf/traccar.xml:ro traccar/traccar:latest
```
5. Web access. Note that this will only work if both the server and your workstation is in the same LAN.
```
http://10.0.0.132
```

## Install Tailscale
curl -fsSL https://tailscale.com/install.sh | sh

Log in to start using Tailscale by running:
```
sudo tailscale up --accept-routes --login-server=https://login.tailscale.com
```

Generate SSL Certificate
```
sudo tailscale cert myserver.tailc2bda.ts.net
```

## Setup Tailscale Funnel
Run `sudo tailscale funnel --bg 80` to expose the web server publicly. Access the website using the tailnet domain (e.g. `https://myserver.tailc2bda.ts.net`).The server can be a virtual machine running on Proxmox.

_### **At this stage, try first if it is working already. Disable proxy if not.**_

To disable the proxy, run: `sudo tailscale funnel -https=443 off`

## Setup Client Device SinoTrack ST-901
[st-901-user-manual-2-pdf.pdf](https://github.com/user-attachments/files/18387938/st-901-user-manual-2-pdf.pdf)

