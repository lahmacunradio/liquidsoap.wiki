**Prerequisites**: VPS w/ Ubuntu 18.04 x64, min 1GB RAM, 1vCPU, SSD disk

1. **Install MYSQL server**
* Initial install <br>
`apt-get update`<br>
`apt-get install mysql-server`
* Add new admin user for remote access via (see details [here](https://linuxize.com/post/how-to-install-mysql-on-ubuntu-18-04/)) <br>
`GRANT ALL PRIVILEGES ON *.* TO 'administrator'@'CONNECTING_SERVER_IP' IDENTIFIED BY 'very_strong_password';`
  * Note: CONNECTING_SERVER_IP is the name of your Wordpress docker container's IP. You can se it to localhost to find out the IP address out upon the first unsuccessful DB connection in Step 2. Alternatively, you can set it to any address (via placeholder % I guess), which is not very secure so don't do it. 
* Comment out `bind-address = 127.0.0.1` in the SQL's servers configuration. Alternatively, you can set it to the VPS's IP but I didn't try it.  

2. **Set up Wordpress**
* Clone repository: `git clone https://github.com/mmmnmnm/lahmacun.git`
* Create new MYSQL database. 
* (Optional) Import data: 
  * Import existing database content (using database user from Step 1). Don't forget to update the home and site URL! See detailed instructions [here](https://github.com/mmmnmnm/lahmacun/wiki/Local-development-environment-(install-instructions)).  
  * Import data (uploads etc.): copy data from the source Wordpress installation (e.g., /wp-content/uploads) to the target Worpress installation. 
* Test Wordpress connectivity with database via: `docker run --name lahma-wp --rm -e WORDPRESS_DB_HOST=host.docker.internal:3306 -e WORDPRESS_DB_USER=<USER> -e WORDPRESS_DB_PASSWORD=<PSWD> -e WORDPRESS_DB_NAME=<DB> -p 80:80 --volume $(pwd)/wp/wp-content/themes/maker:/var/www/html/wp-content/themes/maker --volume $(pwd)/wp/wp-content/themes/lahma_maker:/var/www/html/wp-content/themes/lahma_maker --volume $(pwd)/wp/wp-content/uploads:/var/www/html/wp-content/uploads -vv radio-lahmacun`

Before the following two steps, make sure your domain (www.example.com) points to the IP address of your server. 

3. **Set HTTPS for Wordpress**
* Make sure that the Wordpress container is stopped. If not, use `docker stop lahma-wp`.
* Install Nginx web server and start it. 
* Install Let's Encrypt and create certificate (see tutorial [here](https://www.digitalocean.com/community/tutorials/how-to-secure-nginx-with-let-s-encrypt-on-ubuntu-18-04)). Use the redirect option. 
* Replace nginx config with proxy version (contact us for it). Restart Nginx. 
* Start Wordpress container (see above) with following port mapping according to the proxy config. 
* Change home and site URL address from http to https in Wordpress setting. 

Before you go on, [install](https://www.azuracast.com/install.html) Azuracast. 

4. **Set HTTPS for Azuracast**
* Stop Nginx and the Wordpress container.
* Make sure Azuracast is using the standard port setting (80 for http and 443 for https). See how to change ports [here](https://github.com/AzuraCast/AzuraCast/blob/master/SUPPORT.md).
* Set HTTPS for Azuracast using the command [here](https://www.azuracast.com/docker_sh.html#available-commands).
* Change (back) the custom ports.

READY!    
 