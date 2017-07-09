To Enable .htaccess on CentOS or Fedora Open a global Apache configuration file with a text editor.

`sudo vi /etc/httpd/conf/httpd.conf`

* Look for directives.
* Each section enclosed by and defines web server settings for a particular document root directory and all its subdirectories.
* Within the section, replace "**AllowOverride None**" with "**AllowOverride All**". This will activate .htaccess for the corresponding directory tree.

![Example](https://c2.staticflickr.com/2/1514/26352451021_0681eee888_c.jpg)

After modifying the configuration, restart Apache. On CentOS 7 or later:

`sudo systemctl restart httpd`

On CentOS 6 or earlier:

`sudo service restart httpd`

Note: Once .htaccess is enabled, modifying .htaccess content does not require restarting Apache. Any change made in .htaccess will take immediate effect. As a side effect, every HTTP request involves file system access for every .htaccess file in the htaccess-enabled directory tree. Thus enabling .htaccess comes with a performance hit in the web server.