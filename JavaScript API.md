##HTML page embedding
```
<object type="application/x-chimera-plugin" width="320" height="240">
<param name="debug" value="false" />
</object>
```
*Parameters:*
* `qml`:
* `qmlsrc`: qml source url.
* `autoplay`, `autostart`: Specifies whether the plugin starts playing on load. Default: 'true'.
* `allowfullscreen`, `allowfullscreen`, `allow-fullscreen`, `fullscreenenabled`, `fullscreen-enabled`: Specifies whether the user can switch into fullscreen mode. Default: 'true'.
* `bgcolor`: Specifies the background color of the video player. Default: '#000000'.
* `network-caching`: Specifies ñaching value for network resources, in milliseconds.
* `mute`: Specifies whether the audio volume is initially muted. Default: 'false'.
* `loop`, `autoloop`: Specifies whether the video loops on end. Default: 'false'.
* `target`, `mrl`, `filename`, `src`: Specifies the source location of the media to load.
* `adjust-filter`: Specifies whether 'adjust' video filter is enabled (same as libvlc '--video-filter=adjust' option). Default: 'false'.
* `marquee-filter`: Specifies whether 'marquee' filter is enabled (same as libvlc '--sub-filter=marq' option). Default: 'false'.
* `logo-filter`: Specifies whether 'logo' filter is enabled (same as libvlc '--sub-filter=logo' option). Default: 'false'.
* `debug`: Specifies whether debug mode is enabled (same as libvlc '--vvv' option). Default: 'false'.
* `use-proxy`: Specifies whether http proxy setting from browser will be used. Default: 'true'.

##Root object

*Read only attributes:*
* `.NothingSpecial`
* `.Opening`
* `.Buffering`
* `.Playing`
* `.Paused`
* `.Stopped`
* `.Ended`
* `.Error`

*Read only properties:*
* `.version`: returns plugin version.
* `.vlcVersion`: returns libvlc version.
* `.playing`
* `.length`
* `.state`: returns current state.
* `.qmlError`

*Read/write properties:*
* `.qml`
* `.position`
* `.time`
* `.volume`
* `.bgcolor`
* `.fullscreen`

*Methods:*
* `.play( mrl )`
* `.pause()`
* `.togglePause()`
* `.stop()`
* `.toggleMute()`
* `.toggleFullscreen()`
* `.emitJsMessage( message )`

*Events:*
* `.MediaPlayerMediaChanged`
* `.MediaPlayerNothingSpecial`: vlc is in idle state doing nothing but waiting for a command to be issued.
* `.MediaPlayerOpening`: vlc is opening an media resource locator (MRL).
* `.MediaPlayerBuffering( percents )`: vlc is buffering.
* `.MediaPlayerPlaying`: vlc is playing a media.
* `.MediaPlayerPaused`: vlc is in paused state.
* `.MediaPlayerForward`: vlc is fastforwarding through the media (works only when an input supports forward playback).
* `.MediaPlayerBackward`: vlc is going backwards through the media (works only when an input supports backwards playback).
* `.MediaPlayerEncounteredError`: vlc has encountered an error and is unable to continue.
* `.MediaPlayerEndReached`: vlc has reached the end of current playlist.
* `.MediaPlayerStopped`:
* `.MediaPlayerTimeChanged( seconds )`: time has changed.
* `.MediaPlayerPositionChanged( position )`: media position has changed.
* `.MediaPlayerSeekableChanged( seekable )`: media seekable flag has changed.
* `.MediaPlayerPausableChanged( pausable )`: media pausable flag has changed.
* `.MediaPlayerLengthChanged`
* `.QmlMessage`

*Subobjects:*
* `.input`: Access input properties.
* `.video`: Access video properties.
* `.audio`: Access audio properties.
* `.subtitle`: Access subtitle properties.
* `.playlist`: Access playlist properties.
* `.mediaDescription`: Access current media info properties.

##Input object

*Read only properties:*
* `.input.length`: length of the input file in number of milliseconds. 0 is returned for 'live' streams or clips whose length cannot be determined by VLC. It returns -1 if no input is playing. 
* `.input.fps`: frames per second returned as a float (typically 60.0, 50.0, 23.976, etc...).
* `.input.hasVout`: a boolean that returns true when the video is being displayed, it returns false when video is not displayed.
* `.input.state`: returns current state.

