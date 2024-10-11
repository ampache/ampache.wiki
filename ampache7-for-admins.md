# Ampache7 for Admins

This page will cover the visual, backend and Admin specific changes to Ampache.

User specific changes are available [here](https://github.com/ampache/ampache/wiki/ampache7-for-users)

There are a few changes in Ampache7 that might block you upgrading.

Consider all the changes before upgrading.

## Warning for develop users

**DEVELOP BRANCH HAS MERGED WITH PATCH7** [pull](https://github.com/ampache/ampache/pull/3969)

![image](https://github.com/ampache/ampache/assets/1305249/9e02d67a-5dc2-439e-aa54-cf6312856c92)

~~Disable the warning by enabling `hide_ampache_messages` in your config file.~~

### Some untracked files are being tracked by Git again

If you are using Git we have added the package lock to the tree again.

If you see this error you can safely delete the lock file and then try your pull again.

![image](https://github.com/ampache/ampache/assets/1305249/24277173-47a8-463a-b916-23ebd34bc15b)

```
rm ./package-lock.json
```

You might see other errors in the first composer sync as well.

![image](https://github.com/ampache/ampache/assets/1305249/c8aaae7a-0593-4cba-8bb1-180c0dac3a57)

You can run composer manually with interaction to deal with these

```
composer install --no-dev --prefer-source
```

Press `y` and enter to discard the change.

![image](https://github.com/ampache/ampache/assets/1305249/78238033-49c7-4798-988c-55c01e3a7471)


## Try it out

You can check out the latest builds of Ampache7 using [docker](https://github.com/ampache/ampache-docker).

Just check out the `ampache/ampache:preview` or `ampache/ampache:nosql-preview` tag to get these builds.

You can also check out the latest builds of Ampache7 using git.

Check out the patch7 branch to try it out on your own server.

(Don't replace your existing Ampache database if you want to go back!)

Check out the [wiki - Installation](https://github.com/ampache/ampache/wiki/Installation) page for more information

```
git clone -b patch7 https://github.com/ampache/ampache.git ampache
```

## PHP Version support

The first major change is that Ampache7 supports PHP8.2+ **ONLY**!

Builds will no longer support other versions. Stay on Ampache6 until you can move your server.

You can stay on the `patch6` or `release6` branch by checking out the git branch.

```
git checkout origin/patch6
```

## PHP zip extension is required

To make sure zip downloads are still available cross platform, the core php zip module is being used.

On Linux the module is usually called `php-zip` and is now required whether you enable zip downloads or not in the config.

## NPM is required for JS package installation

When you update Ampache you need to add another step to the update processes.

In addition to composer install you need to update the NPM packages.

The minimum nodejs version is **v15** or higher and supported packages are available in:
* Debian bookworm (stable)
* Ubuntu 23.10
* Ubuntu LTS 24.04

Check your version prior to upgrading.

![image](https://github.com/ampache/ampache/assets/1305249/4fa526a6-fc68-4890-ac5d-6a44be7a9a2c)

When you're updating from git add the npm commands to the end of your scripts.

```
cd /var/www/ampache
git pull
composer install --prefer-source --no-interaction
npm install
npm run build
```

Check out [update_from_git.sh](https://github.com/ampache/ampache/blob/patch7/docs/examples/update_from_git.sh) for an updated example.

## Clips, Movie, TV and Personal Video types have been removed

As Ampache focuses on music, it has been decided to remove the additional video types and provide one option for video catalogs.

![image](https://github.com/user-attachments/assets/db49223e-50a0-4eb4-a8b4-b14c54413257)

The removal of these types allow Ampache to continue to offer basic video support.

![image](https://github.com/user-attachments/assets/a3494023-79dc-4822-ae2d-6e735b0cc05f)

[Jellyfin](https://jellyfin.org/) is our highly recommended alternative and has much more advanced video features.

## There is no API7 only API6! (...and 5, 4 and 3 too)

The Ampache API is not breaking anything with this release.

This will be the first time that the API and Ampache do not have the same version number.

Ampache versions will be 7.x.x and API6 will remain the default API version. (Currently 6.5.0)

If you send a version 7 API call you will be downgraded to API6 instead of getting an error.

![image](https://github.com/ampache/ampache/assets/1305249/9e4c3629-80ce-495e-b25f-285389c995a4)

If Ampache8 requires major changes the version will bump from 6 to 8 to match the next major release and skipping API7 entirely. (Or continue extending API6 if it lasts that long.)

## Image links for user's have changed

Do you use your user profile picture in other areas? (I like to use may avatar as a custom logo up there in the corner.)

![image](https://github.com/ampache/ampache/assets/1305249/cd8dcb22-9da2-42c5-b8c3-cf2a746c8be7)

The old links used the show action like all other objects

```
https://music.com.au/image.php?action=show&object_id=1&thumb=4
```

Ampache7 user avatar links now use their own action

```
https://music.com.au/image.php?action=show_user_avatar&object_id=1&thumb=4
```

## Material Icons have replaced a lot of the old PNG files

We're now using [Google Material Symbols & Icons](https://fonts.google.com/icons) to refresh some of the older icons on the site.

If you see the question mark, it means the requested SVG was not found.

![image](https://github.com/ampache/ampache/assets/1305249/214f57dd-6abe-4757-9354-1ce9ea15318e)

Instead of loading from URL's the icons are loaded from the XML and they look pretty good!

![image](https://github.com/ampache/ampache/assets/1305249/0d5bb39e-bb84-4a53-83da-ca7744572898)

## API errorMessage fields are not translated

[API6 Errors](https://ampache.org/api/api-errors) return an error object with the following parts:

* `errorCode`: numeric code
* `errorAction`: method that caused the error
* `errorType`: further information such as the type of data missing or access level required
* `errorMessage`: translated error message

It's been decided to keep the `errorMessage` in US English and **NOT** translate the messages.

This is a change in behaviour but is not considered breaking as the `errorMessage` could not be considered consistent.

Now it can be used for more complicated error handling.

## Upload catalogs are now a per-user choice

You can now use different upload catalogs for different users.

![image](https://github.com/ampache/ampache/assets/1305249/e2a97ee2-4dcf-4a23-949f-c5de810ef79f)

This change removes the existing preference and will try to copy the existing preference value to all users.

The preference level defaults to Admin users but can be changed from the options page `preferences.php?action=admin&tab=options`

Set your access level to allow users to replace their settings or use 'Apply to all' to keep existing behaviour.

![image](https://github.com/ampache/ampache/assets/1305249/5f3c6f0e-8d3e-4e39-9ccb-12342818cbbb)

## Playlist collaboration

To make a shared playlist that other users could add to used to rely on you creating a smartlist and adding public shared lists to the search.

Now you can share a playlist with a user and there is no longer a requirement to make it public.

Select the users you want to share with in the Collaborate list and then save.

![Screenshot 2024-07-10 135218](https://github.com/ampache/ampache/assets/1305249/f2f2f9d4-9de8-45a9-a222-3f053bf89de2)

Now you can share it with other people but not the whole server.

![image](https://github.com/ampache/ampache/assets/1305249/539a773f-2cec-466b-949c-35e14d5d6055)

This allows the users to add and remove songs from the list. (They can not delete or edit other options)

## New Config Options

```
; By defualt Ampache doesn't install dev packages using the --no-dev parameter
; disable this setting to install dev packages (e.g. composer install --prefer-source --no-interaction)
; DEFAULT: "true"
composer_no_dev = "true"
```

```
; This value allows to override the npm binary path to distinguish between multiple npm versions
; Either a binary name in $PATH as well as a fully qualified path is possible
; DEFAULT: npm
npm_binary_path = "npm"
```

```
; Set a default table engine for your database
; Don't change this unless you understand how to BACKUP and RESTORE a database!
; DEFAULT: "InnoDB"
database_engine = "InnoDB"
```

```
; Webplayer Access Level
; Set a minimum access level required to access the webplayer.
; When a user does not meet the access requirements then you
; are blocked from using the webplayer.
; NOTE: This setting is ignored if you disable use_auth
; POSSIBLE VALUES: guest, user, content_manager, manager, admin
; DEFAULT: "user"
webplayer_level = "user"
```

* Other changes of note in the config file
  * `user_create_streamtoken` is enabled by default now so all new users will have a streaming token.
  * `waveform_drawflat` was hardcoded to true in and doesn't 'seem' to do anything

## New CLI commands

The CLI has had a lot of updates allowing you to do a lot more admin work without having to log in.

These new commands are geared around being able to do things without manually clicking through the interface.

### admin:updateConfigFile

Update the Ampache config file if there is a version update

`php bin/cli admin:updateConfigFile --execute`

### admin:updatePlugins

Update Plugins automatically if they require an update

`php bin/cli admin:updatePlugins --execute`

### admin:listUsers

Print out a list of active users or an individual user searching by username.

`php bin/cli admin:listUsers some-username`

You can also search by id using `--user` parameter

`php bin/cli admin:listUsers -u 5`

### admin:updatePreferenceAccessLevel

This command will update the preference access level which will block users who do not meet the requirements from changing their values.

You can also reset the access level to the Ampache defaults which copies the levels from a fresh install

* Available `--level` options
  * default (Ampache database)
  * guest
  * user
  * content_manager
  * manager
  * admin

`php bin/cli admin:updatePreferenceAccessLevel --level admin`

### admin:resetPreferences

Reset preference values for a user based on selected presets.

The `system` preset will match the current site preference values from the admin preference pages. (e.g. `preferences.php?action=admin&tab=interface`)

`admin:resetPreferences some-user --preset default`

* Available `--preset` options
  * system
  * default
  * minimalist
  * community'

## The license list can be reordered

There is now a column for ordering the licenses instead of ordering alphabetically.

![image](https://github.com/user-attachments/assets/1dbc8975-3328-4215-bce4-d7487a8f2ba2)

You can also hide them instead of deleting them completely. (Order 0 = hidden)

You can unhide by following the `Hidden` link on the manage license page

![image](https://github.com/user-attachments/assets/d9783746-18f6-4e7d-8575-e6898d180c9d)


## New Options

New site options and preferences are documented in wiki at [ampache7-for-users](https://github.com/ampache/ampache/wiki/ampache7-for-users)