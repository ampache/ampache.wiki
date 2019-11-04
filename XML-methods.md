# API Class

## Current Version

* Master 380001
* Develop 400001

## set_filter

* MINIMUM_API_VERSION=380001

This is a play on the browse function, it's different as we expose the filters in a slightly different and vastly simpler way to the end users--so we have to do a little extra work to make them work internally.

@param array $input
@return boolean

|Input   |Type                      |Description|Optional|
|--------|--------------------------|-----------|-------:|
|'filter'|string                    |           |NO      |
|'value' |int, string, boolean, null|           |NO      |

## handshake

* MINIMUM_API_VERSION=380001

This is the function that handles verifying a new handshake Takes a timestamp, auth key, and username.

@param array $input
@return boolean

|Input      |Type   |Description|Optional|
|-----------|-------|-----------|-------:|
|'user'     |string |$username  |NO      |
|'auth'     |string |$passphrase|NO      |
|'timestamp'|integer|UNIXTIME() |NO      |
|'version'  |string |$version   |NO      |

## goodbye

* MINIMUM_API_VERSION=400001

Destroy a session using the auth parameter.

@param array $input

|Input |Type  |Description|Optional|
|------|------|-----------|-------:|
|'auth'|string|           |NO      |

## ping

* MINIMUM_API_VERSION=380001

This can be called without being authenticated, it is useful for determining if what the status of the server is, and what version it is running/compatible with
@param array $input

|Input |Type  |Description|Optional|
|------|------|-----------|-------:|
|'auth'|string|           |NO      |

## get_indexes

* MINIMUM_API_VERSION=400001

This takes a collection of inputs and returns ID + name for the object type
@param array $input
@return boolean

|Input   |Type   |Description                          |Optional|
|--------|-------|-------------------------------------|-------:|
|'type'  |string |'song', 'album', 'artist', 'playlist'|NO      |
|'filter'|string |                                     |YES     |
|'add'   |       |                                     |NO      |
|'update'|       |                                     |NO      |
|'offset'|integer|                                     |YES     |
|'limit' |integer|                                     |YES     |

## artists

* MINIMUM_API_VERSION=380001

This takes a collection of inputs and returns artist objects. This function is deprecated!
@param array $input

|Input    |Type|Description|Optional|
|---------|----|-----------|-------:|
|'filter' |    |           |NO      |
|'add'    |    |           |NO      |
|'update' |    |           |NO      |
|'offset' |    |           |NO      |
|'limit'  |    |           |NO      |
|'include'|    |           |NO      |

## artist

* MINIMUM_API_VERSION=380001

This returns a single artist based on the UID of said artist
@param array $input

|Input    |Type|Description|Optional|
|---------|----|-----------|-------:|
|'filter' |    |           |NO      |
|'include'|    |           |NO      |

## artist_albums

* MINIMUM_API_VERSION=380001

This returns the albums of an artist
@param array $input

|Input   |Type|Description|Optional|
|--------|----|-----------|-------:|
|'filter'|    |           |NO      |
|'offset'|    |           |NO      |
|'limit' |    |           |NO      |

## artist_songs

* MINIMUM_API_VERSION=380001

This returns the songs of the specified artist
@param array $input

|Input   |Type|Description|Optional|
|--------|----|-----------|-------:|
|'filter'|    |           |NO      |
|'offset'|    |           |NO      |
|'limit' |    |           |NO      |

## albums

* MINIMUM_API_VERSION=380001

This returns albums based on the provided search filters
@param array $input

|Input    |Type|Description|Optional|
|---------|----|-----------|-------:|
|'exact'  |    |           |NO      |
|'add'    |    |           |NO      |
|'update' |    |           |NO      |
|'filter' |    |           |NO      |
|'offset' |    |           |NO      |
|'limit'  |    |           |NO      |
|'include'|    |           |NO      |

## album

* MINIMUM_API_VERSION=380001

This returns a single album based on the UID provided
@param array $input

|Input    |Type|Description|Optional|
|---------|----|-----------|-------:|
|'filter' |    |           |NO      |
|'include'|    |           |NO      |

## album_songs

* MINIMUM_API_VERSION=380001

This returns the songs of a specified album
@param array $input

|Input   |Type|Description|Optional|
|--------|----|-----------|-------:|
|'filter'|    |           |NO      |
|'offset'|    |           |NO      |
|'limit' |    |           |NO      |

## tags

* MINIMUM_API_VERSION=380001

This returns the tags (Genres) based on the specified filter
@param array $input

|Input   |Type|Description|Optional|
|--------|----|-----------|-------:|
|'exact' |    |           |NO      |
|'filter'|    |           |NO      |
|'offset'|    |           |NO      |
|'limit' |    |           |NO      |

