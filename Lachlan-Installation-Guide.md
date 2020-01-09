# Set it up like the dev

You know what? Ampache is great because it's got so many options and paths to happiness. But sometimes you want someone to tell you how to do things.

## Versions

This is what I use to host my personal Ampache servers. My first Ampache server was created in about 2008/9 and I spend a lot of time tweaking things so maybe this will be helpful for those looking into hosting for the first time.

### General software versions

At a very base level this is what you want to use if you want to host my way. Changing to PHP-FPM in Apache has given me a big speed boost so it's highly recommended! (That's the only advantage I see NGINX having over Apache)

* Servers OS: Debian Stable (https://www.debian.org)
* Web Server: Apache2
* PHP Version: 7.4-fpm (https://deb.sury.org/)
* DB Host: Mariadb 10.3

## Host Configuration

Be aware that my web server is doing A LOT more than just running an Ampache site. This config runs 3 Ampache servers as well as my personal sites.

* Web Server
  * cpu
    * product: AMD A8-7650K Radeon R7, 10 Compute Cores 4C+6G
    * vendor: Advanced Micro Devices [AMD]
    * capacity: 3300MHz
    * width: 64 bits
    * configuration: cores=4 enabledcores=4 threads=4
  * memory
    * description: System Memory
    * size: 16GiB

* DB Server
  * cpu
    * product: Intel(R) Core(TM) i5-4670 CPU @ 3.40GHz
    * vendor: Intel Corp.
    * capacity: 3800MHz
    * width: 64 bits
    * configuration: cores=4 enabledcores=4 threads=4
  * memory
    * description: System Memory
    * size: 8GiB

## Configuration files

To be added.