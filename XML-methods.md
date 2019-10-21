# API Class

## Current Version

* Master 380001
* Develop 400001

## set_filter

* MINIMUM_API_VERSION=380001

This is a play on the browse function, it's different as we expose the filters in a slightly different and vastly simpler way to the end users--so we have to do a little extra work to make them work internally.

### Parameters

@param array $input
@return boolean

* $input['filter'] = (string)
* $input['value']  = (int|string|boolean|null)

## handshake

* MINIMUM_API_VERSION=380001

This is the function that handles verifying a new handshake Takes a timestamp, auth key, and username.

### Parameters

@param array $input
@return boolean

* $input['user']      = (string) $username
* $input['auth']      = (string) $passphrase
* $input['timestamp'] = (int) UNIXTIME()
* $input['version']   = (string) $version

## goodbye

* MINIMUM_API_VERSION=400001

Destroy a session using the auth parameter.

### Parameters

@param array $input

* $input['auth'] = (string)

## ping

* MINIMUM_API_VERSION=380001

This can be called without being authenticated, it is useful for determining if what the status of the server is, and what version it is running/compatible with

### Parameters

@param array $input

* $input['auth'] = (string)

## get_indexes

* MINIMUM_API_VERSION=400001

This takes a collection of inputs and returns ID + name for the object type

### Parameters

@param array $input
@return boolean

* $input['type']     = (string) 'song'|'album'|'artist'|'playlist'
* $input['filter']   = (string)  //optional
* $input['add']
* $input['update']
* $input['offset']   = (integer) //optional
* $input['limit']    = (integer) //optional

## artists

* MINIMUM_API_VERSION=380001

This takes a collection of inputs and returns artist objects. This function is deprecated!

### Parameters

@param array $input

* $input['filter']
* $input['add']
* $input['update']
* $input['offset']
* $input['limit']
* $input['include']

## artist

* MINIMUM_API_VERSION=380001

This returns a single artist based on the UID of said artist

### Parameters

@param array $input

* $input['filter']
* $input['include']

## artist_albums

* MINIMUM_API_VERSION=380001

This returns the albums of an artist

### Parameters

@param array $input

* $input['filter']
* $input['offset']
* $input['limit']

## artist_songs

* MINIMUM_API_VERSION=380001

This returns the songs of the specified artist

### Parameters

@param array $input

* $input['filter']
* $input['offset']
* $input['limit']

## albums

* MINIMUM_API_VERSION=380001

This returns albums based on the provided search filters

### Parameters

@param array $input

* $input['exact']
* $input['add']
* $input['update']
* $input['filter']
* $input['offset']
* $input['limit']
* $input['include']

## album

* MINIMUM_API_VERSION=380001

This returns a single album based on the UID provided

### Parameters

@param array $input

* $input['filter']
* $input['include']

## album_songs

* MINIMUM_API_VERSION=380001

This returns the songs of a specified album

### Parameters

@param array $input

* $input['filter']
* $input['offset']
* $input['limit']

## tags

* MINIMUM_API_VERSION=380001

This returns the tags (Genres) based on the specified filter

### Parameters

@param array $input

* $input['exact']
* $input['filter']
* $input['offset']
* $input['limit']

## tag

* MINIMUM_API_VERSION=380001

This returns a single tag based on UID

### Parameters

@param array $input

* $input['filter']

## tag_artists

* MINIMUM_API_VERSION=380001

This returns the artists associated with the tag in question as defined by the UID

### Parameters

@param array $input

* $input['filter']
* $input['offset']
* $input['limit']

## tag_albums

* MINIMUM_API_VERSION=380001

This returns the albums associated with the tag in question

### Parameters

@param array $input

* $input['filter']
* $input['offset']
* $input['limit']

## tag_songs

* MINIMUM_API_VERSION=380001

returns the songs for this tag

### Parameters

@param array $input

* $input['filter']
* $input['offset']
* $input['limit']

## songs

* MINIMUM_API_VERSION=380001

Returns songs based on the specified filter

### Parameters

@param array $input

* $input['exact']
* $input['add']
* $input['update']
* $input['filter']
* $input['offset']
* $input['limit']

## song

* MINIMUM_API_VERSION=380001

returns a single song

### Parameters

@param array $input

* $input['filter']

## url_to_song

* MINIMUM_API_VERSION=380001

This takes a url and returns the song object in question

### Parameters

@param array $input

* $input['url']

## playlists

* MINIMUM_API_VERSION=380001

This returns playlists based on the specified filter

### Parameters

@param array $input

* $input['exact']
* $input['add']
* $input['update']
* $input['filter']
* $input['offset']
* $input['limit']

## playlist

* MINIMUM_API_VERSION=380001

This returns a single playlist

### Parameters

@param array $input

* $input['filter']

## playlist_songs

* MINIMUM_API_VERSION=380001

This returns the songs for a playlist

### Parameters

@param array $input

* $input['filter']
* $input['offset']
* $input['limit']

## playlist_create

* MINIMUM_API_VERSION=380001

This create a new playlist and return it

### Parameters

@param array $input

* $input['name']
* $input['type']

## playlist_edit

* MINIMUM_API_VERSION=400001

