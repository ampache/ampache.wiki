# Ampache6 is a major change

The develop branch will become Ampache6. There are now major differences between Ampache 5 and 6 that you should consider. (**NOTE** this is work in progress)

## The album table is now per-album instead of per-disk

This change will be transparent to the user in most cases but it is a major structural change to the backend.

Database update 6.0.0 build 5 contains a major structural change to the table.

The update itself can take a long time to process but is required to provide this change.

On my personal server it takes about **5 seconds** per album to process. At a guess most catalogs may have about 500 album disks to update per 100k songs. (obviously mileage may vary but you can expect this update to take at least half an hour right now for those 500 items.)

You can find out how many you have by running this sql command:

```sql
SELECT COUNT(`id`) AS `album_count` FROM `album` WHERE `id` IN (SELECT MIN(`id`) AS `id` FROM `album` WHERE `id` in (SELECT `album` from `song`) GROUP BY `album`.`prefix`, `album`.`name`, `album`.`album_artist`, `album`.`release_type`, `album`.`release_status`, `album`.`mbid`, `album`.`year`, `album`.`original_year`, `album`.`mbid_group` HAVING COUNT(`id`) > 1);
```

This query will tell you how many albums there are to be compacted but does not include the number of disks.
(e.g. one of these albums may have 50 disks)

Please try to avoid any issues with this update by using the php cli updater.

Check for updates with this command

```shell
php bin/cli admin:updateDatabase
```

Execute the update using the -e parameter

```shell
php bin/cli admin:updateDatabase -e
```

## Channels are gone

Channels have been removed. This feature just isn't comparable to using other streaming servers like [Icecast](https://github.com/ampache/ampache/wiki/Ampache-Icecast-and-Liquidsoap).

While updating from git there may be some left over files that are not deleted due to the structural change.

You can manually delete these folders

```shell
rm -rf ./public/channel
```

## Don't forget to re-run composer

You will need to make sure you've run composer install again.

It should run but it's good to manually check.

```shell
composer install
```
