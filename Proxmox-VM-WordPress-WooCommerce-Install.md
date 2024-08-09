OS: ubuntu 24.04 LTS

## Install Tailscale

`curl -fsSL https://tailscale.com/install.sh | sh`

Log in to start using Tailscale by running: `sudo tailscale up`

## Install Apache2
https://ubuntu.com/server/docs/how-to-install-apache2

Site should be up after running `sudo apt install apache2`. Test it using the configured IP address (e.g. http:/10.0.0.126).

Run `sudo tailscale funnel --bg 80` to expose the web server publicly. Access the website using the tailnet domain (e.g. https://<server>.tailc2bda.ts.net).

To disable the proxy, run: `sudo tailscale funnel -https=443 off`

## Install MySQL
https://ubuntu.com/server/docs/install-and-configure-a-mysql-server
```
sudo apt install mysql-server
```

## Create the database and MySQL user for WordPress. 
https://developer.wordpress.org/advanced-administration/before-install/creating-database/
<br />https://medium.com/@alejandro-ao/how-to-create-and-configure-a-mysql-database-for-wordpress-3979bd9ce8b


## Install WordPress
https://ubuntu.com/server/docs/how-to-install-and-configure-wordpress
<br />`sudo apt install wordpress`

## Configure Wordpress
From user home directory, create the wordpress.conf file and write the following lines.
```
sudo touch /etc/apache2/sites-available/wordpress.conf
```
```
sudo nano /etc/apache2/sites-available/wordpress.conf
```

```
Alias /blog /usr/share/wordpress
<Directory /usr/share/wordpress>
    Options FollowSymLinks
    AllowOverride Limit Options FileInfo
    DirectoryIndex index.php
    Order allow,deny
    Allow from all
</Directory>
<Directory /usr/share/wordpress/wp-content>
    Options FollowSymLinks
    Order allow,deny
    Allow from all
</Directory>
```
Disable the default apache2 page.
```
sudo a2dissite 000-default
```
Enable the new Wordpress site. 'wordpress' is the configuration file name.
```
sudo a2ensite wordpress
```
Reload apache2 to apply these changes.
```
sudo systemctl reload apache2.service
```