# Server Requirements

1. UNIX/Linux host
1. PHP 5.2+
1. Apache - See below for modules used

* No MySQL, No Database needed
* Windows hosting has been tested successfully, with minor limitations.
* Nginx working (tested on Debian Lenny and Squeeze) with minor tweaks.
* Run on [PHP Built-in web server](https://www.php.net/manual/en/features.commandline.webserver.php) for developing and testing purposes with no support of **Pretty URLs**.

# Apache & PHP: Required Modules

## Required Modules

**[SimpleXML](http://www.php.net/manual/en/book.simplexml.php)** is used by **GetSimple Extended CMS** for efficient XML document manipulation. The extension is enabled by default in most distros. To be sure *for local development*, open a terminal and list all PHP modules by typing:

```bash
php -m
```
  
*For remote servers*, upload a file phpinfo.php with the following contents:

```php
<?php phpinfo(INFO_MODULES); ?>
```

..navigate to it in the browser, and search for **SimpleXML**.

If **SimpleXML** is not in the list, you need to [install it](http://www.php.net/manual/en/simplexml.installation.php).

## Important but not Absolutely Required Modules

* [Apache mod_rewrite](http://httpd.apache.org/docs/current/mod/mod_rewrite.html) - This is only needed if you want to use **Pretty URLs** (set within the administration panel's "Settings" page). aka **rewrite_module**.
* [ZipArchive](http://www.php.net/manual/en/zip.installation.php) - For making zip backups of your website. If you do not have this installed, **GetSimple Extended CMS** will try to use the [zlib library](http://php.net/manual/en/book.zlib.php) to create .tar.gz files instead of .zip.
* [Curl](http://www.php.net/manual/en/curl.setup.php) - Curl is needed to connect to our API to check for **GetSimple Extended CMS** updates. 
* [GD Library](http://www.php.net/manual/en/image.installation.php) - This module is needed in order to create thumbnails on uploaded images.
