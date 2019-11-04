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
|'filter'|string                    |           |        |
|'value' |int, string, boolean, null|           |        |

## handshake

* MINIMUM_API_VERSION=380001

This is the function that handles verifying a new handshake Takes a timestamp, auth key, and username.

@param array $input
@return boolean

|Input      |Type   |Description|Optional|
|-----------|-------|-----------|-------:|
|'user'     |string |$username  |        |
|'auth'     |string |$passphrase|        |
|'timestamp'|integer|UNIXTIME() |        |
|'version'  |string |$version   |        |

## goodbye

* MINIMUM_API_VERSION=400001

Destroy a session using the auth parameter.

@param array $input

|Input |Type  |Description|Optional|
|------|------|-----------|-------:|
|'auth'|string|           |        |

## ping

* MINIMUM_API_VERSION=380001

This can be called without being authenticated, it is useful for determining if what the status of the server is, and what version it is running/compatible with
@param array $input

|Input |Type  |Description|Optional|
|------|------|-----------|-------:|
|'auth'|string|           |        |

## get_indexes

* MINIMUM_API_VERSION=400001

This takes a collection of inputs and returns ID + name for the object type
@param array $input
@return boolean

|Input   |Type   |Description                          |Optional|
|--------|-------|-------------------------------------|-------:|
|'type'  |string |'song', 'album', 'artist', 'playlist'|        |
|'filter'|string |                                     |YES     |
|'add'   |       |                                     |        |
|'update'|       |                                     |        |
|'offset'|integer|                                     |YES     |
|'limit' |integer|                                     |YES     |

## artists

* MINIMUM_API_VERSION=380001

This takes a collection of inputs and returns artist objects. This function is deprecated!
@param array $input

|Input    |Type|Description|Optional|
|---------|----|-----------|-------:|
|'filter' |    |           |        |
|'add'    |    |           |        |
|'update' |    |           |        |
|'offset' |    |           |        |
|'limit'  |    |           |        |
|'include'|    |           |        |

## artist

* MINIMUM_API_VERSION=380001

This returns a single artist based on the UID of said artist
@param array $input

|Input    |Type|Description|Optional|
|---------|----|-----------|-------:|
|'filter' |    |           |        |
|'include'|    |           |        |

## artist_albums

* MINIMUM_API_VERSION=380001

This returns the albums of an artist
@param array $input

|Input   |Type|Description|Optional|
|--------|----|-----------|-------:|
|'filter'|    |           |        |
|'offset'|    |           |        |
|'limit' |    |           |        |

## artist_songs

* MINIMUM_API_VERSION=380001

This returns the songs of the specified artist
@param array $input

|Input   |Type|Description|Optional|
|--------|----|-----------|-------:|
|'filter'|    |           |        |
|'offset'|    |           |        |
|'limit' |    |           |        |

## albums

* MINIMUM_API_VERSION=380001

This returns albums based on the provided search filters
@param array $input

|Input    |Type|Description|Optional|
|---------|----|-----------|-------:|
|'exact'  |    |           |        |
|'add'    |    |           |        |
|'update' |    |           |        |
|'filter' |    |           |        |
|'offset' |    |           |        |
|'limit'  |    |           |        |
|'include'|    |           |        |

## album

* MINIMUM_API_VERSION=380001

This returns a single album based on the UID provided
@param array $input

|Input    |Type|Description|Optional|
|---------|----|-----------|-------:|
|'filter' |    |           |        |
|'include'|    |           |        |

## album_songs

* MINIMUM_API_VERSION=380001

This returns the songs of a specified album
@param array $input

|Input   |Type|Description|Optional|
|--------|----|-----------|-------:|
|'filter'|    |           |        |
|'offset'|    |           |        |
|'limit' |    |           |        |

## tags

* MINIMUM_API_VERSION=380001

This returns the tags (Genres) based on the specified filter
@param array $input

|Input   |Type|Description|Optional|
|--------|----|-----------|-------:|
|'exact' |    |           |        |
|'filter'|    |           |        |
|'offset'|    |           |        |
|'limit' |    |           |        |

## tag

* MINIMUM_API_VERSION=380001

This returns a single tag based on UID
@param array $input

|Input   |Type|Description|Optional|
|--------|----|-----------|-------:|
|'filter'|    |           |        |

## tag_artists

* MINIMUM_API_VERSION=380001

This returns the artists associated with the tag in question as defined by the UID
@param array $input