*Read/write properties:*
* `.input.position`: normalized position in multimedia stream item given as a float value between [0.0 - 1.0].
* `.input.time`: the absolute position in time given in milliseconds, this property can be used to seek through the stream.
* `.input.rate`: input speed given as float (1.0 for normal speed, 0.5 for half speed, 2.0 for twice as fast, etc.).

##Video object

*Read only properties:*
* `.video.width`: returns the horizontal size of the video.
* `.video.height`: returns the vertical size of the video.
* `.video.count`

*Read/write properties:*
* `.video.track`:
* `.video.aspectRatio`: get and set the aspect ratio to use in the video screen. The property takes a string as input value. Typical values are: '1:1', '4:3', '16:9', '16:10', '221:100' and '5:4'. 
* `.video.crop`:
* `.video.contrast`:
* `.video.brightness`:
* `.video.hue`:
* `.video.saturation`:
* `.video.gamma`:
* `.video.teletext`: get and set teletext page to show on the video stream. This will only work if a teletext elementary stream is available in the video stream. The property takes an integer as input value [0..999] for indicating the teletext page to view, setting the value to 0 means hide teletext. On error it will return -1.
* `.video.fullscreen`: when set to true the video will be displayed in fullscreen mode, when set to false the video will be shown inside the video output size.

  *note*: contrast/brightness/hue/saturation/gamma is valid only with adjust-filter=true startup option.

*Methods:*
* `.video.toggleTeletext()`: toggle the teletext page to overlay transparent or not, based on the previous setting.
* `.video.toggleFullscreen()`: toggle the fullscreen mode based on the previous setting.

*Subobjects:*
* `.video.marquee`: Access marquee video filter properties.
* `.video.logo`: Access logo video filter properties.
* `.video.deinterlace`:

##Marquee Object

*Read/write properties:*
* `.video.marquee.text`: display my text on the screen.
* `.video.marquee.color`: change the text color. val is the new color to use (WHITE=0x000000, BLACK=0xFFFFFF, RED=0xFF0000, GREEN=0x00FF00, BLUE=0x0000FF...).
* `.video.marquee.opacity`: change the text opacity, val is defined from 0 (completely transparent) to 255 (completely opaque).
* `.video.marquee.position`: change the text position ('center', 'left', 'right', 'top', 'top-left', 'top-right', 'bottom', 'bottom-left', 'bottom-right').
* `.video.marquee.refresh`: change the marquee refresh period.
* `.video.marquee.size`: val define the new size for the text displayed on the screen. If the text is bigger than the screen then the text is not displayed.
* `.video.marquee.timeout`: change the timeout value. val is defined in ms, but 0 value correspond to unlimited.
* `.video.marquee.x`: change text abscissa.
* `.video.marquee.y`: change text ordinate.

*Methods:*
* `.video.marquee.enable()`: enable marquee filter.
* `.video.marquee.disable()`: disable marquee filter.

##Logo Object

*Read/write properties:*
* `.video.logo.position`: change the text position ('center', 'left', 'right', 'top', 'top-left', 'top-right', 'bottom', 'bottom-left', 'bottom-right').
* `.video.logo.opacity`: change the picture opacity, val is defined from 0 (completely transparent) to 255 (completely opaque).
* `.video.logo.delay`: display each picture for a duration of 1000 ms (default) before displaying the next picture.
* `.video.logo.repeat`: number of loops for picture animation (-1=continuous, 0=disabled, n=n-times). The default is -1 (continuous).
* `.video.logo.x`: change the x-offset for displaying the picture counting from top-left on the screen.
* `.video.logo.y`: change the y-offset for displaying the picture counting from top-left on the screen.

*Methods:*
* `.video.logo.enable()`: enable logo video filter.
* `.video.logo.disable()`: disable logo video filter.
* `.video.logo.file('file.png')`: display my file.png as logo on the screen.

##Deinterlace Object

*Methods:*
* `.video.deinterlace.enable( 'mode' )`: enable deinterlacing with 'mode'. You can enable it with 'blend', 'bob', 'discard', 'linear', 'mean', 'x', 'yadif' or 'yadif2x' mode. Enabling too soon deinterlacing may cause some problems. You have to wait that all variable are available before enabling it.
* `.video.deinterlace.disable()`: disable deinterlacing.

##Audio object

*Read only attributes:*
* `.audio.Error`
* `.audio.Stereo`
* `.audio.ReverseStereo`
* `.audio.Left`
* `.audio.Right`
* `.audio.Dolby`

*Read only properties:*
* `.audio.count`: returns the number of audio track available.

