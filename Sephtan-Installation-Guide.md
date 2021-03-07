# Guide to setup Ampache server using APACHE2 or NGINX with PHP7.4-FPM
This my first guide i write for other people, mainly i do such things only for myself in my personal DokuWiki.
As english isn't my first language so be leniant with me when some writings here reads unusual for you.

If anyone finds some parts of this guide misleading or incomprehensible i would suggest to open an new discussion about this guide so i am able to get feedback and do improvements.

## Were i startet from
My personal server experience start around 2009/2010 with an project from the german [magazin ct'](https://www.heise.de/ct/) explaining the setup for an homeserver with xen virtualisation and ipcop as firewall appliance in a virtual host sitting between your homenetwork(green), internet (red) and an eventually existing virtualmachine with an DMZ(orange).

My first server was setup following that guide using an Atom-D525.  
About 01/2014 i updated my setup to an Intel Atom-C2550 from Supermicro with 3 3TB WD Red drives as Raid5 Array for Data-Storage.
Currently i am looking for an update, drives are getting old and the chances they die are increasing.  
The next setup will be with an EPYC-3202 Board again from Supermicro but that future.

# Setting up the Server
This setup is for Debian10 Buster so anyone with an different distribution will have to take into account that there might more or less differences for where configuration files reside or that some packages might be not available.  
I am not going to explain the general installation process for any part needed in this guide.
The intention is only to give an as complete and comrehensive as possible explanation on how to configure the parts needed.

## Apache2