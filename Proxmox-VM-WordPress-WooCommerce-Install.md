OS: ubuntu 24.04 LTS

## Install Tailscale

`curl -fsSL https://tailscale.com/install.sh | sh`

Log in to start using Tailscale by running: `sudo tailscale up`

## Install Apache2
https://ubuntu.com/server/docs/how-to-install-apache2

Site should be up after running `sudo apt install apache2`. Test it using the configured IP address (e.g. http:/10.0.0.126).

Run `sudo tailscale funnel --bg 80` to expose the web server publicly. Access the website using the tailnet domain (e.g. https://<server>.tailc2bda.ts.net).

To disable the proxy, run: `sudo tailscale funnel -https=443 off`

## Install WordPress
https://ubuntu.com/server/docs/how-to-install-and-configure-wordpress
`sudo apt install wordpress`
## Configure Wordpress
From user home directory, create the wordpress.conf file and write the following lines.
<br />`sudo touch /etc/apache2/sites-available/wordpress.conf`
<br />`sudo nano /etc/apache2/sites-available/wordpress.conf`

