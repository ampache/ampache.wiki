# Help Me Use MySQL

MySQL8 support currently requires a bit of manual configuration outside of Ampache to install.

The newer versions default to caching-sha2-password as the default authentication plugin rather than mysql_native_password. [MySQL 8.0 Reference Manual](https://dev.mysql.com/doc/refman/8.0/en/upgrading-from-previous-series.html#upgrade-caching-sha2-password)

For now it is recommended that you use the old default of mysql_native_password

