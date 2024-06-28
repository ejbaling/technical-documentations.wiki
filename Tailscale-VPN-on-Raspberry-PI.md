
# Tailscale VPN on Raspberry PI
OS: Raspberry PI

## Set a static IP address on eth0
```
sudo nano /etc/dhcpcd.conf
```
```
interface wlan0
metric 202 # force to use this route

interface eth0
metric 303
static ip_address=10.0.0.1/20
static routers=10.0.0.1
static domain_name_servers=10.0.0.1 8.8.8.8
```
Execute 'route' to check
```
route
```
## Install dnsmasq that includes the DHCP server
```
sudo apt install dnsmasq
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
## Install Tailscale
### Install the apt-transport-https plugin
```
sudo apt-get install apt-transport-https
```
### Add Tailscale’s package signing key and repository
```
curl -fsSL https://pkgs.tailscale.com/stable/raspbian/bullseye.noarmor.gpg | sudo tee /usr/share/keyrings/tailscale-archive-keyring.gpg > /dev/null
curl -fsSL https://pkgs.tailscale.com/stable/raspbian/bullseye.tailscale-keyring.list | sudo tee /etc/apt/sources.list.d/tailscale.list
```
### Install Tailscale
```
sudo apt-get update
sudo apt-get install tailscale
```
## References:
* https://raspberrytips.com/dhcp-server-on-raspberry-pi/

