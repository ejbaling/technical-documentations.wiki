
# Tailscale VPN on Raspberry PI
Hardware: Run `cat /proc/cpuinfo` to get the model
```
Raspberry Pi 3 Model B Plus Rev 1.3
```

OS: Raspberry PI
Run to get OS details
```
cat /etc/os-release
```

```
PRETTY_NAME="Debian GNU/Linux 12 (bookworm)"
NAME="Debian GNU/Linux"
VERSION_ID="12"
VERSION="12 (bookworm)"
VERSION_CODENAME=bookworm
ID=debian
HOME_URL="https://www.debian.org/"
SUPPORT_URL="https://www.debian.org/support"
BUG_REPORT_URL="https://bugs.debian.org/"
```

## For Bookworm 64-bit, Bullseye there is no /etc/dhcpd.conf file. Run command
```
sudo nmtui
```

## Set a static IP address on eth0 (Skip if using Bookworm)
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
## Set traffic forwarding

```
sudo nano /etc/sysctl.conf
```
Uncomment the following line to enable IP forwarding
```
net.ipv4.ip_forward=1
```
## Add iptable rules
```
sudo iptables -t nat -A POSTROUTING -o wlan0 -j MASQUERADE
sudo iptables -A FORWARD -i wlan0 -o eth0 -m state --state RELATED,ESTABLISHED -j ACCEPT
sudo iptables -A FORWARD -i eth0 -o wlan0 -j ACCEPT
```
### Apply iptables rules on restart
Install iptables-persistent package
```
sudo apt-get install iptables-persistent
```
Rules are saved to the configuration file /etc/iptables/rules.v4 and /etc/iptables/rules.v6.

Make sure service are enabled using the systemctl command:
```
sudo systemctl is-enabled netfilter-persistent.service
```
If not enable it:
```
sudo systemctl enable netfilter-persistent.service
```
To get status:
```
sudo systemctl status netfilter-persistent.service
```
To update:
```
sudo netfilter-persistent save
```
Displaying saved rules
```
sudo cat /etc/iptables/rules.v4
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
Execute to join your Tailscale network
```
sudo tailscale up --accept-routes --advertise-routes=10.0.0.0/20,192.168.100.0/24 --snat-subnet-routes=false --advertise-exit-node
```

## References:
* https://tailscale.com/download/linux/rpi-bullseye
* https://raspberrytips.com/dhcp-server-on-raspberry-pi/
* https://www.nextpcb.com/blog/how-to-turn-a-raspberry-pi-into-a-router

