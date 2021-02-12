# Ampache 5 will be a major change

The current Preview of Ampache 5.0.0 has integrated a lot of changes to the PHP structure of the project.

![image](https://user-images.githubusercontent.com/1305249/107591637-d024ec00-6c56-11eb-8e2f-d3ba42169e7a.png)

While it will function the same way as a user; the backend has been updated and will require some tweaks to your install.

This is a major rewrite and will break if you aren't aware of the changes.

There is a rolling pre-release package available [here](
https://github.com/ampache/ampache/releases/tag/5.0.0-pre-release)

## PHP >=7.4 || >=8.0 are **required**

By the time we get this out PHP 7.4 support should be readily available for most servers.

If you don't have access to php7.4 you should look at upgrading your server now.

As well as php 7.4 Ampache 5.0.0 will also require **php-intl** module/dll to be enabled.

If you are unable to upgrade check out one of the options below in "Options for develop users who don't have php7.4 or don't want to change"

## You will need to update the web server document root

The root folder of Ampache is not the web root anymore. The new folder is **public** and you will need to update your web server config.

```apache2
DocumentRoot /var/www/ampache
DocumentRoot /var/www/ampache/public
```
If you're using Apache2 make sure you copy the htaccess files as well

```
cp /var/www/ampache/public/rest/.htaccess.dist /var/www/ampache/public/rest/.htaccess
cp /var/www/ampache/public/play/.htaccess.dist /var/www/ampache/public/play/.htaccess
cp /var/www/ampache/public/channel/.htaccess.dist /var/www/ampache/public/channel/.htaccess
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
bin/cli
```

All your commands will need to be updated to match the new command structure.

For example the cron.service command has changed to the following
```
ExecStart=php bin/cron.inc
ExecStart=php bin/cli run:cronProcess
```

Arguments and options remain the same (with some minor exceptions)

If you struggle there will be further documentation created to migrate your commands and cli has a --help switch for all commands.

![image](https://user-images.githubusercontent.com/1305249/102287835-fdbb2500-3f86-11eb-8fe4-355e7a096317.png)

## php-cs-fixer is out of the root folder

If you used ./php-cs-fixer from root it's still there in the vendor folder (/vendor/bin/php-cs-fixer)

## test scripts and commands for checking your code have changed

Anyone who wants to code up a pull for ampache can check their code by executing the test scripts.

```bash
bash ./resources/scripts/tests/*
```

## Options for develop users who don't have php7.4 or don't want to change

### Downgrade to stable

The only major (for now) incompatibility between develop and stable is the custom_datetime.

The setting is found in the admin tab
`Admin => Server Config => Interface => Custom datetime`

As an example "Y/m/d H:i" will convert to "2020/04/14 10:42"
Check the [date function](https://www.php.net/manual/en/function.date.php) in the PHP manual for help making your desired string. 

### Stay on develop and wait

If you're satisfied that when this change occurs that you'll be okay to stay on the develop branch you can hide the warning message by updating your config with:

```
hide_ampache_messages = "true"
```

When the change occurs you'll be greeted by a warning page directing you back here
![image](https://user-images.githubusercontent.com/1305249/107585117-5d614400-6c49-11eb-9c07-3e96f3b2897e.png)

### Stay on the old develop branch until you can decide what to do

If you want to stay on the develop branch you can check out the current (legacy) develop branch to maintain the status quo while you work out where you would like to go.

Reset any changes

```
git reset --hard origin/develop
```

checkout legacy-develop

```
git checkout legacy-develop
```