## tag

* MINIMUM_API_VERSION=380001

This returns a single tag based on UID
@param array $input

|Input   |Type|Description|Optional|
|--------|----|-----------|-------:|
|'filter'|    |           |NO      |

## tag_artists

* MINIMUM_API_VERSION=380001

This returns the artists associated with the tag in question as defined by the UID
@param array $input

|Input   |Type|Description|Optional|
|--------|----|-----------|-------:|
|'filter'|    |           |NO      |
|'offset'|    |           |NO      |
|'limit' |    |           |NO      |

## tag_albums

* MINIMUM_API_VERSION=380001

This returns the albums associated with the tag in question
@param array $input

|Input   |Type|Description|Optional|
|--------|----|-----------|-------:|
|'filter'|    |           |NO      |
|'offset'|    |           |NO      |
|'limit' |    |           |NO      |

## tag_songs

* MINIMUM_API_VERSION=380001

returns the songs for this tag
@param array $input

|Input   |Type|Description|Optional|
|--------|----|-----------|-------:|
|'filter'|    |           |NO      |
|'offset'|    |           |NO      |
|'limit' |    |           |NO      |

## songs

* MINIMUM_API_VERSION=380001

Returns songs based on the specified filter
@param array $input

|Input   |Type|Description|Optional|
|--------|----|-----------|-------:|
|'exact' |    |           |NO      |
|'add'   |    |           |NO      |
|'update'|    |           |NO      |
|'filter'|    |           |NO      |
|'offset'|    |           |NO      |
|'limit' |    |           |NO      |

## song

* MINIMUM_API_VERSION=380001

returns a single song
@param array $input

|Input   |Type|Description|Optional|
|--------|----|-----------|-------:|
|'filter'|    |           |NO      |

## url_to_song

* MINIMUM_API_VERSION=380001

This takes a url and returns the song object in question
@param array $input

|Input|Type|Description|Optional|
|-----|----|-----------|-------:|
|'url'|    |           |NO      |

## playlists

* MINIMUM_API_VERSION=380001

This returns playlists based on the specified filter
@param array $input

|Input   |Type|Description|Optional|
|--------|----|-----------|-------:|
|'exact' |    |           |NO      |
|'add'   |    |           |NO      |
|'update'|    |           |NO      |
|'filter'|    |           |NO      |
|'offset'|    |           |NO      |
|'limit' |    |           |NO      |

## playlist

* MINIMUM_API_VERSION=380001

This returns a single playlist
@param array $input

|Input   |Type|Description|Optional|
|--------|----|-----------|-------:|
|'filter'|    |           |NO      |

## playlist_songs

* MINIMUM_API_VERSION=380001

This returns the songs for a playlist
@param array $input

|Input   |Type|Description|Optional|
|--------|----|-----------|-------:|
|'filter'|    |           |NO      |
|'offset'|    |           |NO      |
|'limit' |    |           |NO      |

## playlist_create

* MINIMUM_API_VERSION=380001

This create a new playlist and return it
@param array $input

|Input |Type|Description|Optional|
|------|----|-----------|-------:|
|'name'|    |           |NO      |
|'type'|    |           |NO      |

## playlist_edit

* MINIMUM_API_VERSION=400001

This modifies name and type of a playlist
@param array $input

|Input   |Type|Description|Optional|
|--------|----|-----------|-------:|
|'name'  |    |           |NO      |
|'type'  |    |           |NO      |
|'filter'|    |           |NO      |

## playlist_delete

* MINIMUM_API_VERSION=380001

This deletes a playlist
@param array $input

|Input   |Type|Description|Optional|
|--------|----|-----------|-------:|
|'filter'|    |           |NO      |

## playlist_add_song

* MINIMUM_API_VERSION=380001

This adds a song to a playlist
@param array $input

|Input   |Type|Description|Optional|
|--------|----|-----------|-------:|
|'song'  |    |           |NO      |
|'filter'|    |           |NO      |

## playlist_remove_song

* MINIMUM_API_VERSION=380001
* CHANGED_IN_API_VERSION=400001

This remove a song from a playlist.
Previous versions required 'track' instead of 'song'.
@param array $input

|Input   |Type|Description|Optional|
|--------|----|-----------|-------:|
|'song'  |    |           |NO      |
|'filter'|    |           |NO      |

## search_songs

* MINIMUM_API_VERSION=380001

This searches the songs and returns... songs
@param array $input

|Input   |Type|Description|Optional|
|--------|----|-----------|-------:|
|'filter'|    |           |NO      |
|'offset'|    |           |NO      |
|'limit' |    |           |NO      |

