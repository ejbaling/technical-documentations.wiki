OS: Debian 12

## Step By Step Debian 12 Installation - https://sangomakb.atlassian.net/wiki/x/EoCbEQ

1. Download the latest netinstall version of Debian 12 up at [Debian -- Downloading Debian](https://www.debian.org/download) (debian-12.7.0-amd64-netinst.iso)
* Guided - use entire disk
* All files in one partition (recommended for new users)
* For software selection step, only check "SSH server" and "standard system utilities"
2. Add Debian user to sudo group using usermod
Using the root account, run command
```
usermod -aG sudo emmanuel
```
To run root level commands, switch to the root user
```
su -
```

Do not just use `su`, install will break.

## FreePBX 17 Installation - https://sangomakb.atlassian.net/wiki/spaces/FP/pages/230326391/FreePBX+17+Installation
Run the install script - ssh to the Debian 12 system as 'root' user and run the following commands
```
cd /tmp
wget https://github.com/FreePBX/sng_freepbx_debian_install/raw/master/sng_freepbx_debian_install.sh  -O /tmp/sng_freepbx_debian_install.sh
bash /tmp/sng_freepbx_debian_install.sh
```
Post install message:

![Screenshot 2024-09-27 205720](https://github.com/user-attachments/assets/44254467-3d54-45a1-88c0-ca1870a7829c)

Switch to root user
```
su -
```

Run
```
fwconsole ma refreshsignatures
```

Fail2ban is causing a lot of access issues. Delete it.
```
rm -rf /etc/fail2ban
```

Add trusted devices for web access. These are the IP addresses of your workstation from where you are accessing FreePBX.
```
fwconsole firewall add trusted 10.0.0.23/20
fwconsole firewall add trusted 100.87.102.97/32
```

In your browser, enter http://10.0.0.134

* Enable Sangoma firewall. Follow the steps until you see the dashboard.

When audio is not working then do not set External Address in NAT Settings and the External Ip Address field in SIP Settings.

## Cisco SPA 112 Setup
Access URL - http://10.0.0.135

### Quick Setup
```
Proxy: 10.0.0.134:8858
Display Name: 200
User Id: 200
Password: your-assigned-password
```
### SIP Parameters
```
SIP TCP Port Min: 8858
SIP TCP Port Max: 8858
```
### RTP Parameters
```
RTP Port Min: 19801
RTP Port Max: 20000
```
### Line 1 -> SIP Settings
```
SIP Transport: UDP
SIP Port: 8858
```
### Line 1 -> Proxy and Registration
```
Proxy: 10.0.0.134:8858
```
### Line -> Subscriber Information
```
Display Name: 200
User ID: 200
Password: your-assigned-Password
Use Auth ID: no
```



