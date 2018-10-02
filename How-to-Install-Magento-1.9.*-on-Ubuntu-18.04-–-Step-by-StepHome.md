# **Prerequisites**

Following procedure installs the following software and runs you through the steps to configure them for Magento.

* Apache2 v2.4.7 (Ubuntu)
* PHP v5.5.9-1ubuntu4.5
* MySQL v5.5.40-0ubuntu0.14.04.1 (Ubuntu)
* Magento 1.9.1.0 Community Edition

## **[Install Apache2]**

Skip this step if you have prepared your Linux with LAMP.

sudo apt-get update
sudo apt-get install apache2 -y

## **{Install PHP5 with modules]**

sudo apt-get install php7.1 php7.1-curl php7.1-gd php7.1-mcrypt php7.1-mysql php7.1-json -y

At this point, PHP is installed, it is a good time to update PHP configuration for Apache.  By default, memory usage limit of php is set to 128M, I left it to default because I won’t be using this Magento install for anything other than experimentation. If you intend to use this for heavy php churning extensions or large dataset renders, increase it to a reasonable amount – look for “memory_limit” entry in /etc/php7.1/apache2/php.ini, and change the value to desired value, say 256M.

“php7.1-mcrypt” may need to be enabled, verify if  /etc/php7.1/mods–available/mcrypt.ini is present.  If not, do “sudo ln –s /etc/php7.1/conf.d/mcrypt.ini /etc/php7.1/mods–available/mcrypt.ini“.

Now, enable mcrypt extension:

sudo php7.1enmod mcrypt
sudo service apache2 reload