## advanced_search

* MINIMUM_API_VERSION=380001

Perform an advanced search given passed rules
@param array $input

## videos

* MINIMUM_API_VERSION=380001

This returns video objects!
@param array $input

|Input   |Type|Description|Optional|
|--------|----|-----------|-------:|
|'exact' |    |           |NO      |
|'filter'|    |           |NO      |
|'offset'|    |           |NO      |
|'limit' |    |           |NO      |

## video

* MINIMUM_API_VERSION=380001

This returns a single video
@param array $input

|Input   |Type|Description|Optional|
|--------|----|-----------|-------:|
|'filter'|    |           |NO      |

## localplay

* MINIMUM_API_VERSION=380001

This is for controlling localplay
@param array $input

|Input    |Type|Description|Optional|
|---------|----|-----------|-------:|
|'command'|    |           |NO      |

## democratic

* MINIMUM_API_VERSION=380001

This is for controlling democratic play
@param array $input

|Input   |Type|Description|Optional|
|--------|----|-----------|-------:|
|'method'|    |           |NO      |
|'action'|    |           |NO      |
|'oid'   |    |           |NO      |

## stats

* MINIMUM_API_VERSION=380001
* CHANGED_IN_API_VERSION=400001

This gets library stats for different object types. When filter is null get some random items instead
@param array $input

|Input     |Type   |Description                                               |Optional|
|----------|-------|----------------------------------------------------------|-------:|
|'type'    |string |'song', 'album', 'artist'                                 |NO      |
|'filter'  |string |'newest', 'highest', 'frequent', 'recent', 'flagged', null|NO      |
|'offset'  |integer|                                                          |YES     |
|'limit'   |integer|                                                          |YES     |
|'user_id' |integer|                                                          |YES     |
|'username'|string |                                                          |YES     |

## user

* MINIMUM_API_VERSION=380001

This get an user public information
@param array $input

|Input     |Type|Description|Optional|
|----------|----|-----------|-------:|
|'username'|    |           |NO      |

## user_create

* MINIMUM_API_VERSION=400001

Create a new user. (Requires the username, password and email.)
@param array $input

|Input       |Type   |Description               |Optional|
|------------|-------|--------------------------|-------:|
|'username'  |string |$username                 |NO      |
|'password'  |string |hash('sha256', $password))|NO      |
|'email'     |integer|                          |NO      |
|'fullname'  |integer|                          |YES     |

## user_update

* MINIMUM_API_VERSION=400001

Update an existing user.
@param array $input

|Input       |Type   |Description               |Optional|
|------------|-------|--------------------------|-------:|
|'username'  |string |$username                 |NO      |
|'password'  |string |hash('sha256', $password))|YES     |
|'fullname'  |integer|                          |YES     |
|'email'     |integer|                          |YES     |
|'website'   |integer|                          |YES     |
|'state'     |string |                          |YES     |
|'city'      |string |                          |YES     |
|'disable'   |string |'true', 'false'           |YES     |
|'maxbitrate'|string |                          |YES     |

## user_delete

* MINIMUM_API_VERSION=400001

Delete an existing user.
@param array $input

|Input     |Type|Description|Optional|
|----------|----|-----------|-------:|
|'username'|    |           |NO      |

## followers

* MINIMUM_API_VERSION=380001

This get an user followers
@param array $input

|Input     |Type|Description|Optional|
|----------|----|-----------|-------:|
|'username'|    |           |NO      |

## following

* MINIMUM_API_VERSION=380001

This get the user list followed by an user
@param array $input

|Input     |Type|Description|Optional|
|----------|----|-----------|-------:|
|'username'|    |           |NO      |

## toggle_follow

* MINIMUM_API_VERSION=380001

This follow/unfollow an user
@param array $input

|Input     |Type|Description|Optional|
|----------|----|-----------|-------:|
|'username'|    |           |NO      |

## last_shouts

* MINIMUM_API_VERSION=380001

This get the latest posted shouts
@param array $input

|Input     |Type|Description|Optional|
|----------|----|-----------|-------:|
|'username'|    |           |NO      |
|'limit'   |    |           |NO      |

## rate

* MINIMUM_API_VERSION=380001

This rates a library item
@param array $input

|Input   |Type|Description|Optional|
|--------|----|-----------|-------:|
|'type'  |    |           |NO      |
|'id'    |    |           |NO      |
|'rating'|    |           |NO      |

## flag

* MINIMUM_API_VERSION=400001

This flags a library item as a favorite

* Setting flag to true (1) will set the flag
* Setting flag to false (0) will remove the flag
@param array $input

