<VirtualHost *:80>
    DocumentRoot "/var/www/vhosts/aquino.com/html"
    ServerName aquino.com
    ServerAlias www.aquino.com

    <Directory /var/www/vhosts/aquino.com/html>
        AllowOverride All
        Options Indexes FollowSymLinks
        Require all granted
    </Directory>
</VirtualHost>
