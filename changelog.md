# Release News

## About

This page will contain all the changes an information for the upcoming 4.0.0 release. settle in as I'll be updating this as i go through the testing of this new and massive release!

## 4.0.0-develop

Current changelog to be tested

### Backend

* Drop PHP 5.6 support for 7.1+
* Resolve CVE-2019-12385 for the SQL Injection
* Resolve CVE-2019-12386 for the persistent XSS
* Resolve NS-18-046 Multiple Reflected Cross-site Scripting Vulnerabilities in Ampache 3.9.0
* Remove charts/graphs that use non-free graph library pchart
* Remove all plex code
* Remove message of the day
* Don't allow lost password reset for Admin users
* Don't allow emails until mail_enable is true
* No video, no channels in new installs
* Move some $_GET, POST, $_REQUEST calls to Core
* JavaScript and Ajax updates
* Code documentation and bug hunting
* Added SVG support to the theme engine.
* Fix - MySQL8 installation using mysql_native_password
* Fix - Catalog Manager can now access catalog areas correctly
* HTML5 doctype across the board. (<!DOCTYPE html>)

### CLI tools / Processes

* Fix - import_playlist code. Do not recreate existing playlists and don't imports existing songs.
* Fix - allow cli tools to use system settings for plugins.
* Don't allow last.fm queries to overwrite existing art
* Stop trying to insert art when present during catalog update
* Extend bin/sort_files.inc & catalog patterns to handle new fields
* Updated bin/sort_files.inc for a smoother experience that actually works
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
* Add now_playing.php to allow badges for currently playing tracks. (Fall back to last played if none.)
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

* Document the Ampache API [<https://github.com/ampache/ampache/wiki/XML-methods>]
* Authentication: Require a handshake and generate unique sessions at all times
* Authentication: allow sha256 encrypted apikey for auth
  * You must send an encrypted api key in the following fashion. (Hash key joined with username)
  * $passphrase = hash('sha256', $username . hash('sha256', $apikey));
* Extended Method: stats allow songs|artists|albums (instead of just albums)
* Extended Method: playlists allow return of smartlists as well as regular playlists (Only allow smartlists with an item limit)
* New Method: flag allows flagging object by id & type
* New Method: record_play allows recording play of object without streaming
* New Method: catalog_action allow running add_to_catalog|clean_catalog
* New Method: playlist_edit alow editing name and type of playlist
* New Method: goodbye (Destroy session)
* New Method: get_indexes (return simple index lists to allow a quicker library fill.)
* New Method: check_parameter (error when mandatory inputs are missing)
* New Method: stream (Raw stream of song_id)
* New Method: download (Download, not recorded as a play)
* New Method: get_art (Raw art file like subsonic getCoverArt)
* New Method: user_create ('user' access level only!)
* New Method: user_update (update user details and passwords for non-admins)
* New Method: user_delete (you can't delete yourself or and admin account!)
* New Method: update_from_tags (updates a single album, artist, song from the tag data instead of the entire library!)
* New Method: update_art (updates a single album, artist, song running the gather_art process)
* New Method: update_artist_info (Update artist information and fetch similar artists from last.fm)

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
* Remove: statistical_graphs - Graphs have been removed due to poor implementation