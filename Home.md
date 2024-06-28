
# Tailscale VPN on Raspberry PI
OS: Raspberry PI

## Set a static IP address on eth0
```
sudo nano /etc/dhcpcd.conf
```
```
interface eth0
static ip_address=10.0.0.1/20
static routers=10.0.0.1
static domain_name_servers=10.0.0.1 8.8.8.8
```


