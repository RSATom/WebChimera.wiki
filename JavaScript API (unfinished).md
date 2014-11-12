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

##Audio object

*Read only attributes:*
* `.audio.Error`
* `.audio.Stereo`
* `.audio.ReverseStereo`
* `.audio.Left`
* `.audio.Right`
* `.audio.Dolby`

*Read only properties:*
* `.audio.trackCount`: returns the number of audio track available.

*Read/write properties:*
* `.audio.track`: a value between [1-65535] which indicates the audio track to play or that is playing. a value of 0 means the audio is/will be disabled.
* `.audio.mute`: boolean value to mute and unmute the audio.
* `.audio.volume`: a value between [0-200] which indicates a percentage of the volume.
* `.audio.channel`: integer value between [1-5] that indicates which audio channel mode is used.

*Methods:*
* `.audio.toggleMute()`: boolean toggle that mutes and unmutes the audio based upon the previous state.
* `.audio.description(i)`: give the i-th audio track name. 0 corresponds to disable and 1 to the first audio track.
