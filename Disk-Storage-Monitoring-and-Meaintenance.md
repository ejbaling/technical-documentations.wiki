Use Clonezilla if there is a need to delete partitions from disk.
Choose command prompt from one of Clonezilla's options.
lsblk and fdisk command:
```
lsblk
fdisk /dev/sdX
```

Attach the disk to be check on a computer with Ubuntu OS
```
emmanuel@hp-server:~$ cat /etc/os-release
PRETTY_NAME="Ubuntu 24.04.2 LTS"
NAME="Ubuntu"
VERSION_ID="24.04"
VERSION="24.04.2 LTS (Noble Numbat)"
VERSION_CODENAME=noble
```
Run lsblk
```
emmanuel@hp-server:~$ lsblk
NAME                      MAJ:MIN RM   SIZE RO TYPE MOUNTPOINTS
sda                         8:0    0 232.9G  0 disk
├─sda1                      8:1    0     1M  0 part
├─sda2                      8:2    0     2G  0 part /boot
└─sda3                      8:3    0 230.9G  0 part
  └─ubuntu--vg-ubuntu--lv 252:0    0 230.9G  0 lvm  /
sdb                         8:16   0 298.1G  0 disk
```
Run the following commands to install smartmontools
```
sudo apt-get update
sudo apt-get install smartmontools
sudo smartctl --version
```
Check if SMART support is enabled
```
sudo smartctl -i /dev/sdb
```
displays all SMART information for a hard drive. Use this link as reference https://www.liquidweb.com/blog/smartctl-utility-in-smartmontools-for-linux/
```
sudo smartctl -all /dev/sdb
```

## Manual Test
This will run in background
```
sudo smartctl -t long /dev/sdb
```
## Check status of test
```
sudo smartctl -l selftest /dev/sdb
```
## Setting up a script to monitor this regularly or email alerts
Step-by-Step Setup
### 1. Install Required Tools
```
sudo apt update
sudo apt install smartmontools msmtp msmtp-mta mailutils
```
### 2. Configure msmtp for Sending Email
Edit (or create) ~/.msmtprc:
```
nano ~/.msmtprc
```
Add your email provider settings. Example for Gmail:
```
defaults
auth           on
tls            on
tls_trust_file /etc/ssl/certs/ca-certificates.crt
logfile        ~/.msmtp.log

account        gmail
host           smtp.gmail.com
port           587
from           your.email@gmail.com
user           your.email@gmail.com
passwordeval   "gpg --quiet --for-your-eyes-only --no-tty --decrypt ~/.gmail-password.gpg"

account default : gmail
```
To store your Gmail app password encrypted:
```
echo "your_app_password_here" | gpg --symmetric --cipher-algo AES256 -o ~/.gmail-password.gpg
chmod 600 ~/.gmail-password.gpg
chmod 600 ~/.msmtprc
```
### 3. Create SMART Monitoring Script
Save this as ~/smart-monitor.sh:
```
#!/bin/bash

DRIVE="/dev/sda"
LOG="/tmp/smartlog.txt"
EMAIL="your.email@gmail.com"

smartctl -a "$DRIVE" > "$LOG"

ISSUES=$(grep -E "Reallocated_Sector_Ct|Current_Pending_Sector|Offline_Uncorrectable" "$LOG" | awk '$10 > 0')

if [ -n "$ISSUES" ]; then
    mail -s "⚠️ SMART Alert: Disk Issues Detected on $(hostname)" "$EMAIL" < "$LOG"
fi
```
Make it executable:
```
chmod +x ~/smart-monitor.sh
```
### 4. Schedule with cron
Edit your crontab:
```
crontab -e
```
Add this line to run every day at 6AM:
```
0 6 * * * /home/yourusername/smart-monitor.sh
```
Result
If any SMART attribute indicates a problem, you'll get an email like:

⚠️ SMART Alert: Disk Issues Detected on mymachine

## Telegram Alerts
### 1. Create a Bot
* Open Telegram and search for @BotFather
* Send /newbot and follow prompts to get your Bot Token
* Save the token
### 2. Get Your Chat ID
Send a message to your bot, then run:
```
curl -s "https://api.telegram.org/bot<your-bot-token>/getUpdates"
```
Look for "chat":{"id":123456789,...} — that's your Chat ID.
### 3. Update Your Script
Replace the mail command in smart-monitor.sh with this:
```
BOT_TOKEN="your_bot_token"
CHAT_ID="your_chat_id"
MESSAGE="⚠️ SMART Alert on $(hostname): Potential disk issues found on $DRIVE"

curl -s -X POST "https://api.telegram.org/bot$BOT_TOKEN/sendMessage" \
    -d chat_id="$CHAT_ID" \
    -d text="$MESSAGE"
```
## Slack Alerts
### 1. Create Incoming Webhook
* Go to: https://api.slack.com/apps
* Create an app → Add Incoming Webhooks → Enable → Add a webhook to your workspace
* Pick a channel → Copy the Webhook URL
### 2. Update Your Script
Again, replace the mail command with:
```
SLACK_WEBHOOK="https://hooks.slack.com/services/your/webhook/url"
MESSAGE="⚠️ *SMART Alert* on $(hostname):\nDisk $DRIVE shows signs of failure."

curl -X POST -H 'Content-type: application/json' \
    --data "{\"text\":\"$MESSAGE\"}" \
    "$SLACK_WEBHOOK"
```
## Combine All Notifications
If you want all three (Email, Telegram, Slack), you can add all of them into your script. Just put each block under your if [ -n "$ISSUES" ]; then.

~/smart-monitor.sh
```
#!/bin/bash

# === CONFIG ===
DRIVE="/dev/sda"
LOG="/tmp/smartlog.txt"
EMAIL="your.email@gmail.com"

# Telegram
TG_BOT_TOKEN="your_telegram_bot_token"
TG_CHAT_ID="your_telegram_chat_id"

# Slack
SLACK_WEBHOOK="https://hooks.slack.com/services/your/webhook/url"

# === CHECK SMART ===
smartctl -a "$DRIVE" > "$LOG"

# Check critical SMART values
ISSUES=$(grep -E "Reallocated_Sector_Ct|Current_Pending_Sector|Offline_Uncorrectable" "$LOG" | awk '$10 > 0')

if [ -n "$ISSUES" ]; then
    HOST=$(hostname)
    SHORT_MSG="⚠️ SMART Alert on $HOST: Issues detected on $DRIVE"
    
    # === EMAIL ===
    mail -s "$SHORT_MSG" "$EMAIL" < "$LOG"

    # === TELEGRAM ===
    TG_MSG="$SHORT_MSG. Check disk health immediately."
    curl -s -X POST "https://api.telegram.org/bot$TG_BOT_TOKEN/sendMessage" \
        -d chat_id="$TG_CHAT_ID" \
        -d text="$TG_MSG"

    # === SLACK ===
    SLACK_MSG="*SMART Alert* on \`$HOST\`:\nDisk \`$DRIVE\` shows critical SMART warnings.\nCheck logs for details."
    curl -X POST -H 'Content-type: application/json' \
        --data "{\"text\":\"$SLACK_MSG\"}" \
        "$SLACK_WEBHOOK"
fi
```
## Final Steps
* Replace all your_... placeholders with your real values.
* Make executable:
```
chmod +x ~/smart-monitor.sh
```
* Schedule it via crontab to run daily:
```
crontab -e
```
Add:
```
0 6 * * * /home/yourusername/smart-monitor.sh
```

