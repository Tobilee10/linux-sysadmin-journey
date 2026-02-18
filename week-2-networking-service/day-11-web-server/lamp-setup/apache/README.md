



















## **Managing Apache Configuration File**

cd /etc/apache2

ls -l

cd /etc/apache2/apache.conf

- [x] This file contains main apache server configuration and initializes the global apache settings

cd /etc/apache2/envvars

- [x] Defines variable used by Apache
- [x] Sets the user abd group Apache runs 

cd /etc/apache2/ports.conf

- [x] Defines which ports Apache listens on

cd /etc.apache2/sites-available

- [x] Stores all website (Virtual Host) configration files
- [x] Each file usually represents one website or application

cd /etc/apache2/sites-enabled

- [x] Contains symbolic links to files in sites-available
- [x] Apache only loads sites present here

a2ensite example.com
a2dissite example.com


cd /etc/apache2/mods-available

- [x] Contains available configuration files for Apache modules

cd /etc/apache2/mods-enabled

- [x] Contains symbolic links to enabled modules
- [x] Only these modules are active

managed with:
a2enmod rewrite
a2dismod rewrite

cd /etc/apache2/conf-available

- [x] Contains global configurations not tied to a site or module

cd /etc/apache2/conf-enabled

- [x] Conatains symbolic links to conf-available
- [x] Loaded automatically at startup

managed with

a2enconf
a2disconf

cd /etc/apache2/sites-available/000-default.conf

- [x] Contains virtual host
- [x] Served when no other site matches the request
- [x] Uses /var/www/html by default 