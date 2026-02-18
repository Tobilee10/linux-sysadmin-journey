# TITLE: **Configuring Apache (httpd) on centOS**

`Apache (httpd)` is a web server that serves HTTP requests from clients 

## **Required Installation Steps:**

**Step1: Update the System, Install Apache and Verify Status2**

	sudo dnf -y upate 
	sudo dnf install -y httpd

**Step2: Start and Enable Apache (httpd)**

	sudo systemctl status httpd

![status](../../images/httpd-disabled.png)

sudo systemctl start httpd

![status](../../images/start-disable.png)

sudo systemctl enable httpd

sudo systemctl status httpd.service

![status](../../images/enable-running.png)

sudo systemctl stop httpd.service

sudo systemctl disable httpd.service

sudo systemctl status httpd.service

sudo systemctl reload httpd.service

**Testing Apache (httpd)**

Terminal: **http://localhost**

![web-server](../../images/localhost1.png)



## Changing Port 

sudo nano /etc/httpd/conf/httpd.conf

Use the option command by inputing CTRL F to search for Listen in the text editor

Add port 8080 as a listener

Listen 8080

Port 8080 acts in substitute for the default port 80 and allows developers to run web services e.g. Apache, Node.js etc.

Save and Exit the editor

![port](../../images/new-port-config.png)

Verify The Port either in your terminal or on your browser

Terminal: curl http://localhost:8080

Error: Failed to connect to localhost on port 8080.

![](../../images/port-error.png)

NOTE:
Anytime Apache configuration file is modified, there's need to restart Apache configuration to apply changes.

sudo systemctl restart httpd

![](../../images/port-work.png)




## Virtual Host on CentOS

cd /etc/httpd

Note:  httpd load all the configuration files from conf.d

ls -l

![list](../../images/httpd.png)

cd /etc/httpd/conf.d

hostname


sudo nano centos-webserver.local.conf


# CONTENT cat centos-web-server.local.conf 

<VirtualHost *:80>
	ServerName ip-172-31-29-141.ec2.internal 
	ServerAdmin webmaster@localhost
	DocumentRoot /var/www/html/centos-web-server.local
	ErrorLog /var/log/httpd/centos.local.error.log
	CustomLog /var/log/httpd/centos.local.log combined
</VirtualHost>

sudo mkdir /var/www/html/centos-webserver.local

sudo /var/www/html/centos-webserver.local/index.html

    This is rubi on virtual host

sudo  systemctl restart httpd.service

Terminal: http://localhost

![output](../../images/virtual-host-content2.png)

    The output shows we are reaching the centos localhost, this is not we intended to do. We only want this host to be active whenever centos domain is specified in the URL not localhost. 

NOTE: 

    Whenever we use virtualhost, the first virtualhost will be the default one. As soon as any virtualhost is entering Apache configuration the first one will be loaded. We need to create a default virtualhost.

cp centos-webserver-local.conf 000-default.conf

sudo nano 000-default.conf


<VirtualHost *:80>
	ServerName localhost 
	ServerAdmin webmaster@localhost
	DocumentRoot /var/www/htmllocalhost
	ErrorLog /var/log/httpd/error.log
	CustomLog /var/log/httpd/access.log combined
</VirtualHost>

![output](../../images/copy-VH-content.png)

sudo mkdir /var/www/html/localhost

Terminal: curl http://localhost

Terminal: curl http://ip-172-31-29-141.ec2.internal 

![output](../../images/VH-final-works.png)