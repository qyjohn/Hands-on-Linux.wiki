## Summary

In this tutorial. we demonstrate how to achieve tab synchronization with service worker.

## Install Apache2 and PHP

Launch an EC2 instance for this tutorial. Open port 22 for SSH access and port 80 for HTTP access. SSH into the EC2 instance and install Apache2 and PHP.

If you are using Amazon Linux 2, do the following:

~~~~
# Update 
sudo yum update -y

# Install Apache2
sudo yum install -y httpd

# Check which version of PHP is available
sudo amazon-linux-extras | grep php

# Install PHP 8.1
sudo amazon-linux-extras enable php8.1
sudo yum clean metadata
sudo yum install php php-common

# Set Permissions 
sudo usermod -a -G apache ec2-user
sudo chown -R ec2-user:apache /var/www
sudo chmod 2775 /var/www
find /var/www -type d -exec sudo chmod 2775 {} \;

# Start Apache2
sudo service httpd start
~~~~

If you are using Ubuntu 22.04, do the following:

~~~~
# Install Apache2 and PHP
sudo apt update
sudo apt install apache2 php

# Set Permissions 
sudo usermod -a -G www-data ubuntu
sudo chown -R ubuntu:www-data /var/www
sudo chmod 2775 /var/www
find /var/www -type d -exec sudo chmod 2775 {} \;

# Start Apache2
sudo service apache2 start
~~~~

To verify Apache2 and PHP have been successfully installed and configured, create a new file _/var/www/html/index.php_ with the following content:

~~~~
<?php
    phpinfo();
?>
~~~~

At this point, you should be able to access your web server via http://Public-IP-Address/index.php.
 
## Web Application

In this demo, we create a simple web application periodically retrieves a value from the web server and show the updated value in the browser.



~~~~
<?php
    $data = random_int(1, 1000000);
    echo $data;
?>
~~~~



