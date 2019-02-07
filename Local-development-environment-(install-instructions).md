**Prerequisite**:
* Install docker
* Install a database, e.g. MySQL (note: make sure use "Legacy Password Authentication", see links below)
* Install a web server (with PHP), e.g., Apache (for Mac [this](https://websitebeaver.com/set-up-localhost-on-macos-high-sierra-apache-mysql-and-php-7-with-sslhttps) or [this](https://coolestguidesontheplanet.com/install-apache-mysql-php-on-macos-mojave-10-14/) link will help)
* Note: you don't need a web server (Apache, NGINX, etc.), it's included in the Docker image (read on)

**Steps**:
* Create a MySQL \<USER\> with some \<PSWD\> (password)
* Create a MySQL \<DB\> (database)
* Grant all privileges for \<USER\> on all tables of \<DB\>
* Build docker image via ```docker build -t "radio-lahmacun" .``` (note: you need to be in directory lahmacun/wp so that the Dockerfile can be found) 
* Import mock DB dump into \<DB\> via ```mysql -u <USER> -p lokallahma < mockup_db.dump``` (note: the dump file can be found in lahmacun/wp)
* In **/lahmacun** start docker image via ```docker run --name lahma-wp --rm -e WORDPRESS_DB_HOST=host.docker.internal:3306 -e WORDPRESS_DB_USER=<USER> -e WORDPRESS_DB_PASSWORD=<PSWD> -e WORDPRESS_DB_NAME=<DB> -p 80:80  --volume $(pwd)/wp/wp-content/themes/maker:/var/www/html/wp-content/themes/maker --volume $(pwd)/wp/wp-content/themes/lahma_maker:/var/www/html/wp-content/themes/lahma_maker --volume $(pwd)/wp/wp-content/uploads:/var/www/html/wp-content/uploads -vv -dt radio-lahmacun``` (note: you need to be in directory lahmacun/wp so that the themes can be set as volumes)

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


