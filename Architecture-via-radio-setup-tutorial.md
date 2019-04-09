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

