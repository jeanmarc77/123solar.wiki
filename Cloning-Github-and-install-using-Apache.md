Clone Github but the main branch is considered as work in progress. <br>
Example to clone Github on Apache : <br>
`git clone https://github.com/jeanmarc77/123solar.git`<br>
`sudo mv 123solar /var/www/html/123solar`<br>
`cd /var/www/html/`<br>
`sudo chown -R www-data:www-data 123solar`<br>
`sudo usermod -a -G uucp www-data`<br>
`sudo nano /etc/apache2/sites-enabled/000-default.conf`<br>
<br>
add this to section <VirtualHost *:80><br>
`<Directory /var/www/html>`<br>
`# no authentificication here required`<br>
`</Directory>`<br>
`<Directory /var/www/html/123solar/admin/>`<br>
`# authentificication here required for admin`<br>
`      AuthType Basic`<br>
`      AuthName "Secure area - Authentication required"`<br>
`      AuthUserFile /etc/apache2/.htpasswd`<br>
`      Require valid-user`<br>
`</Directory>`<br>
<br>
browse to //raspbian/123solar and set admin-Account-PW<br>
maybe also neccessary:<br>
`sudo htpasswd -c /var/www/html/123solar/config/.htpasswd admin`<br>