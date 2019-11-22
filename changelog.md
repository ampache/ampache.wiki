# Release News

## About

Hi! Ampache has had a lot of changes over the last year. Let's talk about what's new.

## 4.0.0

### Security issues.

* Resolved CVE-2019-12385 for the SQL Injection
* Resolved CVE-2019-12386 for the persistent XSS
* Resolved NS-18-046 Multiple Reflected Cross-site Scripting Vulnerabilities in Ampache 3.9.0

### Removed all Plex code

Unfortunately, Plex has become so proprietary that all the apps no longer work with Ampache. This can't be resolved and the Plex server/backend has been removed.

### Removed message of the day

Message of the day was not implemented in a safe way and has been removed. It will come back later as part of the messaging section.

### Don't allow lost password reset for Admin users

A lot of features allowed abuse of admin user accounts and this is one of them. Admin users are responsible enough to secure their own passwords.

### Don't allow emails until mail_enable is true

In the config is a new setting called mail_enable. Mail features and components that require a mail server are disabled until you enable this setting.

### No video, no channels in new installs

Due to a larger focus on the basics Ampache; video and channels are disabled by default.

### Added SVG support to the theme engine.

You can now add SVG images to Ampache themes. These will take priority over png images if they have the same name.

###  MySQL8 installation

Due to the changes in the default auth plugin for mysql there are some caveats you need to be aware of during install. These will be fixed when PHP 7.4 releases. [FAQ link](https://github.com/ampache/ampache/wiki/mysql-faq)

TODO


* Fix - import_playlist code. Do not recreate existing playlists and don't imports existing songs.
* Fix - allow cli tools to use system settings for plugins.
* Don't allow last.fm queries to overwrite existing art
* Stop trying to insert art when present during catalog update
* Extend bin/sort_files.inc & catalog patterns to handle new fields
* Updated bin/sort_files.inc for a smoother experience that actually works
* Add bin/clean_art_table.inc to clean art that doesn't fit your min or max dimensions.
* Add -u to bin/catalog_update.inc This function will update the artist table with bio, image, etc as well as update similar artists.
* Filter zip names in batch so they are named correctly by the download
* Numerous catalog updates to allow data migration when updating file tags. 
  * UserActivity::migrate, Userflag::migrate, Rating::migrate, Catalog::migrate,
  * Shoutbox::migrate, Recommendation::migrate, Tag::migrate, Share::migrate* Faster tag updates/catalog verify! (Updating an album would update each file multiple times)
* Default to disk 1 instead of 0 (db updates to handle existing albums)
* Add Barcode, Original Year and Catalog Number to Album table
* Rework user uploads to rely on file tags ONLY instead of allowing manual choices.

### Plugins

* New Plugin - Matomo.plugin. [<https://matomo.org/>]
* New Plugin - ListenBrainz.plugin [<https://listenbrainz.org/>]
* Remove plex and googleplus plugins

### Web-UI

* Update the CSS theme colors and structure.
* Light theme updated.
* Include smartlists in the API playlist calls.
* Default fallback user avatar when none found
* Added a $_SESSION['mobile'] variable to allow changing pages for mobile devices.
* Viewport settings for mobile devices
* Format the input fields. (you get a datetime picker on mobile!)
* Login/lostpassword moves the logo to the bottom on mobile like cockpit does! (makes typing easier on a touch screen)
* Load webplayer hidden to stop popup preferences hiding the window
* Hide video in search/stats if not enabled
* Use a random cover for playlist art
* Fixed setting button requiring two single clicks to open. (Thanks for this 2016 pull @AshotN)
* Lots of code tweaks to make things more uniform and readable.
* Add now_playing.php to allow badges for currently track and fall back to last played if none. (thanks @Rycieos)
* Add Now Playing icon to each user page if enabled.
* Add year information and links to the data rows and interface
* Default to mashup for artists and albums
* Add debugging in song.class.php when the file may be corrupt
* Remove '[Disk x]' when grouped from all UI areas by enforcing the group setting.
* Make test.php, init.php & install.php show an error page instead of blank screen. (gettext)
* Fix slideshow creating black screen when using web player
* Allow the main sidebar to be reordered using CSS (.sb2_music, .sb2_video, .sb2_*)
* Fixed QRCode views

### Ampache API

* Documented the Ampache API [<https://github.com/ampache/ampache/wiki/XML-methods>]
* Authentication: Require a handshake and generate unique sessions at all times
* Authentication: allow sha256 encrypted apikey for auth
  * You must send an encrypted api key in the following fashion. (Hash key joined with username)
  * $passphrase = hash('sha256', $username . hash('sha256', $apikey));
* Added artist_tag to song searches
* CHANGED in version 400001
  * advanced_search
    * 'is not' has been added shifting values down the list. (0=contains, 1=does not contain, 2=starts with, 3=ends with, 4=is, 5=is not, 6=sounds like, 7=does not sound like)
    * rule_1['name'] is depreciated. Instead of multiple searches for the same thing rule_1'name' has been replaced with 'title' (I have put a temp workaround into the search rules to alleviate this change)
  * stats
    * allow songs|artists|albums (instead of just albums)
  * playlists
    * allow return of smartlists as well as regular playlists (set a 5000 limit on unlimited smartlists)
  * playlist_add_song
    * Added check boolean to skip duplicate songs
  * playlist_remove_song
    * Allow uid of song instead of the track id from the playlist
* NEW in verison 400001
  * flag
    * allows flagging object by id & type
  * record_play
    * allows recording play of object without streaming
  * catalog_action
    * allow running add_to_catalog|clean_catalog
  * playlist_edit
    * allow editing name and type of playlist
  * goodbye
    * Destroy session
  * get_indexes
    * return simple index lists to allow a quicker library fill.
  * check_parameter
    * error when mandatory inputs are missing
  * stream
    * Raw stream of song_id
  * download
    * Download, not recorded as a play
  * get_art
    * Raw art file like subsonic getCoverArt
  * user_create
    * 'user' access level only!
  * user_update
    * update user details and passwords for non-admins
  * user_delete
    * you can't delete yourself or and admin account!
  * update_from_tags
    * updates a single album, artist, song from the tag data instead of the entire library!
  * update_art
    * updates a single album, artist, song running the gather_art process
  * update_artist_info
    * Update artist information and fetch similar artists from last.fm
  * playlist_generate
    * Get a list of song xml, indexes or id's based on some simple search criteria. care of @4phun

### Subsonic Backend

* Update api to 1.13.0 [<http://www.subsonic.org/pages/api.jsp>]
* Allow token auth using API Key instead of password.
* Don't ignore group settings with id3 browsing
* New Method: updateUser
* New Method: getTopSongs
* Fix cover art for playlists and albums
* Enable getChatMessages, addMessage allowing server chat
* Api fixes for podcast playback, Ultrasonic/Dsub workarounds

### Config file changes

* Bump version from 34 to 40
* Add: mail_enable - Enable or disable email server features otherwise, you can reset your password and never receive an email with the new one
* Add: rating_browse_filter, rating_browse_minimum_stars - filter based on a star rating.
* Add: send_full_stream - allow pushing the full track instead of segmenting
* Add: github_force_branch - Allow any official Ampache git branch set in config
* Add: subsonic_stream_scrobble - set to false to force all caching to count as a download. This is to be used with the subsonic client set to scrobble. (Ampache will now scrobble to itself over subsonic.) 
* Add: waveform_height,  waveform_width - customize waveform size
* Add: of_the_moment - set custom amount of albums/videos in "of the moment areas"
* Add: use_now_playing_embedded, now_playing_refresh_limit, now_playing_css_file - Show a user forum tag "Now playing / last played"