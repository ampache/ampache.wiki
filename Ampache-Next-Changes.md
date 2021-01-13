# Ampache 5 will be a major change

The current Preview of Ampache 5.0.0 has integrated a lot of changes to the PHP structure of the project.

https://github.com/ampache/ampache/releases/tag/5.0.0-pre-release3

While it will function the same way as a user; but the backend has been updated and will require some tweaks to your install.

This is a major rewrite and will break if you aren't aware of the changes.

## PHP >=7.4 || >=8.0 are **required**

By the time we get this out PHP 7.4 support should be readily available for most servers.

## You will need to update the web server document root

The root folder of Ampache is not the web root anymore. The new folder is public and you will need to update your web server config.
```
DocumentRoot /var/www/music
DocumentRoot /var/www/music/public
```

## Don't forget to re-run composer

You will need to make sure you've run composer install again.

```
composer install
```

Composer 1 and 2 are both supported now so it should not matter which version you use.

## scripts and cli commands need to be updated

The /bin folder has combined each script into a single application.

```
/bin/cli
```

All your commands will need to be updated to match the new command structure.

For example the cron service command would change to the following
```
ExecStart=php bin/cron.inc
ExecStart=php bin/cli run:cronProcess
```

All the arguments and options remain the same, just the executable that has changed.

![image](https://user-images.githubusercontent.com/1305249/102287835-fdbb2500-3f86-11eb-8fe4-355e7a096317.png)

## php-cs-fixer is out of the root folder

If you used ./php-cs-fixer it's still there in the vendor folder (/vendor/bin/php-cs-fixer)

## test scripts and commands for checking your code have changed

Anyone who wants to code up a pull for ampache can check their code by executing the test scripts.

```
bash ./resources/scripts/tests/*
```