*Read/write properties:*
* `.audio.track`: a value between [1-65535] which indicates the audio track to play or that is playing. a value of 0 means the audio is/will be disabled.
* `.audio.mute`: boolean value to mute and unmute the audio.
* `.audio.volume`: a value between [0-200] which indicates a percentage of the volume.
* `.audio.channel`: integer value between [1-5] that indicates which audio channel mode is used.

*Methods:*
* `.audio.toggleMute()`: boolean toggle that mutes and unmutes the audio based upon the previous state.
* `.audio.description(i)`: give the i-th audio track name. 0 corresponds to disable and 1 to the first audio track.

##Subtitle object

*Read only properties:*
* `.subtitle.count`: returns the number of subtitle available.

*Read/write properties:*
* `.subtitle.track`: get and set the subtitle track to show on the video screen. The property takes an integer as input value [1..65535]. If subtitle track is set to 0, the subtitles will be disabled. If set to a value outside the current subtitle tracks range, then it will return -1.

*Methods:*
* `.subtitle.description(i)`: give the i-th subtitle name. 0 correspond to disable and 1 to the first subtitle.

##Subtitle object

*Read only properties:*
* `.subtitle.count`: returns the number of subtitle available.

*Read/write properties:*
* `.subtitle.track`: get and set the subtitle track to show on the video screen. The property takes an integer as input value [1..65535]. If subtitle track is set to 0, the subtitles will be disabled. If set to a value outside the current subtitle tracks range, then it will return -1.

*Methods:*
* `.subtitle.description(i)`: give the i-th subtitle name. 0 correspond to disable and 1 to the first subtitle.

##Playlist object

*Read only attributes:*
* `.playlist.Normal`: play till last item.
* `.playlist.Loop`: infinite repeat all items.
* `.playlist.Single`: play current playlist item and stop.

*Read only properties:*
* `.playlist.itemCount`: number that returns the amount of items currently in the playlist.
* `.playlist.isPlaying`: a boolean that returns true if the current playlist item is playing and false when it is not playing.
* `.playlist.currentItem`: returns current item index.

*Read/write properties:*
* `.playlist.mode`: playlist mode.

*Methods:*
* `.playlist.add(mrl)`: add a playlist item.
* `.playlist.addWithOptions(mrl, options)`: add a playlist item with options.
* `.playlist.play()`: start playing the current playlist item.
* `.playlist.playItem(i)`: start playing the item whose identifier is i.
* `.playlist.pause()`:
* `.playlist.togglePause()`: toggle the pause state for the current playlist item.
* `.playlist.stop()`: stop playing the current playlist item.
* `.playlist.next()`: iterate to the next playlist item.
* `.playlist.prev()`: iterate to the previous playlist item.
* `.playlist.clear()`: empty the current playlist, all items will be deleted from the playlist.
* `.playlist.removeItem(i)`: remove the item from playlist whose identifier is i.

*Subobjects:*
* `.playlist.items`: return the playlist items collection.

##Playlist items object

*Read only properties:*
* `.playlist.items.count`: number of items currently in the playlist.

*Methods:*
* `.playlist.items.clear()`: empty the current playlist, all items will be deleted from the playlist.
* `.playlist.items.remove(i)`: remove the item whose identifier is i from playlist.
* `.playlist.items[i]`: return MediaDescription object for i-th item.

##MediaDescription Object

*Read only properties:*
* `.mediaDescription.artist`: returns artist meta information field.
* `.mediaDescription.genre`: returns genre meta information field.
* `.mediaDescription.copyright`: returns copyright meta information field.
* `.mediaDescription.album`: returns album meta information field.
* `.mediaDescription.trackNumber`: returns trackNumber meta information field.
* `.mediaDescription.description`: returns description meta information field.
* `.mediaDescription.rating`: returns rating meta information field.
* `.mediaDescription.date`: returns date meta information field.
* `.mediaDescription.URL`: returns URL meta information field.
* `.mediaDescription.language`: returns language meta information field.
* `.mediaDescription.nowPlaying`: returns nowPlaying meta information field.
* `.mediaDescription.publisher`: returns publisher meta information field.
* `.mediaDescription.encodedBy`: returns encodedBy meta information field.
* `.mediaDescription.artworkURL`: returns artworkURL meta information field.
* `.mediaDescription.trackID`: returns trackID meta information field.
* `.mediaDescription.mrl`:

*Read/write properties:*
* `.mediaDescription.title`: returns title meta information field.
* `.mediaDescription.setting`: returns setting meta information field.
