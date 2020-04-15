# Speed up Ampache using cron

A common complaint is that Ampache can be slow! Lets look at making that a things of the past!

We have added new options to the database and some example systemd units/timers into /docs/examples. The concept is simply to preload caches that Ampache queries in the background instead of each time you use them. 

By default Ampache tries to do everything at once but lets do things a bit smarter!

## Process

First up; Make sure you've enabled the memory cache in your config file.
![image](https://user-images.githubusercontent.com/1305249/79297410-65653000-7f21-11ea-98f8-76184a7f14b5.png)

Then enable the cron_cache option in the Admin settings page.
![image](https://user-images.githubusercontent.com/1305249/79296198-18338f00-7f1e-11ea-824a-0a627ab1156f.png)

* Copy or create the unit file and timer using the example below. (Edit to match your web path and web user.)
```
sudo cp /var/www/html/docs/examples/amapche_cron.* /etc/systemd/system/
```
* Enable the service and timer.
```
sudo systemctl unmask ampache_cron.service
sudo systemctl unmask ampache_cron.timer
sudo systemctl enable ampache_cron.timer
sudo systemctl enable ampache_cron.service
```
* Start the service
```
sudo systemctl start ampache_cron.timer
```
* Check the status
```
root@web:~# systemctl status ampache_cron
● ampache_cron.service - ampache_cron
     Loaded: loaded (/etc/systemd/system/ampache_cron.service; enabled; vendor preset: enabled)
     Active: inactive (dead) since Wed 2020-04-15 13:32:19 AEST; 11min ago
TriggeredBy: ● ampache_cron.timer
       Docs: https://github.com/ampache/ampache/wiki/cron
    Process: 129213 ExecStart=/usr/bin/php bin/cron.inc (code=exited, status=0/SUCCESS)
   Main PID: 129213 (code=exited, status=0/SUCCESS)

Apr 15 13:30:01 web systemd[1]: Starting ampache_cron...
Apr 15 13:32:19 web systemd[1]: ampache_cron.service: Succeeded.
Apr 15 13:32:19 web systemd[1]: Finished ampache_cron.
```
* Enjoy!

## Unit File (ampache_cron.service)

This unit file will run channel 7 from the /var/www/html folder.
Set your correct channel (and update the PID file to match)

```[Unit]
Description=ampache_cron
After=network.target remote-fs.target nss-lookup.target
Documentation=https://github.com/ampache/ampache/wiki/cron

[Service] 
PrivateTmp=true 
KillMode=mixed
Type=oneshot
User=www-data
Group=www-data
ExecStart= php bin/cron.inc
WorkingDirectory=/var/www/html
ProtectSystem=yes

[Install] 
WantedBy=multi-user.target

```

## Run the cron on a timer

Now that your cron is running you want it to keep running. The timer below will repeat the cron every 15 minutes.
(for me personally it takes between 20 seconds and 2 minutes)

### Timer file (ampache_cron.timer)

```
[Unit]
Description=start ampache_cron.service

[Timer]
OnCalendar=*:0/15
Unit=ampache_cron.service

[Install]
WantedBy=timer.target
```

To enable the service unmask the service and enable the timer

```
systemctl unmask channel_run.service
systemctl unmask channel_run.timer
systemctl enable channel_run.timer
systemctl start channel_run.timer
```