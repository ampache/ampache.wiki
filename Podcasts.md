# Podcasts

## Subscribe Configuration

Subscribe to external podcasts and automatically retrieve new episodes when available.

* Enable podcast in `ampache.cfg.php` by setting `podcast` to `true`.

* In Ampache, setup your system preferences (in Admin > Server config > System > Podcast) for episodes to download when new episodes are available and latest episodes to keep.

* Create a new local catalog **of type podcast**. Podcast episodes will be download into this catalog directory. Thus, the path to this catalog **must be writable by the PHP user**.

* Subscribe to your podcasts. The episodes will be downloaded automatically at catalog update, or manually when using the "sync" action on targeted episodes.

## Provide podcasts

Artists, albums and subscribed podcasts can be exposed as a new podcast feed.
You just have to enable `use_rss` feature on ampache.cfg.php