|Input   |Type|Description|Optional|
|--------|----|-----------|-------:|
|'filter'|    |           |        |
|'offset'|    |           |        |
|'limit' |    |           |        |

## tag_albums

* MINIMUM_API_VERSION=380001

This returns the albums associated with the tag in question
@param array $input

|Input   |Type|Description|Optional|
|--------|----|-----------|-------:|
|'filter'|    |           |        |
|'offset'|    |           |        |
|'limit' |    |           |        |

## tag_songs

* MINIMUM_API_VERSION=380001

returns the songs for this tag
@param array $input

|Input   |Type|Description|Optional|
|--------|----|-----------|-------:|
|'filter'|    |           |        |
|'offset'|    |           |        |
|'limit' |    |           |        |

## songs

* MINIMUM_API_VERSION=380001

Returns songs based on the specified filter
@param array $input

|Input   |Type|Description|Optional|
|--------|----|-----------|-------:|
|'exact' |    |           |        |
|'add'   |    |           |        |
|'update'|    |           |        |
|'filter'|    |           |        |
|'offset'|    |           |        |
|'limit' |    |           |        |

## song

* MINIMUM_API_VERSION=380001

returns a single song
@param array $input

|Input   |Type|Description|Optional|
|--------|----|-----------|-------:|
|'filter'|    |           |        |

## url_to_song

* MINIMUM_API_VERSION=380001

This takes a url and returns the song object in question
@param array $input

|Input|Type|Description|Optional|
|-----|----|-----------|-------:|
|'url'|    |           |        |

## playlists

* MINIMUM_API_VERSION=380001

This returns playlists based on the specified filter
@param array $input

|Input   |Type|Description|Optional|
|--------|----|-----------|-------:|
|'exact' |    |           |        |
|'add'   |    |           |        |
|'update'|    |           |        |
|'filter'|    |           |        |
|'offset'|    |           |        |
|'limit' |    |           |        |

## playlist

* MINIMUM_API_VERSION=380001

This returns a single playlist
@param array $input

|Input   |Type|Description|Optional|
|--------|----|-----------|-------:|
|'filter'|    |           |        |

## playlist_songs

* MINIMUM_API_VERSION=380001

This returns the songs for a playlist
@param array $input

|Input   |Type|Description|Optional|
|--------|----|-----------|-------:|
|'filter'|    |           |        |
|'offset'|    |           |        |
|'limit' |    |           |        |

## playlist_create

* MINIMUM_API_VERSION=380001

This create a new playlist and return it
@param array $input

|Input |Type|Description|Optional|
|------|----|-----------|-------:|
|'name'|    |           |        |
|'type'|    |           |        |

## playlist_edit

* MINIMUM_API_VERSION=400001

This modifies name and type of a playlist
@param array $input

|Input   |Type|Description|Optional|
|--------|----|-----------|-------:|
|'name'  |    |           |        |
|'type'  |    |           |        |
|'filter'|    |           |        |

## playlist_delete

* MINIMUM_API_VERSION=380001

This deletes a playlist
@param array $input

|Input   |Type|Description|Optional|
|--------|----|-----------|-------:|
|'filter'|    |           |        |

## playlist_add_song

* MINIMUM_API_VERSION=380001

This adds a song to a playlist
@param array $input

|Input   |Type|Description|Optional|
|--------|----|-----------|-------:|
|'song'  |    |           |        |
|'filter'|    |           |        |

## playlist_remove_song

* MINIMUM_API_VERSION=380001
* CHANGED_IN_API_VERSION=400001

This remove a song from a playlist.
Previous versions required 'track' instead of 'song'.
@param array $input

|Input   |Type|Description|Optional|
|--------|----|-----------|-------:|
|'song'  |    |           |        |
|'filter'|    |           |        |

## search_songs

* MINIMUM_API_VERSION=380001

This searches the songs and returns... songs
@param array $input

|Input   |Type|Description|Optional|
|--------|----|-----------|-------:|
|'filter'|    |           |        |
|'offset'|    |           |        |
|'limit' |    |           |        |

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
|'exact' |    |           |        |
|'filter'|    |           |        |
|'offset'|    |           |        |
|'limit' |    |           |        |

## video

* MINIMUM_API_VERSION=380001

This returns a single video
@param array $input

|Input   |Type|Description|Optional|
|--------|----|-----------|-------:|
|'filter'|    |           |        |

