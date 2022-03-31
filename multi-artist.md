# Ampache with Multi Artist support

Ampache 5.3.0 will include support for connecting multiple artist objects to a single song or album.

We rely on 3 tags right now. ([picard-docs](https://picard-docs.musicbrainz.org/downloads/MusicBrainz_Picard_Tag_Map.html))

    Artists: Array of Artist names that are looked up and matched to Song Artist (Ignored if count is the same as MusicBrainz Artist ID)
    MusicBrainz Artist ID: Array of MBID values that denote Song Artist
    MusicBrainz Release Artist ID: Array of MBID values that denote Album Artist

If these are not arrays, we try to split and create arrays to do the lookups The reason the regular artist and albumartist tags are ignored (for now) is due to how awful these fields can be. If you don't use these tags nothing will change and will function as normal.

To do a full catalog verify, disable `catalog_verify_by_time` in your config file.

![image](https://user-images.githubusercontent.com/1305249/160990392-858854f1-0258-480e-892e-2c5305eb86d1.png)

## Issues

You might notice some of your old artists will still have the wrong name after updating.

![image](https://user-images.githubusercontent.com/1305249/160987422-4033368c-070d-44e1-92c3-8925e325b282.png)

You might also find some that look a bit odd with incorrect or extended names.

![image](https://user-images.githubusercontent.com/1305249/160988772-95aea854-9d2a-4389-91c4-1ac70820e104.png)

The decision was made to not update these object automatically to make sure these objects are updated on your terms as a catalog manager.

There are now multiple options for you to resolve these issues.

### Edit the artist manually

![image](https://user-images.githubusercontent.com/1305249/160989174-e952b93d-12ae-43ee-bea5-e634d9f18bc8.png)

### Update from MusicBrainz

This option is available to Catalog Manager and higher permissions

![image](https://user-images.githubusercontent.com/1305249/160989328-f2decb14-7b7e-4ecb-a432-a1280a32410a.png)

This function will use the MusicBrainz Plugin to update Name, Place Formed and Year Formed

![image](https://user-images.githubusercontent.com/1305249/160989664-649765d2-0978-4184-adfc-66315cf0525d.png)

### Update from MusicBrainz, Last.FM and TheAudioDB using the CLI

You can update even more details using the CLI

```shell
bin/cli run:updateCatalog -u
```

This will load all the external metadata plugins that are enabled and sync data with the local artist objects