This modifies name and type of a playlist

### Parameters

@param array $input

* $input['name']
* $input['type']
* $input['filter']

## playlist_delete

* MINIMUM_API_VERSION=380001

This deletes a playlist

### Parameters

@param array $input

* $input['filter']

## playlist_add_song

* MINIMUM_API_VERSION=380001

This adds a song to a playlist

### Parameters

@param array $input

* $input['song']
* $input['filter']

## playlist_remove_song

* MINIMUM_API_VERSION=380001
* CHANGED_IN_API_VERSION=400001

This remove a song from a playlist.
Previous versions required 'track' instead of 'song'.

### Parameters

@param array $input

* $input['song']
* $input['filter']

## search_songs

* MINIMUM_API_VERSION=380001

This searches the songs and returns... songs

### Parameters

@param array $input

* $input['filter']
* $input['offset']
* $input['limit']

## advanced_search

* MINIMUM_API_VERSION=380001

Perform an advanced search given passed rules

### Parameters

@param array $input

## videos

* MINIMUM_API_VERSION=380001

This returns video objects!

### Parameters

@param array $input

* $input['exact']
* $input['filter']
* $input['offset']
* $input['limit']

## video

* MINIMUM_API_VERSION=380001

This returns a single video

### Parameters

@param array $input

* $input['filter']

## localplay

* MINIMUM_API_VERSION=380001

This is for controlling localplay

### Parameters

@param array $input

* $input['command']

## democratic

* MINIMUM_API_VERSION=380001

This is for controlling democratic play

### Parameters

@param array $input

* $input['method']
* $input['action']
* $input['oid']

## stats

* MINIMUM_API_VERSION=380001
* CHANGED_IN_API_VERSION=400001

This gets library stats for different object types. When filter is null get some random items instead

### Parameters

@param array $input

* $input['type']     = (string) 'song'|'album'|'artist'
* $input['filter']   = (string) 'newest'|'highest'|'frequent'|'recent'|'flagged'|null
* $input['offset']   = (integer) //optional
* $input['limit']    = (integer) //optional
* $input['user_id']  = (integer) //optional
* $input['username'] = (string) //optional

## user

* MINIMUM_API_VERSION=380001

This get an user public information

### Parameters

@param array $input

* $input['username']

## followers

* MINIMUM_API_VERSION=380001

This get an user followers

### Parameters

@param array $input

* $input['username']

## following

* MINIMUM_API_VERSION=380001

This get the user list followed by an user

### Parameters

@param array $input

* $input['username']

## toggle_follow

* MINIMUM_API_VERSION=380001

This follow/unfollow an user

* $input['username']

### Parameters

@param array $input

## last_shouts

* MINIMUM_API_VERSION=380001

This get the latest posted shouts

### Parameters

@param array $input

* $input['username']
* $input['limit']

## rate

* MINIMUM_API_VERSION=380001

This rates a library item

### Parameters

@param array $input

* $input['type']
* $input['id'];
* $input['rating']

## flag

* MINIMUM_API_VERSION=400001

This flags a library item as a favorite

* Setting flag to true (1) will set the flag
* Setting flag to false (0) will remove the flag

### Parameters

@param array $input

* $input['type'] = (string) 'song'|'album'|'artist'
* $input['id']   = (int) $object_id
* $input['flag'] = (bool) 0|1)

## record_play

* MINIMUM_API_VERSION=400001

Take a song_id and update the object_count and user_activity table with a play. This allows other sources to record play history to ampache

### Parameters

@param array $input

* $input['id']     = (int) $object_id
* $input['user']   = (int) $user_id
* $input['client'] = (string) $agent (optional)

## scrobble

* MINIMUM_API_VERSION=400001

Search for a song using text info and then record a play if found. This allows other sources to record play history to ampache

### Parameters

@param array $input
* $input['song']       = (string) $song_name
* $input['artist']     = (string) $artist_name
* $input['album']      = (string) $album_name
* $input['songmbid']   = (string) $song_mbid //optional
* $input['artistmbid'] = (string) $artist_mbid //optional
* $input['albummbid']  = (string) $album_mbid //optional
* $input['date']       = (int) UNIXTIME() //optional
* $input['client']     = (string) $agent //optional)

## timeline

* MINIMUM_API_VERSION=380001

This get an user timeline

### Parameters

@param array $input

* $input['username'] = (string)
* $input['limit']    = (int)
* $input['since']    = (int) UNIXTIME()

## friends_timeline

* MINIMUM_API_VERSION=380001

This get current user friends timeline

### Parameters

@param array $input

* $input['limit']    = (int)
* $input['since']    = (int) UNIXTIME()

## catalog_action

* MINIMUM_API_VERSION=400001

Kick off a catalog update or clean for the selected catalog

### Parameters

@param array $input

* $input['task']    = (string) 'add_to_catalog'|'clean_catalog'
* $input['catalog'] = (int) $catalog_id

 ## update_from_tags

* MINIMUM_API_VERSION=400001

Update a single album, artist, song from the tag data

### Parameters

@param array $input

* $input['type'] = (string) 'artist'|'album'|'song'
* $input['id']   = (int) $artist_id, $album_id, $song_id
