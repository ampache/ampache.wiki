### I'm getting errors about memory limits being reached / out of memory?

The most common cause of memory issues is a file (or files) with corrupt or malformed tags.  Enable logging to find the file causing the issue.
This could also happen because your php setting memory limit is too low. You should check your php.ini `memory_limit` setting and maybe increase its value.

### I'm getting errors about execution time-outs?

Although Ampache uses `set_time_limit(0)` to attempt to override the PHP execution time limits during long-running processes such as cataloging and streaming, some PHP configurations do not allow runtime overrides. If possible you should update your PHP configuration and increase the global limits or enable run-time overrides. Don't panic if Ampache halts in the middle of a catalog action. You do not need to delete the catalog and start over, simply run the same process again and Ampache will pick up where it left off.

### Catalog update throw *Got a packet bigger than 'max_allowed_packet' bytes* sometimes when I gather album arts?

Ampache save cover art to the database. If your cover art has big size, MySQL query will fail because it exceed the maximal packet size allowed for query. You have to change the cover art to a smaller one, or increase *max_allowed_packet* setting in mysql settings.

### Albums with the same title are being displayed as a single album?

This is a known limitation; the alternative is for Various Artist albums to display as multiple albums, which is unacceptable. If your files are tagged with the correct year this will help cut down on the frequency of occurrence, but not 100%.  There is no way for Ampache to programmatically determine from the standard raw metadata whether "John Farnham, Greatest Hits, 1987" and "Richard Marx, Greatest Hits, 1987" are genuinely supposed to be separate albums or not, since ID3 (for instance) doesn't encode a concept of "Album Artist" which we could key on. Even if it did, it still wouldn't be 100%; I have seen cases where an album and an EP by the same title were released in the same year by the same artist.

All supported versions now have an additional constraint based on unique IDs from MusicBrainz metadata that will split them correctly if the albums were tagged using a tagger that writes the MBIDs to the file (such as [Picard](http://musicbrainz.org/doc/PicardTagger)).

### Is there any way to browse songs based on the underlying directory structure?

No. However, with the filename metadata source you can use the directory and filename structure as the authoritative metadata that's imported into Ampache's database, then browse it using the normal methods.

### I lost my admin password?

You can temporarily disable authentication and reset the password. To do this, you should modify two variables in config/ampache.cfg.php:

    use_auth = "false"
    default_auth_level = "admin"

Don't forget to change them back after you've used the admin panel to reset the password!

Another option is to create a new admin account using the [command line tools](CLI)

### Ampache / Ampache Doped, what is the difference?

Today, none.
Ampache Doped was a fork of Ampache during few months but was merged to Ampache in April 2014.