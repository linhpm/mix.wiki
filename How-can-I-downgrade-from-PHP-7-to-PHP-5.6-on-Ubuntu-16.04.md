From php5.6 to php7.0:

* Apache:

sudo a2dismod php5.6 ; sudo a2enmod php7.0 ; sudo service apache2 restart
* CLI:

sudo update-alternatives --set php /usr/bin/php7.0
* Reference 
https://askubuntu.com/questions/761713/how-can-i-downgrade-from-php-7-to-php-5-6-on-ubuntu-16-04 