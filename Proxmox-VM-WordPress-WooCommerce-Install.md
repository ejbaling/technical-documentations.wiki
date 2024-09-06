OS: ubuntu 24.04 LTS

## Install Tailscale

`curl -fsSL https://tailscale.com/install.sh | sh`

Log in to start using Tailscale by running: `sudo tailscale up`

## Install Apache2
https://ubuntu.com/server/docs/how-to-install-apache2

Site should be up after running `sudo apt install apache2`. Test it using the configured IP address (e.g. http:/10.0.0.126).

Run `sudo tailscale funnel --bg 80` to expose the web server publicly. Access the website using the tailnet domain (e.g. `https://myserver.tailc2bda.ts.net`).The server can be a virtual machine running on Proxmox.

To disable the proxy, run: `sudo tailscale funnel -https=443 off`

## Install MySQL and check the status.
https://ubuntu.com/server/docs/install-and-configure-a-mysql-server
```
sudo apt install mysql-server
sudo service mysql status
```

## Create the database and MySQL user for WordPress. 
https://developer.wordpress.org/advanced-administration/before-install/creating-database/
<br />https://medium.com/@alejandro-ao/how-to-create-and-configure-a-mysql-database-for-wordpress-3979bd9ce8b

MySQL root password is unknown after the installation. To create a user for WordPress, login as the system root user.
This will not prompt for a password.
```
sudo mysql -u root
```
Create the database and the user granting all privileges for that database.
```
mysql> CREATE DATABASE wordpress;
mysql> CREATE USER "wordpress"@"localhost" IDENTIFIED BY "newpassword";
mysql> GRANT ALL PRIVILEGES ON wordpress.* TO "wordpress"@"localhost";
mysql> FLUSH PRIVILEGES;
```

Allow remote access using DBeaver Community
```
mysql> CREATE USER "wordpress"@"%" IDENTIFIED BY "newpassword";
mysql> GRANT ALL PRIVILEGES ON wordpress.* TO "wordpress"@"%";
mysql> FLUSH PRIVILEGES;
```

Update /etc/mysql/mysql.conf.d/mysqld.cnf
```
#bind-address            = 127.0.0.1
bind-address            = 127.0.0.1
```

Restart MySQL
```
sudo systemctl restart mysql
```

## Access MySQL using DBeaver Community
* https://stackoverflow.com/questions/15663001/remote-connections-mysql-ubuntu
* https://stackoverflow.com/questions/1559955/host-xxx-xx-xxx-xxx-is-not-allowed-to-connect-to-this-mysql-server
* https://stackoverflow.com/questions/50379839/connection-java-mysql-public-key-retrieval-is-not-allowed

## Install Dependencies
```
sudo apt install php php-mysql
```

## Install WordPress
https://ubuntu.com/server/docs/how-to-install-and-configure-wordpress
```
sudo apt install wordpress
```

## Configure Wordpress
From user home directory, create the wordpress.conf file and write the following lines.
```
sudo touch /etc/apache2/sites-available/wordpress.conf
```
```
sudo nano /etc/apache2/sites-available/wordpress.conf
```

```
#Alias /blog /usr/share/wordpress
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
Create the configuration file and add the MySQL DB credentials.
```
sudo touch /etc/wordpress/config-redwoodiloilo.tailc2bda.ts.net.php
```
Write following lines.
```
<?php
define('DB_NAME', 'wordpress');
define('DB_USER', 'wordpress');
define('DB_PASSWORD', 'yourpasswordhere');
define('DB_HOST', 'localhost');
define('WP_CONTENT_DIR', '/usr/share/wordpress/wp-content');
?>
```

Update folder (/usr/share/wordpress) ownership to www-data.
```
sudo chown -R www-data:www-data PATH_TO_YOUR_WORDPRESS_FOLDER
```

Open `https://myserver.tailc2bda.ts.net`, this will open the page that will let you enter details for
your WordPress site including the admin username and password.

To enable update to the latest version, edit /usr/share/wordpress/wp-config.php set WP_AUTO_UPDATE_CORE to true.
```
define( 'WP_AUTO_UPDATE_CORE', true);
```

If you cannot update to the latest version then you can manually update it. This only applies if you have a fresh install of
everything. Manual update involves replacing all folders and files in /usr/shared/wordpress folder that can cause issues when
new functionalities cannot access objects in you MySQL database.

Delete existing `wordpress` database

`sudo mysql -u root`
```
mysql>DROP DATABASE wordpress;
mysql>CREATE DATABASE wordpress;
```
Grant all privileges to the user created previously on that database
```
mysql> GRANT ALL PRIVILEGES ON wordpress.* TO "wordpress"@"localhost";
mysql> FLUSH PRIVILEGES;
```

Update the password if you forgot it.
```
mysql>ALTER USER "wordpress"@"localhost" IDENTIFIED BY "newpassword";
mysql>FLUSH PRIVILEGES;
```

Download the latest WordPress version.
```
cd /tmp && wget https://wordpress.org/latest.tar.gz
```

Uncompress the tarball, this will create the `wordpress` directory.
```
tar -xvf latest.tar.gz
```

Delete the existing /usr/share/wordpress folder and copy the new folder to /usr/share/
```
sudo rm -rf /usr/share/wordpress
sudo cp -R wordpress /usr/share/
sudo mkdir /usr/share/wordpress/wp-content/uploads
```

Change the ownership of /usr/share/wordpress to www-data
```
sudo chown -R www-data:www-data /usr/share/wordpress
```

Change the folder's permissions.
```
sudo chmod -R 755 /usr/share/wordpress
```

Restart apache2
```
sudo systemctl reload apache2.service
```

Open `http://myserver.tailc2bda.ts.net` (use http not https at this stage), this will open the WordPress install page that will let you enter details for
your WordPress site including the admin username and password.

If you use https then the site will look as broken because we access the site using https while the WordPress Theme use http.
The following section will fix this.

If you cannot login because of the error - cookies is not enabled in your browser then restart your host or virtual machine.

After the installation process, edit /usr/share/wordpress/wp-config.php and add the following lines before `require_once(ABSPATH . 'wp-settings.php');`.
This wil fix the broken css issue when you use https to open your WordPress site.
```
if (isset($_SERVER['HTTP_X_FORWARDED_PROTO']) && $_SERVER['HTTP_X_FORWARDED_PROTO'] == 'https')
    $_SERVER['HTTPS'] = 'on';
```

Enable auto updates by adding the following line in /usr/share/wordpress/wp-config.php.
```
define( 'WP_AUTO_UPDATE_CORE', true);
```

Reload apache2 to apply these changes.
```
sudo systemctl reload apache2.service
```