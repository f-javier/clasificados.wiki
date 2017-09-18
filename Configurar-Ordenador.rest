### VirtualHost de Apache

 <VirtualHost *:80>

 ServerName clasificados.localhost

 ServerAdmin root@localhost

 DocumentRoot /home/tww/dev/clasificados/web
 
 <Directory /home/tww/dev/clasificados/web/>

 Options Indexes FollowSymLinks

 AllowOverride All

 Require all granted

 </Directory>

 </VirtualHost>

### /etc/hosts

 127.0.0.1     clasificados.localhost
