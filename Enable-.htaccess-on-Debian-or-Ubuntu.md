First enable rewrite using this command:

`sudo a2enmod rewrite`

Then restart apache2:

`sudo service apache2 restart`

Open a global Apache configuration (/etc/apache2/apache2.conf) or site-specific configuration (/etc/apache2/sites-available/mywebsite.conf) with a text editor.

Look for directives. In the section surrounded by <Directory "directory-path"> and , replace "AllowOverride None" with "AllowOverride All". This will enable .htaccess for the whole directory tree in "directory-path".

For example, the following will enable .htaccess for /var/www and all its subdirectories

<Directory /var/www/>

    Options Indexes FollowSymLinks

    AllowOverride All

    Require all granted

***

After modifying the configuration, restart Apache:

`sudo service apache2 restart`

Note: Once .htaccess is enabled, modifying .htaccess content does not require restarting Apache. Any change made in .htaccess will take immediate effect. As a side effect, every HTTP request involves file system access for every .htaccess file in the htaccess-enabled directory tree. Thus enabling .htaccess comes with a performance hit in the web server.
