# **TITLE: Configuring Apache2 on Ubuntu**

`Apache (apache2)` is a web server that serves HTTP requests from clients 

## **Required Installation Steps:**

**Step1: Update the System, Install Apache and Verify Status2**

sudo apt -y upate 
sudo apt install -y apache2

**Step2: Start and Enable Apache (httpd)**

	sudo systemctl start apache2
![start-apa](../../images/start-apa.png)

	sudo systemctl enable apache2
![enable](../../images/enable-apa.png)

	sudo systemctl status apache2.service
![status](../../images/status1-apa.png)

	sudo systemctl stop apache2.service
![stop](../../images/stop-apa.png)
	sudo systemctl disable apache2.service

	sudo systemctl disable apache2
![disable](../../images/disable-apa.png)


**Testing Apache**

**Terminal: http://localhost**

![Test](../../images/curl-localhost.png)

	open your web browser
**localhost**


## Changing Port 

In Debian-Based-System, apache2 has different folder structure for ports, modules, website configuration files environment variables etc.

`cd /etc/apache2`

`ls -l`

![list](../../images/lis-apache.png)

	sudo nano apache2/ports.conf

	Add port 8080 as a listener


![add-port](../../images/new-port-config.png)

	Port 8080 acts in substitute for the default port 80 and allows developers to run web services e.g. Apache, Node.js etc.


```
Test the Port either in your terminal or on your browser

	Terminal: curl http://localhost:8080

	Error: Failed to connect to localhost on port 8080.
```
![port-error](../../images/port-error.png)


**NOTE:**

	Anytime the apache2 configuration file is changed or edited, you need to restart the apache2.service

	sudo systemctl restart apache2.service

	Terminal: curl http://localhost:8080

![port-works](../../images/port-work.png)



## **VirtualHost**

	cd /etc/apache2

**NOTE:**
 
 	Apache initializes the whole configuration from apache2.conf

![list](../../images/lis-apache.png)


	cd etc/apache2/sites-available/

![ls-site](../../images/site-list-avail.png)

	sudo nano webserver-apache.local.conf

```
<VirtualHost *:80>
	ServerName webserver-apache.local 
	ServerAdmin webmaster@localhost
	DocumentRoot /var/www/html/webserver-apache.local
	ErrorLog /var/log/httpd/webserver-apache.local.error.log
	CustomLog /var/log/httpd/webserver-apache.local.log combined
</VirtualHost>
```
	sudo systemctl restart apache2

![restart](../../images/restatr-apache2.png)

`cd etc/apache/sites-enabled`

```
NOTE:
Sites enabled creates a symlink to the config files in sites-available using:

sudo a2ensite webserver-apache.local
```

![site-enable](../../images/site-enable.png)

	sudo mkdir /var/www/html/webserver-apache.local

### **sudo nano /var/www/html/webserver-apache.local/index.html**

    This is Rubi on Ubuntu
	Awesome 
	Virtual Host works 


**Terminal: http://webserver-apache.local**

**Error**
![Unresolve host](../../images/resolve-error.png)

	The error(6) Could not resolve host (webserver-apache.local) indicates a Domain Name System (DNS) issue where the system is unable to translate the hostname webserver-apache.local into an IP address. 

**Solution:** 

	To resolve this error,

	sudo nano /etc/hosts

	<your ip address> webserver-apache.local

![](../../images/ip-resolved2.png)

**Terminal: http://webserver-apache.local**

![work](../../images/ip-resolved2.png)


## **Managing Apache Configuration File**

	cd /etc/apache2

	ls -l

**cd /etc/apache2/apache.conf**

- [x] This file contains main apache server configuration and initializes the global apache settings

**cd /etc/apache2/envvars**

- [x] Defines variable used by Apache
- [x] Sets the user abd group Apache runs 

**cd /etc/apache2/ports.conf**

- [x] Defines which ports Apache listens on

**cd /etc.apache2/sites-available**

- [x] Stores all website (Virtual Host) configration files
- [x] Each file usually represents one website or application

**cd /etc/apache2/sites-enabled**

- [x] Contains symbolic links to files in sites-available
- [x] Apache only loads sites present here
```
a2ensite example.com
a2dissite example.com
```

**cd /etc/apache2/mods-available**

- [x] Contains available configuration files for Apache modules

**cd /etc/apache2/mods-enabled**

- [x] Contains symbolic links to enabled modules
- [x] Only these modules are active
```
Managed with:
a2enmod rewrite
a2dismod rewrite
```

**cd /etc/apache2/conf-available**

- [x] Contains global configurations not tied to a site or module

**cd /etc/apache2/conf-enabled**

- [x] Conatains symbolic links to conf-available
- [x] Loaded automatically at startup

```
Managed with:
a2enconf
a2disconf
```

**cd /etc/apache2/sites-available/000-default.conf**

- [x] Contains virtual host
- [x] Served when no other site matches the request
- [x] Uses /var/www/html by default 

















