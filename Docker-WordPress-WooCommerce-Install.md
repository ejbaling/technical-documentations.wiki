## Note: This is not working on Proxmox VM

https://nimiq.github.io/tutorials/wordpress-woocommerce-installation

https://dev.to/daniloab/how-to-run-wordpress-woocommerce-locally-with-docker-42cd

### 1. Create a ~/wordpress folder in your home directory and follow the guide.

### 2. Storage location: Create a folder in you home directory to store the custom WordPress data:
`mkdir -p ~/wordpress/data ~/wordpress/database`

### 3. Docker compose: Create a docker-compose.yaml file in ~/wordpress (or [download it](https://nimiq.github.io/tutorials/resources/docker-compose.yaml)) with the following content. This will instruct Docker to setup a MySQL database and install WordPress but store all the data in the folder created before. The file below runs your shop on port 8080 which is good for testing. Once every is set up, change 8080:80 to 80:80.

docker-compose.yaml (creadentials are saved in Bitwarden)

```
version: '3.6'

services:
    db:
        image: mysql:5.7
        volumes:
            - ~/wordpress/database:/var/lib/mysql
        restart: always
        environment:
            MYSQL_ROOT_PASSWORD: mypassword
            MYSQL_DATABASE: wordpress
            MYSQL_USER: wordpress
            MYSQL_PASSWORD: wordpress

    wordpress:
        image: wordpress:latest
        depends_on:
            - db
        ports:
            - 8080:80 # change to 80:80 when the shop is ready to go live
        restart: always
        environment:
            WORDPRESS_DB_HOST: db:3306
            WORDPRESS_DB_NAME: wordpress
            WORDPRESS_DB_USER: wordpress
            WORDPRESS_DB_PASSWORD: wordpress
        volumes:
            - ~/wordpress/data:/var/www/html/wp-content
```
### 4. Adjust permissions: To be able to install a plugin, make sure
* The data folder belongs to the www-data user so that the web server can access all files with `sudo chown -R www-data:www-data ~/wordpress/data/`
* The ~/wordpress folder and all its subfolders are writable for the group with `chmod -R g+w ~/wordpress`.

### 5. Start and stop: Open a terminal, go to ~/wordpress and run your docker with up and stop it with down.
```
docker-compose up     # start docker with logs printed to stdout
docker-compose up -d  # start detached (daemon) to run in the background
docker-compose down   # shutdown detached docker instances
```