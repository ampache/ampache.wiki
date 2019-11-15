# MySQL FAQ

## Help Me Use MySQL8 with Ampache

MySQL8 support currently requires a bit of manual configuration outside of Ampache to install.

The newer versions default to caching-sha2-password as the default authentication plugin rather than mysql_native_password. [MySQL 8.0 Reference Manual](https://dev.mysql.com/doc/refman/8.0/en/upgrading-from-previous-series.html#upgrade-caching-sha2-password)

For now it is recommended that you use the old default of mysql_native_password.

Update your mysql ini file
```
[mysqld]
default_authentication_plugin=mysql_native_password
```

And then update your root user.
```
ALTER USER 'root'@'localhost'
  IDENTIFIED WITH mysql_native_password
  BY 'password';
```

After you install Ampache and create a database user for the site, you can reset root to an SHA2 password.

## Why do I need to do this?

Until MariaDB resolves issue [CONJS-77](https://jira.mariadb.org/browse/CONJS-77) it doesn't support the sha2 auth plugin. For now it's better to support the authentication plugin that all MySQL projects support rather than a single provider.