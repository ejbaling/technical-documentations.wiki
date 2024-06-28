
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
## Install dnsmasq that includes the DHCP server
```
sudo apt install DNSMasq
```
### Configure DNSMasq
```
sudo nano /etc/dnsmasq.conf
```
Add this configuration

```
interface=eth0
bind-dynamic
domain-needed
bogus-priv
dhcp-range=10.0.0.2,10.0.0.200,255.255.240.0,12h
```
Restart to apply changes
```
sudo service dnsmasq restart
```

## References:
* https://raspberrytips.com/dhcp-server-on-raspberry-pi/

