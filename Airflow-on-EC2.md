
# Ubuntu 20.04

Launch an EC2 instance with Ubuntu 20.04. SSH into the EC2 instance and install Airflow.

~~~~
sudo apt update
sudo apt install python3-pip
pip3 install 'apache-airflow==2.2.2' \
 --constraint "https://raw.githubusercontent.com/apache/airflow/constraints-2.2.2/constraints-3.7.txt"
export PATH=$PATH:~/.local/bin
airflow standalone
~~~~

The default username is **admin** and the automatically created password is shown on screen. By default Airflow listens on port 8080. We will use Apache2 to forward traffic to port 80 to port 8080. This allows you to access the web UI easily.

~~~~
sudo apt install apache2
~~~~

Overwrite **etc/apache2/sites-available/000-default.conf** with the following content:

~~~~
<VirtualHost *:80>
  ProxyPreserveHost On
  ProxyRequests Off
  ServerName www.example.com
  ServerAlias example.com
  ProxyPass / http://localhost:8080/
  ProxyPassReverse / http://localhost:8080/
</VirtualHost>
~~~~

Add the necessary Apache module and restart Apache:

~~~~
sudo a2enmod proxy && sudo a2enmod proxy_http 
sudo service apache2 restart
~~~~

At this point you should be able to access the Airflow web UI by http://ip-address-of-ec2-instance/.