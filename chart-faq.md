# Charts and Graphs in Ampache

Ampache uses a GPLv3 library for generating graphs [szymach/c-pchart](https://github.com/szymach/c-pchart)

Due to some issues around the [license](http://www.pchart.net/license) for the original library [ampache/issues/1515](https://github.com/ampache/ampache/issues/1515)

It has been decided to produce a separate composer file to allow users the option of installing the package while not affecting the default install.

## Installing non-free packages in Ampache

If the graphs and charts are important to you you can do the following.

Instead of running composer from the root directory; cd to the lib folder and run composer install
```bash
  cd /var/www/html/ampache/lib
  sudo -u www-data composer install
```