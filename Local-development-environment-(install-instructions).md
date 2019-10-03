**Prerequisite**:
* Install `docker` and `docker-compose`.

**Steps**:
1. Clone Git repository. 
2. Setup `./wp/nginx-conf` (directory and two files in it) and `./wp/.env` as explained [here](https://www.digitalocean.com/community/tutorials/how-to-install-wordpress-with-docker-compose). 
  * If you have access to the Lahmacun servers, you may copy them from server. In this case you need to make the following two steps: 1) replace nginx configuration with non-https version and 2) delete server line in the final nginx configuration. 
3. CD into `.wp` and run `docker-compose up -d`.
4. Open a browser and you'll find Wordpress at `localhost`. Follow the instructions. 
5. Import DB if needed. 
  * Note: for that, you have to ssh into the corresponding container via `docker-compose exec wordpress /bin/sh`. 

TODO: how to copy DB dump into container on Mac (named volumes work differently), ...

You're ready to go!

Visit `127.0.0.1` (Mac) to visit the Wordpress page and `127.0.0.1:8015/wp-admin` to login (use user: `mn` and password: `nm`). 

**Steps of delivering a new version**:
* Export database, e.g., `mysqldump -u bpd -p lokallahma > mockup_db.dump`
* ZIP content of `/wp/uploads` into `uploads.zip`

**Useful commands (for integrators)**: 
* `update wp_options set option_value='http://bla.com' where option_name='home';`
* `update wp_options set option_value='http://bla.com' where option_name='siteurl';`
* `select option_value from wp_options where option_name='home';`
* `select option_value from wp_options where option_name='siteurl';`

**Useful scripts (for integrators)**:
* export.sh: use it to export DB data and uploads and upload it to some place; **open the file to enter user/server specific data**
* import.sh: use it to download DB dump and uploads, import DB, copy uploads and update WP home site; **open the file to enter user/server specific data**
* **Note**: create a local copy of each script (e.g., import_local.sh) with your specific details and make sure that mysql/unzip etc. commands are on your PATH (or add custom paths in the file otherwise). 


