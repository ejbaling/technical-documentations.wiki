To report when a restart or power failure occurs on an Ubuntu system, you can use a combination of logging, systemd service analysis, and monitoring tools. Here's how you can set this up:

✅ Detecting Restarts and Power Failures
Ubuntu doesn’t distinguish between a manual reboot and a power failure directly, but both can be inferred from system logs or uptime gaps.

🔧 Setup Guide
1. Check for Unexpected Shutdowns
You can analyze logs using journalctl:

bash
Copy
Edit
journalctl --list-boots
This lists recent boots with timestamps. Gaps in time between entries or improper shutdown logs (e.g., no clean shutdown) suggest a power failure or crash.

To view last reboot reason:

bash
Copy
Edit
last -x | grep reboot
Or check for improper shutdowns:

bash
Copy
Edit
journalctl -b -1 -e | grep -i 'power'  # last boot logs
2. Log and Alert on Reboots or Crashes
Option A: Create a Startup Script That Sends Alerts
Create a systemd service that runs at boot.

bash
Copy
Edit
sudo nano /etc/systemd/system/reboot-alert.service
Example content:

ini
Copy
Edit
[Unit]
Description=Send alert on reboot
After=network-online.target
Wants=network-online.target

[Service]
Type=oneshot
ExecStart=/usr/local/bin/reboot-alert.sh

[Install]
WantedBy=multi-user.target
Create the alert script:

bash
Copy
Edit
sudo nano /usr/local/bin/reboot-alert.sh
Example content (email or webhook):

bash
Copy
Edit
#!/bin/bash

# Send email (requires mailutils installed)
echo "The server $(hostname) has rebooted at $(date)" | mail -s "Server Reboot Alert" you@example.com

# Or log to a file
echo "$(date) - Reboot detected on $(hostname)" >> /var/log/reboot-alert.log
Make it executable:

bash
Copy
Edit
chmod +x /usr/local/bin/reboot-alert.sh
Enable the service:

bash
Copy
Edit
sudo systemctl daemon-reexec
sudo systemctl enable reboot-alert.service
3. Detect Power Failures (Unclean Shutdowns)
Power failures often result in unclean shutdowns, and you can check for that via logs:

bash
Copy
Edit
journalctl -p 0..3 -b -1
To monitor and be alerted about unclean shutdowns, you can use tools like:

Netdata: system monitoring and alerting.

Monit: can monitor uptime and alert on reboots.

Logwatch: generates daily reports from system logs.

🚨 Optional: Get Email Alerts
Install mailutils to send mail:

bash
Copy
Edit
sudo apt install mailutils
Configure your SMTP server in /etc/mail.rc if needed.

🧪 Test It
Reboot your machine and ensure your alert/logging mechanism works:

bash
Copy
Edit
sudo reboot