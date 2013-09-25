0. Install Apache2

1. Install the IIPImage server package

`sudo apt-get install iipimage-server`

2. Activate Fast CGI module

`sudo apt-get install libapache2-mod-fastcgi`

`sudo a2enmod fastcgi`

`sudo service apache2 restart`

3. Access the server

`http://localhost/iipsrv/iipsrv.fcgi`
