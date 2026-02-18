# TITLE: **Configuring Apache2 on Ubuntu**

`Apache (apache2)` is a web server that serves HTTP requests from clients 

## **Required Installation Steps:**

**Step1: Update the System, Install Apache and Verify Status2**

sudo apt -y upate 
sudo apt install -y apache2

**Step2: Start and Enable Apache (httpd)**

sudo systemctl start apache2

sudo systemctl enable apache2

sudo systemctl status apache2.service

sudo systemctl stop apache2.service

sudo systemctl disable apache2.service

sudo systemctl status apache2

sudo systemctl reload apache2

**Testing Apache**

Terminal: http://localhost

![]()

open your web browser
localhost


## Changing Port 

In Debian-Based-System, apache2 has different folder structure for ports, modules, website configuration files environment variables etc.

cd /etc/apache2

sudo nano apache2/ports.conf

Add port 8080 as a listener

Listen 8080

Port 8080 acts in substitute for the default port 80 and allows developers to run web services e.g. Apache, Node.js etc.

Save and Exit the editor

Test The Port either in your terminal or on your browser

Terminal: curl http://localhost:8080
Error: Failed to connect to localhost on port 8080.

NOTE: 
Anytime the apache2 configuration file is changed or edited, you need to restart the apache2.service

sudo systemctl restart apache2.service

Terminal: curl http://localhost:8080



## VirtualHost

cd /etc/apache2

NOTE: Apache initializes the whole configuration from apache2.conf

![list]()


cd etc/apache2/sites-available/
![ls-site]()

sudo nano webserver-apache.local.conf

<VirtualHost *:80>
	ServerName webserver-apache.local 
	ServerAdmin webmaster@localhost
	DocumentRoot /var/www/html/webserver-apache.local
	ErrorLog /var/log/httpd/webserver-apache.local.error.log
	CustomLog /var/log/httpd/webserver-apache.local.log combined
</VirtualHost>
sudo systemctl restart apache2

cd etc/apache/sites-enabled

create  symlink to the config files in sites-available using:

sudo a2ensite webserver-apache.local
![site-enable]()

sudo mkdir /var/www/html/webserver-apache.local

sudo nano /var/www/html/webserver-apache.local/index.html

    This is Rubi on Ubuntu
	Awesome 
	Virtual Host works


sudo  systemctl restart apache2.service

![]()

Terminal: http://webserver-apache.local

Error 

![Unresolve host]()

The error(6) Could not resolve host: webserver-apache.local indicates a Domain Name System (DNS) issue where the system is unable to translate the hostname webserver-apache.local into an IP address. 

Solution: 
To resolve this error,

sudo nano /etc/hosts

	<your ip address> webserver-apache.local

Terminal: http://webserver-apache.local

![work]()




















