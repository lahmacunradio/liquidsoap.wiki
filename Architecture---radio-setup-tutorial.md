**Prerequisites**: VPS w/ Ubuntu 18.04 x64, min 1GB RAM, 1vCPU, SSD disk

1. **Install MYSQL server**
* Initial install <br>
`apt-get update`<br>
`apt-get install mysql-server`
* Add new admin user for remote access (see details [here](https://linuxize.com/post/how-to-install-mysql-on-ubuntu-18-04/)) <br>
`GRANT ALL PRIVILEGES ON *.* TO 'administrator'@'localhost' IDENTIFIED BY 'very_strong_password';`

2. **Set up Wordpress**
* Clone repository: `git clone https://github.com/mmmnmnm/lahmacun.git`
* Create new MYSQL database. 
* (Optional) Import data: 
  * Import existing database content (using database user from Step 1). Don't forget to update the home and site URL! See detailed instructions [here](https://github.com/mmmnmnm/lahmacun/wiki/Local-development-environment-(install-instructions)).  
  * Import meda (pictures etc.): ...