|Input |Type   |Description               |Optional|
|------|-------|--------------------------|-------:|
|'type'|string |'song', 'album', 'artist' |NO      |
|'id'  |integer|$object_id                |NO      |
|'flag'|bool   |0, 1                      |NO      |

## record_play

* MINIMUM_API_VERSION=400001

Take a song_id and update the object_count and user_activity table with a play. This allows other sources to record play history to ampache
@param array $input

|Input   |Type   |Description|Optional|
|--------|-------|-----------|-------:|
|'id'    |integer|$object_id |NO      |
|'user'  |integer|$user_id   |NO      |
|'client'|string |$agent     |YES     |

## scrobble

* MINIMUM_API_VERSION=400001

Search for a song using text info and then record a play if found. This allows other sources to record play history to ampache
@param array $input

|Input       |Type   |Description |Optional|
|------------|-------|------------|-------:|
|'song'      |string |$song_name  |NO      |
|'artist'    |string |$artist_name|NO      |
|'album'     |string |$album_name |NO      |
|'songmbid'  |string |$song_mbid  |YES     |
|'artistmbid'|string |$artist_mbid|YES     |
|'albummbid' |string |$album_mbid |YES     |
|'date'      |integer|UNIXTIME()  |YES     |
|'client'    |string |$agent      |YES     |

## timeline

* MINIMUM_API_VERSION=380001

This get an user timeline
@param array $input

|Input     |Type   |Description|Optional|
|----------|-------|-----------|-------:|
|'username'|string |           |NO      |
|'limit'   |integer|           |NO      |
|'since'   |integer|UNIXTIME() |NO      |

## friends_timeline

* MINIMUM_API_VERSION=380001

This get current user friends timeline
@param array $input

|Input  |Type   |Description|Optional|
|-------|-------|-----------|-------:|
|'limit'|integer|           |NO      |
|'since'|integer|UNIXTIME() |NO      |

## catalog_action

* MINIMUM_API_VERSION=400001

Kick off a catalog update or clean for the selected catalog
@param array $input

|Input    |Type   |Description                      |Optional|
|---------|-------|---------------------------------|-------:|
|'task'   |string |'add_to_catalog', 'clean_catalog'|NO      |
|'catalog'|integer|$catalog_id                      |NO      |

## update_from_tags

* MINIMUM_API_VERSION=400001

Update a single album, artist, song from the tag data
@param array $input

|Input |Type   |Description                    |Optional|
|------|-------|-------------------------------|-------:|
|'type'|string |'artist', 'album', 'song'      |NO      |
|'id'  |integer|$artist_id, $album_id, $song_id|NO      |

## get_art

* MINIMUM_API_VERSION=400001

Get an art image.
@param array $input

|Input |Type   |Description                                               |Optional|
|------|-------|----------------------------------------------------------|-------:|
|'id'  |integer|$object_id                                                |NO      |
|'type'|string |'song', 'artist', 'album', 'playlist', 'search', 'podcast'|NO      |

## download

* MINIMUM_API_VERSION=400001

Downloads a given media file. set format=raw to download the full file
@param array $input

|Input   |Type   |Description             |Optional|
|--------|-------|------------------------|-------:|
|'id'    |integer|$object_id              |NO      |
|'type'  |string |'song', 'podcast'       |NO      |
|'format'|string |'mp3', 'ogg', 'raw', etc|YES     |

## stream

* MINIMUM_API_VERSION=400001

Streams a given media file. Takes the file id in parameter with optional max bit rate, file format, time offset, size and estimate content length option.
@param array $input

|Input    |Type   |Description                |Optional|
|---------|-------|---------------------------|-------:|
|'id'     |integer|$object_id                 |NO      |
|'type'   |string |'song', 'podcast'          |NO      |
|'bitrate'|integer|max bitrate for transcoding|YES     |
|'format' |string |'mp3', 'ogg', 'raw', etc   |YES     |
|'offset' |integer|time offset in seconds     |YES     |
|'length' |string |'true', 'false'            |YES     |

## update_artist_info

* MINIMUM_API_VERSION=400001

Update artist information and fetch similar artists from last.fm
Make sure lastfm_api_key is set in your configuration file
@param array $input

|Input    |Type   |Description                |Optional|
|---------|-------|---------------------------|-------:|
|'id'     |integer|$artist_id                 |NO      |

## update_art

* MINIMUM_API_VERSION=400001

Updates a single album, artist, song running the gather_art process
Doesn't overwrite existing art by default.
@param array $input

|Input      |Type   |Description      |Optional|
|-----------|-------|-----------------|-------:|
|'id'       |integer|$object_id       |NO      |
|'type'     |string |'song', 'podcast'|NO      |
|'overwrite'|boolean|0, 1             |YES     |
