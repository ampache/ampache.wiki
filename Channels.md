# Channels

**WARNING** Channels have been removed from develop. Check out the [alternatives](https://github.com/ampache/ampache/wiki/Ampache-Icecast-and-Liquidsoap)
You might also just like to use Random/Democratic play.

Channels are running server-side and never stop if *random* or *loop* parameters are enabled. Based on existing Ampache playlists and Icecast compatible, it's a good way to play the same non-stop music to several third party applications / clients, without any additional server software requirement.

## Limitations

MP3 or OGG streams only.

**Channels will be removed in Ampache 6.0.0**

The quality of channels has been an ongoing issue that makes them just simply not good enough for ongoing use.

PHP is not very well suited for broadcasting. If you attempt to serve hundreds of listeners we would recommend to use a real [Icecast](http://icecast.org) server. See [Ampache, Icecast & Liquidsoap](https://github.com/ampache/ampache/wiki/Ampache-Icecast-and-Liquidsoap).

## Ampache Configuration

To create a unique stream, [transcoding](Transcoding) must be setup and the target format must be configured as 'allowed' in the cfg file.

Then edit config/ampache.cfg.php according to these settings:

```INI
channel = true
```

## Create a channel

* First, create a new playlist* with the music you want on it.
* Then on the playlist details, choose to `Create channel` and configure according to the parameter list bellow:
  * *Name*: The channel name that wil be displayed on Ampache and third-party applications
  * *Description*: the channel description
  * *URL*: public stream url access. You should keep the default value if Apache htaccess is setup correctly during the installation process.
  * *Interface*: the channel will listen on a network interface. It is recommended to listen to the local interface / loopback and to use the public stream url for external access.
  * *Port*: the channel listening port. Because each channel is running independently, a different port is required for each one. The port should be automatically incremented.
  * *Authentication Required*: require authentication to access the channels public url
  * *Random*: play songs in random order
  * *Loop*: when the associated playlist reaches the end, start it again from the beginning
  * *Max Listeners*: maximum allowed listeners on the same time
  * *Stream type*: the stream format (= transcode output)
  * *Bitrate*: the stream bitrate

* A smart playlist built on a remote catalog is not recommended because it will lack full functionality.

## Start a channel

Channels can be started and stopped from the web interface, on the *Channels* page. This could require additional web server permissions to run shell applications from php.

You can also start the channel from your terminal using `php bin/channel_run.inc -c 1 > /dev/null &` where *1* is the channel identifier to start.

If you need more help you can also [run your channel as a service](https://github.com/ampache/ampache/wiki/channel-systemd) using a systemd unit file.

## Access your channel

You can cheat around some of the channel limitations by adding it as a radio station
![image](https://user-images.githubusercontent.com/1305249/70679985-7dfada80-1ce2-11ea-8631-0ba512ee0a09.png)

## Check the status of your channel

There is a generated status page while the channel is running similar to Icecast.

The link to access this is:
```
https://%Server%/channel/%ChannelID%/status.xsl
```
![image](https://user-images.githubusercontent.com/1305249/70679866-34aa8b00-1ce2-11ea-99fa-a2a54e777a68.png)