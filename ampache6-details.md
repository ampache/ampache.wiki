# Ampache6

The develop branch is now Ampache6. A stable release isn't far off now.

There are major differences between Ampache 5 and 6 that you should consider before upgrading because once you update there isn't a way to go back without a database backup.

## Try it out

You can check out the latest builds of Ampache6 using [docker](https://github.com/ampache/ampache-docker).

Just check out the ampache/ampache:preview tag to get these builds.

Check out the patch6 branch using git to try it out on your own server. (Don't replace your existing Ampache5 database if you want to go back!)

[wiki - Installation](https://github.com/ampache/ampache/wiki/Installation)
```
git clone -b patch6 https://github.com/ampache/ampache.git ampache
```

Preview releases for Ampache6 have now started!

https://github.com/ampache/ampache/releases/tag/6.0.0-preview1

https://github.com/ampache/ampache/releases/tag/6.0.0-preview2

**NOTE** For existing servers; please consider using the CLI update command (`php bin/cli admin:updateDatabase -e`)

Update 600005 is a massive change to the structure of the database and may take a while depending on your music catalog.

## Dropped support of PHP 7.4

Now that it's out of support officially, php7.4 has been dropped from official support by Ampache.

The code is still php7.4 compatible and it will keep being built with 6 releases for the foreseeable future.

Once I can't build a php7.4 zip easily those builds will be dropped from future releases.

## PHP 8.2 support

To allow maintenance of so many versions the composer.json has been split into 2 files.

* `composer.json` supports PHP 8.2 **only**
* `composer_old.json` supports PHP 7.4, 8.0 and 8.1

If you are on git and not using php8.2 you need to replace the `composer.json` file with the `composer_old.json` file. Then you can run `composer update` to get the correct packages for you php version.

`cp -f ./composer_old.json ./composer.json`

Release zips will take care of this step for you so if you're using the zips just make sure you grab the correct zip for your PHP version.

## New config file options

Minor changes to config default values so check out your options for these settings.

* Reset the art_order defaults (replace lastfm with spotify)
* Set a default `album_art_min_width` and `album_art_min_height` (30px)
* Add `album_disk` to allow_zip_types
* Add `fallback_url` for CLI actions which can't detect the URL from web requests
* Updated `additional_genre_delimiters` to `"[/]{2}|[/\\|,;]"` (Split on "//", "/", "\", "|", "," and ";")
* Updated `encode_args_opus` settings

## New CLI commands and parameters

We've added a few new commands to the cli files.

### Show errors when updating the database

This is a really good reason to use the CLI to update your databases instead of the web UI.

When running admin:updateDatabase we now display much more information about the version and required changes.

The command will also display the specific query that failed and will help us all out when trying to work out update issues.

![image](https://github.com/ampache/ampache/assets/1305249/a116d773-88bb-45ed-a4d2-cdbb7a8d04ef)

### Recreate htaccess files using the installer

With the installer you can now recreate missing htaccess files for an Apache server

Use the command `bin/installer htaccess` to recreate missing files

### New option for run:updateCatalog

The final table updates for run:updateCatalog can be really slow for some people. To aleviate this we've separated the update process into a new option. (-t|--garbage)

e.g. `bin/cli run:updateCatalog music -cagt`

This moves all the catalog map and update functions out of run:updateCatalog clean, add and verify commands

### Add new options to export:playlist

There are some new things you can do with the export command.

* Added playlistid (export a single playlist instead of all of them) `bin/cli export:playlist /tmp playlists m3u 2554`
* Added smartplaylists as an export type. e.g. `bin/cli export:playlist ~/playlists/ smartlists`
* Add -w|--web to export:playlist (Get a play URL instead of the file name)

Make sure you use the new `fallback_url` in the config if you're using the CLI to export URL's. The CLI can't detect the web address from the webserver.

### New CLI command run:updateCatalogFolder

A new command has been added to allow you to update an entire folder in the same way run:updateCatalogFile will update a single file path.

### New CLI command show:version

This command will print the current Ampache version string. (e.g. `6.0.0`) this will help with scripting

### Minor CLI changes

* Chunk the cleanup:sortSongs to give you more information
* run:channel has been removed

## Removed features

As we move things forward some things just don't make the cut for continued support the following features have been removed.

### Drop "-release" from the version numbers

This might have worked if we had multiple build types or kept squashed development but from now on we'll use purely semantic versioning. (e.g. 6.0.0, 6.0.1)

![image](https://github.com/ampache/ampache/assets/1305249/167c4f14-7a17-41b1-9b97-25d5cdd49d06)

### Art from share page

I looked at ways to make this cleaner but it just looked terrible. So it's been removed to keep as a simple player.

![image](https://github.com/ampache/ampache/assets/1305249/ddf96e28-5c84-4de8-83e6-ec18f8e6260e)

### Soundcloud catalogs

The library was removed from GitHub and looks like Soundcloud has removed access to this feature. (This was also removed in Ampache 5.6.1)

### The Movie Database (TMDB) metadata plugin

Upgrading this plugin was such a low priority that it's been removed instead. Movies are not really what Ampache is for.

I would recommend Jellyfin over Ampache for movie watchers.

## Searches and smartlists consider the owner of the list instead of the current User

Previously, Ampache would run searches based on the user running the search. 'My Rating' was always you and 'Another User' allowed you to search for different user ratings.

### What's changed

When a user owns the playlist, it will always make searches using their user ID instead of yours.

In the below example the playlist is owned by a user called tom. Tom has shared this playlist with me and When I load it up I can see his 4/5 star rated songs.

So in Ampache6; this search:

![image](https://user-images.githubusercontent.com/1305249/228990674-56d83dfb-978f-48c9-84c2-7a4674350902.png)

Is the same as running this search:

![image](https://user-images.githubusercontent.com/1305249/228990685-5be70fff-0282-4c5f-80b2-e622686f2c51.png)

If the playlist is owned by the System user, the results will function the same way as before and use your user for the results.

## Album version/releasecomment added to the grouping

For albums that have been duplicated in your library there is now an additional column for version called Release Comment.

This field looks for the tag `Version`.

![image](https://user-images.githubusercontent.com/1305249/221723870-b4a7fc02-632e-44f0-a109-bc1c612b5ca0.png)

If you use Picard for tagging you can add the version tag for grouping to your client using a tagging script.
(Note the capitalization)

![image](https://github.com/ampache/ampache/assets/1305249/0f0164dc-df2e-406b-b09b-4e95e9947b7b)

```shell
$set(Version,%_releasecomment%)
```

This will add the tag using the Picard `_releasecomment` and create the Version tag.

Now that you have this tag set you can hide or show the release comment using `Show Album subtitle on links (if available)`

![image](https://user-images.githubusercontent.com/1305249/231027119-d50a0073-3039-4046-8ffe-311a853e54ca.png)

This will allow you to identify Weezer albums without having to pull your hair out

![image](https://user-images.githubusercontent.com/1305249/231028247-79d29f12-382f-4d81-9e92-151331724a1d.png)

## Allow permalink user streams

As an admin you can add a stream token to your users from the edit user pages.

![image](https://user-images.githubusercontent.com/1305249/199862299-a514f7fb-dd63-491d-87b5-802ec26e132a.png)

This allows streams without the risk of the session expiring by using a static token.

Once a user has been given a stream token all Democratic, Song, Podcast Episode and Video Streams will use this session token.

e.g. `https://music.com.au/play/index.php?ssid=supercoolstreamingtoken&type=song&oid=1511&uid=1&player=api&name=The%20Smashing%20Pumpkins%20-%20Wound.flac`

This token does not allow a user to do anything except stream music and it requires an Admin to create the token for the user.

## You can delete user tokens

You previously had to edit the database to remove the API Key from a user; now there's an option for removal

![image](https://user-images.githubusercontent.com/1305249/221723720-87984aa2-92fd-4e11-9873-f326cfe937d4.png)

## New Upload links and settings

The uploads access and process has been worked on to make things a bit clearer

### Added a minimum user access level

You can now also set a minimum access level to upload pages using `upload_access_filter`.

This will hide links and disallow access to upload pages when you do not meet that access level. (Ampache5 allowed for anyone User (25) and above)

![image](https://user-images.githubusercontent.com/1305249/229011250-3762e2a8-8542-41f6-b511-a51ebbe72ad6.png)

### Admin users can now browse ALL user uploads

The upload page on the home tab will only list uploads for your user.

A new link in the admin page has been added to allow you to browse uploads for all users. This was added to the 'User Tools' section on the sidebar admin tab.

![image](https://user-images.githubusercontent.com/1305249/228985025-b7512418-9483-4580-8268-5a6660c7f39f.png)

### Upload catalogs support music only

Uploads are designed to allow only song uploads so this has been enforced and you can only select a music catalog as your destination.

![image](https://user-images.githubusercontent.com/1305249/221724656-b7e826e9-1736-4714-be01-060054f9be40.png)

## The album table is now per-album instead of per-disk

Ampache used to split up albums into disks and treat them as albums. The way this worked in the background made album's a very confusing object type as it could be multiple things at a time.

Over time the code has gotten more complicated and would constantly break at minor changes. By splitting Albums and Disks into separate object this has made the code faster and easier to manage.

This change will be transparent to the user in most cases but it is a major structural change to the backend.

Database update 6.0.0 build 5 (600005) contains a major structural change to the table.

The update itself can take a long time to process but is required to provide this change.

On my personal server it takes about **3 albums** per second to process. At a guess most catalogs may have about 500 album disks to update per 100k songs. (obviously mileage may vary but you can expect this update to take about 3 minutes for those 500 items.)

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

## AlbumDisk objects now store per-disk information

For those who have album_group disabled the function in the web interface should be exactly the same as before.

![image](https://user-images.githubusercontent.com/1305249/198910278-7188c937-bbdb-447f-b213-42b64f6589b3.png)

Access to this mode is set by disabling the preference `album_group`.

Set it for a single user

```
preferences.php?tab=interface
````

Set the default in system preferences

```
preferences.php?action=admin&tab=interface
```

In the system preferences page you can tick `Apply to All` to overwrite all user preferences

![image](https://user-images.githubusercontent.com/1305249/197697373-47af0132-64f4-4251-826b-c94c6801c8b1.png)

An AlbumDisk is essentially a sub-type of a parent Album object. It's has it's own data with additional data retrieved from the master object. You can not edit an individual AlbumDisk; the data is edited from the Album object.

* AlbumDisk data read from the Album object
  * name
  * prefix
  * mbid
  * year
  * disk_count
  * mbid_group
  * release_type
  * album_artist
  * original_year
  * barcode
  * catalog_number	
  * release_status
  * addition_time

## AlbumDisk objects will not be available in API6

Don't worry about these new objects if you're an API developer, this is going to be made available as part of the album methods.

Disks may come in as a separate object later but there is no merging or duplication in the album methods.

An album is an album.

## New Config options

Now that albums and album_disks have been split they are no longer the same object type

If you want to allow downloads for single disks add `album_disk` to your config file.

![image](https://user-images.githubusercontent.com/1305249/197692163-a4e077fe-8a3f-41d0-bb54-54ea8a25d299.png)

If you allow album downloads you should add this even if you keep `album_group` enabled otherwise you won't be able to download individual disks on a multi-disk album.

If you're using the CLI to export playlists with web links you should add your site url as the `fallback_url` in your config.

![image](https://user-images.githubusercontent.com/1305249/229010778-9cc34ca3-7755-42fb-8b08-353a26f6bf57.png)

## API6 is (mostly) API5+

I wanted API6 to basically be API5+ with minor changes where required.

This is all documented [here](https://ampache.org/api/) and API5 documents have been moved [here](https://ampache.org/api/api-5/). All API versions remain fully supported.

* Changes of note are
  * Renamed `user_update` to `user_edit` (user_update still works and will be depreciated in API7)
  * Albums with no album_artist may now return 0 artist called 'Various'
  * Api6 XML success and error response messages are put in a `message` element (like json)
  * For data responses id is the only attribute and everything else is an element
  * Name was not set as an attribute OR an element so now it's always an element
  * Return original XML output (that may be malformed) when loadxml fails.
  * Api6::get_indexes: This method is depreciated and will be removed in Ampache 7.0.0 (Use Api6::list instead)
  * `preciserating` removed from all objects (use rating)
  * Api6::album_songs remove `exact` as a parameter
  * Api6::stream remove `podcast` as a valid `type` value

## Subsonic 1.16.1 support

Ampache has always had a semi correct Subsonic implementation. Now in Ampache6 the API has been updated to the last released version (1.16.1 released with Subsonic 6.1.6)

Documentation is available from the [subsonic.org](http://www.subsonic.org/pages/api.jsp) and example files from an official server and Ampache server are kept [here](https://ampache.org/api/subsonic).

## New webplayer options

The Ampache (jPlayer) webplayer has had a few new options added

### Remove played tracks from the playlist

With this option you can remove a number of songs before the currently playing track

![image](https://user-images.githubusercontent.com/1305249/205819857-c077d35f-dc8a-4f89-9798-7cb4b5c95c9d.png)

This will happen when a song is played so you can pause and move objects around the playlist without them being lost

### Loop Playlist

In the webplayer you can now loop back to the start of your current playlist after it's finished

![image](https://user-images.githubusercontent.com/1305249/205819512-23f80a87-4ef8-4230-8ceb-d2fb8436294d.png)

When you enable this setting the playlist will **not** remove played files

## Alternative playback url

Do you have issues with playback when transcoding? There is an alternative PlayAction in the streaming menu which redirects play URL's to the new version.

Some configurations don't seem to like this new version as much as the original so it's an optional choice depending on how your server reacts to streams.

Enable `Use an alternative playback action for streaming if you have issues with playing music` in your Streaming menu

![image](https://github.com/ampache/ampache/assets/1305249/f1773d8b-c7b8-4827-95d3-0807a21d2447)

## Podcast Episode data has been extended

There are now bitrate, mode, rate and channel columns in the podcast_episode table. Do a catalog verify on your podcast catalogs so you can fill in all the missing data.

## Channels are gone

Channels have been removed. This feature just isn't comparable to using other streaming servers like [Icecast](https://github.com/ampache/ampache/wiki/Ampache-Icecast-and-Liquidsoap).

While updating from git there may be some left over files that are not deleted due to the structural change.

You can manually delete these folders and files (these should mostly not exist but this should be all of them)

```shell
rm -rf ./public/channel/
rm -rf ./src/Module/Application/Channel/
rm ./docs/examples/channel_restart.service
rm ./docs/examples/channel_restart.timer
rm ./docs/examples/channel_run.service
rm ./public/channel.php
rm ./public/templates/show_add_channel.inc.php
rm ./public/templates/show_channel_row.inc.php
rm ./public/templates/show_channels.inc.php
rm ./public/templates/show_edit_channel_row.inc.php
rm ./src/Module/Application/Browse/ChannelAction.php
```

## Information pages have been split into object types

The information group was an odd one compared to other pages by listing lots of things on a single page

![image](https://user-images.githubusercontent.com/1305249/202939385-dcbda2d6-0fd1-4962-a8e0-b9eb3e2a70f7.png)

Instead of showing long lists of multiple object types we've split these pages into browse pages by object type.

Recent

![image](https://github.com/ampache/ampache/assets/1305249/19e349ec-70ed-42ae-a387-aeecb97316c0)

Newest

![image](https://github.com/ampache/ampache/assets/1305249/5e19f1d4-8fc3-428d-a50d-9481918801ac)

This matches how other pages in the site work as it's not really expected to have different object types on the same page in other areas

## Don't forget to re-run composer

You will need to make sure you've run composer install again.

It should run but it's good to manually check.

```shell
composer install
```

When coming from Ampache5.x.x you should do a composer update to get some of the new packages updated

```shell
composer update
```

Also remember that if you're not using php8.2 you need to overwrite the `composer.json` with `composer_old.json`

https://github.com/ampache/ampache/wiki/ampache6-details#php-82-support