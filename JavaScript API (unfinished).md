##HTML page embedding
```
<object type="application/x-chimera-plugin" width="320" height="240"/>
```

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
* `.audio`: Access audio properties.
* `.video`: Access video properties.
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
* `.video.aspectRatio`: get and set the aspect ratio to use in the video screen. The property takes a string as input value. Typical values are: "1:1", "4:3", "16:9", "16:10", "221:100" and "5:4" 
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