## localplay

* MINIMUM_API_VERSION=380001

This is for controlling localplay
@param array $input

|Input    |Type|Description|Optional|
|---------|----|-----------|-------:|
|'command'|    |           |        |

## democratic

* MINIMUM_API_VERSION=380001

This is for controlling democratic play
@param array $input

|Input   |Type|Description|Optional|
|--------|----|-----------|-------:|
|'method'|    |           |        |
|'action'|    |           |        |
|'oid'   |    |           |        |

## stats

* MINIMUM_API_VERSION=380001
* CHANGED_IN_API_VERSION=400001

This gets library stats for different object types. When filter is null get some random items instead
@param array $input

|Input     |Type   |Description                                               |Optional|
|----------|-------|----------------------------------------------------------|-------:|
|'type'    |string |'song', 'album', 'artist'                                 |        |
|'filter'  |string |'newest', 'highest', 'frequent', 'recent', 'flagged', null|        |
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
|'username'|    |           |        |

## followers

* MINIMUM_API_VERSION=380001

This get an user followers
@param array $input

|Input     |Type|Description|Optional|
|----------|----|-----------|-------:|
|'username'|    |           |        |

## following

* MINIMUM_API_VERSION=380001

This get the user list followed by an user
@param array $input

|Input     |Type|Description|Optional|
|----------|----|-----------|-------:|
|'username'|    |           |        |

## toggle_follow

* MINIMUM_API_VERSION=380001

This follow/unfollow an user
@param array $input

|Input     |Type|Description|Optional|
|----------|----|-----------|-------:|
|'username'|    |           |        |

## last_shouts

* MINIMUM_API_VERSION=380001

This get the latest posted shouts
@param array $input

|Input     |Type|Description|Optional|
|----------|----|-----------|-------:|
|'username'|    |           |        |
|'limit'   |    |           |        |

## rate

* MINIMUM_API_VERSION=380001

This rates a library item
@param array $input

|Input   |Type|Description|Optional|
|--------|----|-----------|-------:|
|'type'  |    |           |        |
|'id'    |    |           |        |
|'rating'|    |           |        |

## flag

* MINIMUM_API_VERSION=400001

This flags a library item as a favorite

* Setting flag to true (1) will set the flag
* Setting flag to false (0) will remove the flag
@param array $input

|Input |Type   |Description               |Optional|
|------|-------|--------------------------|-------:|
|'type'|string |'song', 'album', 'artist' |        |
|'id'  |integer|$object_id                |        |
|'flag'|bool   |0, 1                      |        |

## record_play

* MINIMUM_API_VERSION=400001

Take a song_id and update the object_count and user_activity table with a play. This allows other sources to record play history to ampache
@param array $input

|Input   |Type   |Description|Optional|
|--------|-------|-----------|-------:|
|'id'    |integer|$object_id |        |
|'user'  |integer|$user_id   |        |
|'client'|string |$agent     |YES     |

## scrobble

* MINIMUM_API_VERSION=400001

Search for a song using text info and then record a play if found. This allows other sources to record play history to ampache
@param array $input

|Input       |Type   |Description |Optional|
|------------|-------|------------|-------:|
|'song'      |string |$song_name  |        |
|'artist'    |string |$artist_name|        |
|'album'     |string |$album_name |        |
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
|'username'|string |           |        |
|'limit'   |integer|           |        |
|'since'   |integer|UNIXTIME() |        |

## friends_timeline

* MINIMUM_API_VERSION=380001

This get current user friends timeline
@param array $input

|Input  |Type   |Description|Optional|
|-------|-------|-----------|-------:|
|'limit'|integer|           |        |
|'since'|integer|UNIXTIME() |        |

## catalog_action

* MINIMUM_API_VERSION=400001

Kick off a catalog update or clean for the selected catalog
@param array $input

|Input    |Type   |Description                      |Optional|
|---------|-------|---------------------------------|-------:|
|'task'   |string |'add_to_catalog', 'clean_catalog'|        |
|'catalog'|integer|$catalog_id                      |        |

## update_from_tags

* MINIMUM_API_VERSION=400001

Update a single album, artist, song from the tag data
@param array $input

|Input |Type   |Description                    |Optional|
|------|-------|-------------------------------|-------:|
|'type'|string |'artist', 'album', 'song'      |        |
|'id'  |integer|$artist_id, $album_id, $song_id|        |
