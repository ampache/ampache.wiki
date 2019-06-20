# API Class

## Current Version 

* Master 380001
* Develop 400001

## set_filter

* MINIMUM_API_VERSION=380001

This is a play on the browse function, it's different as we expose the filters in a slightly different and vastly simpler way to the end users--so we have to do a little extra work to make them work internally.

### Parameters

* @param string $filter
* @param integer|string|boolean|null $value
* @return boolean

## handshake

* MINIMUM_API_VERSION=380001

This is the function that handles verifying a new handshake Takes a timestamp, auth key, and username.

### Parameters

* @param array
* @return boolean

## ping

* MINIMUM_API_VERSION=380001

This can be called without being authenticated, it is useful for determining if what the status of the server is, and what version it is running/compatible with

### Parameters

* @param array $input

## artists

* MINIMUM_API_VERSION=380001

This takes a collection of inputs and returns artist objects. This function is deprecated!

### Parameters

* @param array $input

## artist

* MINIMUM_API_VERSION=380001

This returns a single artist based on the UID of said artist

### Parameters

* @param array $input

## artist_albums

* MINIMUM_API_VERSION=380001

This returns the albums of an artist

### Parameters

* @param array $input

## artist_songs

* MINIMUM_API_VERSION=380001

This returns the songs of the specified artist

### Parameters

* @param array $input

## albums

* MINIMUM_API_VERSION=380001

This returns albums based on the provided search filters

### Parameters

* @param array $input

## album

* MINIMUM_API_VERSION=380001

This returns a single album based on the UID provided

### Parameters

* @param array $input

## album_songs

* MINIMUM_API_VERSION=380001

This returns the songs of a specified album

### Parameters

* @param array $input

## tags

* MINIMUM_API_VERSION=380001

This returns the tags (Genres) based on the specified filter

### Parameters

* @param array $input

## tag

* MINIMUM_API_VERSION=380001

This returns a single tag based on UID

### Parameters

* @param array $input

## tag_artists

* MINIMUM_API_VERSION=380001

This returns the artists associated with the tag in question as defined by the UID

### Parameters

* @param array $input

## tag_albums

* MINIMUM_API_VERSION=380001

This returns the albums associated with the tag in question

### Parameters

* @param array $input

## tag_songs

* MINIMUM_API_VERSION=380001

returns the songs for this tag

### Parameters

* @param array $input

## songs

* MINIMUM_API_VERSION=380001

Returns songs based on the specified filter

### Parameters

* @param array $input

## song

* MINIMUM_API_VERSION=380001

returns a single song

### Parameters

* @param array $input

## url_to_song

* MINIMUM_API_VERSION=380001

This takes a url and returns the song object in question

### Parameters

* @param array $input

## playlists

* MINIMUM_API_VERSION=380001

This returns playlists based on the specified filter

### Parameters

* @param array $input

## playlist

* MINIMUM_API_VERSION=380001

This returns a single playlist

### Parameters

* @param array $input

## playlist_songs

* MINIMUM_API_VERSION=380001

This returns the songs for a playlist

### Parameters

* @param array $input

## playlist_create

* MINIMUM_API_VERSION=380001

This create a new playlist and return it

### Parameters

* @param array $input

## playlist_edit

* MINIMUM_API_VERSION=400001

This modifies name and type of playlist

### Parameters

* @param array $input

## playlist_delete

* MINIMUM_API_VERSION=380001

This delete a playlist

### Parameters

* @param array $input

## playlist_add_song

* MINIMUM_API_VERSION=380001

This add a song to a playlist

### Parameters

* @param array $input

## playlist_remove_song

* MINIMUM_API_VERSION=380001

This remove a song from a playlist

### Parameters

* @param array $input

## search_songs

* MINIMUM_API_VERSION=380001

This searches the songs and returns... songs

### Parameters

* @param array $input

## advanced_search

* MINIMUM_API_VERSION=380001

Perform an advanced search given passed rules

### Parameters

* @param array $input

## videos

* MINIMUM_API_VERSION=380001

This returns video objects!

### Parameters

* @param array $input

## video

* MINIMUM_API_VERSION=380001

This returns a single video

### Parameters

* @param array $input

## localplay

* MINIMUM_API_VERSION=380001

This is for controlling localplay

### Parameters

* @param array $input

## democratic

* MINIMUM_API_VERSION=380001

This is for controlling democratic play

### Parameters

* @param array $input

## stats

* MINIMUM_API_VERSION=380001
* CHANGED_IN_API_VERSION=400001

This gets library stats for different object types. When filter is null get some random items instead

### Parameters

* type     = (string) 'song'|'album'|'artist'
* filter   = (string) 'newest'|'highest'|'frequent'|'recent'|'flagged'|null
* offset   = (integer) //optional
* limit    = (integer) //optional
* user_id  = (integer) //optional
* username = (string) DEPRECIATED 400001

## user

* MINIMUM_API_VERSION=380001

This get an user public information

### Parameters

* @param array $input

## followers

* MINIMUM_API_VERSION=380001

This get an user followers

### Parameters

* @param array $input

## following

* MINIMUM_API_VERSION=380001

This get the user list followed by an user

### Parameters

* @param array $input

## toggle_follow

* MINIMUM_API_VERSION=380001

This follow/unfollow an user

### Parameters

* @param array $input

## last_shouts

* MINIMUM_API_VERSION=380001

This get the latest posted shouts

### Parameters

* @param array $input

## rate

* MINIMUM_API_VERSION=380001

This rates a library item

### Parameters

* @param array $input

## flag

* MINIMUM_API_VERSION=400001

This flags a library item as a favorite

* Setting flag to true (1) will set the flag
* Setting flag to false (0) will remove the flag

### Parameters

* type = (string) 'song'|'album'|'artist'
* id   = (int) $object_id
* flag = (bool) 0|1)\

## record_play

* MINIMUM_API_VERSION=400001

Take a song_id and update the object_count and user_activity table with a play This allows other sources to record play history to ampache

### Parameters

* id     = (int) $object_id
* user   = (int) $user_id
* client = (string) $agent (optional))

## timeline

* MINIMUM_API_VERSION=380001

This get an user timeline

### Parameters

* @param array $input

## friends_timeline

* MINIMUM_API_VERSION=380001

This get current user friends timeline

### Parameters

* @param array $input

## catalog_action

* MINIMUM_API_VERSION=400001

Kick off a catalog update or clean for the selected catalog

### Parameters

* task    = (string) 'add_to_catalog'|'clean_catalog'
* catalog = (int) $catalog_id