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
su root
```

2. 
