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
