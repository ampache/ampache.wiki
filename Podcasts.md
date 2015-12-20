# Podcasts

# Subscribe configuration
Subscribe to external podcasts and automatically retrieve new episodes when available.

 * Enable `podcast` feature on ampache.cfg.php
 * Setup your system preferences for `Podcast: # episodes to download when new episodes are available` and `Podcast: # latest episodes to keep`
 * Create a new local catalog of type Podcast. Podcast episodes will be download into this catalog directory.
 * Subscribe to your Podcasts. Episodes will be downloaded automatically at catalog update, or manually using `Sync` action on targeted episodes.

# Provide podcasts
Artists, albums and subscribed podcasts can be exposed as a new podcast feed.
You just have to enable `use_rss` feature on ampache.cfg.php