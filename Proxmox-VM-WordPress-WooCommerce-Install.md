OS: ubuntu 24.04 LTS

## Install Tailscale

`curl -fsSL https://tailscale.com/install.sh | sh`

Log in to start using Tailscale by running: `sudo tailscale up`

## Install Apache2
https://ubuntu.com/server/docs/how-to-install-apache2

Site should be up after running `sudo apt install apache2`. Test it using the configured IP address (e.g. http:/10.0.0.126).

Run `sudo tailscale funnel --bg 80` to expose the web server publicly. Access the website using the tailnet domain (e.g. https://<server>.tailc2bda.ts.net).

To disable the proxy, run: `sudo tailscale funnel -https=443 off`

## Install Dependencies
`
sudo apt update
`
<br />`sudo apt install apache2 ghostscript libapache2-mod-php mysql-server php php-bcmath php-curl php-imagick php-intl php-json php-mbstring php-mysql php-xml php-zip`

## Install WordPress
https://ubuntu.com/server/docs/how-to-install-and-configure-wordpress
<br />https://ubuntu.com/tutorials/install-and-configure-wordpress#4-configure-apache-for-wordpress