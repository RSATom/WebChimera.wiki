##Globals

*enum `Platform`:* (_from v.0.2.6_)
* `Windows`
* `X11`
* `OSX`

*Read only properties:*
* `version`: (_from v.0.2.5_)
* `platform`: (_from v.0.2.6_)
* `plugin`
* `bgcolor` (+`bgcolorChanged` signal)
* `vlcPlayer`

*Read/write properties:*
* `fullscreen` (+`fullscreenChanged` signal)

*Signals:*
* `jsMessage( message )`:

*Functions:*
* `toggleFullscreen()`
* `fireQmlMessage( message )`
* `fireQmlStringMessage( int type, string message )`: (_from v.0.2.4_)
* `fireQmlNumberMessage( int type, int arg1, int arg2 )`: (_from v.0.2.4_)
* `toUtf8( string data, string encoding )`: (_from v.0.2.5_)
* `goHome()`: (_from v.0.2.6_)

##VlcPlayer

*enum `State`:*
* `NothingSpecial`
* `Opening`
* `Buffering`
* `Playing`
* `Paused`
* `Stopped`
* `Ended`
* `Error`

*Read only properties:*
* `vlcVersion`: returns libvlc version.
* `playing` (+`playingChanged` signal)
* `length` (+`lengthChanged` signal)
* `state` (+`stateChanged` signal): returns current state.

*Read/write properties:*
* `mrl`
* `position`(+`positionChanged` signal)
* `time` (+`timeChanged` signal)
* `volume` (+`volumeChanged` signal. _from v.0.2.6_)

*Methods:*
* `play( mrl )`
* `play()`
* `pause()`
* `togglePause()`
* `stop()`
* `mute()`
* `unMute()`
* `toggleMute()`
* `swap( VlcPlayer player )`: (_from v.0.2.5_)

*Signals:*
* `mediaPlayerMediaChanged`
* `mediaPlayerNothingSpecial`: vlc is in idle state doing nothing but waiting for a command to be issued.
* `mediaPlayerOpening`: vlc is opening an media resource locator (MRL).
* `mediaPlayerBuffering( percents )`: vlc is buffering.
* `mediaPlayerPlaying`: vlc is playing a media.
* `mediaPlayerPaused`: vlc is in paused state.
* `mediaPlayerForward`: vlc is fastforwarding through the media (works only when an input supports forward playback).
* `mediaPlayerBackward`: vlc is going backwards through the media (works only when an input supports backwards playback).
* `mediaPlayerEncounteredError`: vlc has encountered an error and is unable to continue.
* `mediaPlayerEndReached`: vlc has reached the end of current playlist.
* `mediaPlayerStopped`:
* `mediaPlayerTitleChanged`:
* `mediaPlayerTimeChanged( time )`: time has changed. `time` is in milliseconds.
* `mediaPlayerPositionChanged( position )`: media position has changed.
* `mediaPlayerSeekableChanged( seekable )`: media seekable flag has changed.
* `mediaPlayerPausableChanged( pausable )`: media pausable flag has changed.
* `mediaPlayerLengthChanged( length )`

*Subobjects:*
* `input`: Access input properties.
* `video`: Access video properties.
* `audio`: Access audio properties.
* `subtitle`: Access subtitle properties.
* `playlist`: Access playlist properties.
* `mediaDescription`: Access current media info properties.

##VlcInput

*Read only properties:*
* `length`: length of the input file in number of milliseconds. 0 is returned for 'live' streams or clips whose length cannot be determined by VLC. It returns -1 if no input is playing.
* `fps`: frames per second returned as a float (typically 60.0, 50.0, 23.976, etc...).
* `hasVout`: a boolean that returns true when the video is being displayed, it returns false when video is not displayed.
* `state`: returns current state.

*Read/write properties:*
* `position`: normalized position in multimedia stream item given as a float value between [0.0 - 1.0].
* `time`: the absolute position in time given in milliseconds, this property can be used to seek through the stream.
* `rate`: input speed given as float (1.0 for normal speed, 0.5 for half speed, 2.0 for twice as fast, etc.).

##VlcVideo

*Read only properties:*
* `width`: returns the horizontal size of the video.
* `height`: returns the vertical size of the video.
* `count`

*Read/write properties:*
* `track`:
* `aspectRatio`: get and set the aspect ratio to use in the video screen. The property takes a string as input value. Typical values are: '1:1', '4:3', '16:9', '16:10', '221:100' and '5:4'.
* `crop`:
* `contrast`:
* `brightness`:
* `hue`:
* `saturation`:
* `gamma`:
* `teletext`: get and set teletext page to show on the video stream. This will only work if a teletext elementary stream is available in the video stream. The property takes an integer as input value [0..999] for indicating the teletext page to view, setting the value to 0 means hide teletext. On error it will return -1.

  *note*: contrast/brightness/hue/saturation/gamma is valid only with adjust-filter=true startup option.

*Methods:*
* `toggleTeletext()`: toggle the teletext page to overlay transparent or not, based on the previous setting.

*Subobjects:*
* `marquee`: Access marquee video filter properties.
* `logo`: Access logo video filter properties.
* `deinterlace`:

##VlcMarquee

*Read/write properties:*
* `text`: display my text on the screen.
* `color`: change the text color. val is the new color to use (WHITE=0x000000, BLACK=0xFFFFFF, RED=0xFF0000, GREEN=0x00FF00, BLUE=0x0000FF...).
* `opacity`: change the text opacity, val is defined from 0 (completely transparent) to 255 (completely opaque).
* `position`: change the text position ('center', 'left', 'right', 'top', 'top-left', 'top-right', 'bottom', 'bottom-left', 'bottom-right').
* `refresh`: change the marquee refresh period.
* `size`: val define the new size for the text displayed on the screen. If the text is bigger than the screen then the text is not displayed.
* `timeout`: change the timeout value. val is defined in ms, but 0 value correspond to unlimited.
* `x`: change text abscissa.
* `y`: change text ordinate.

*Methods:*
* `enable()`: enable marquee filter.
* `disable()`: disable marquee filter.

##VlcLogo

*Read/write properties:*
* `position`: change the text position ('center', 'left', 'right', 'top', 'top-left', 'top-right', 'bottom', 'bottom-left', 'bottom-right').
* `opacity`: change the picture opacity, val is defined from 0 (completely transparent) to 255 (completely opaque).
* `delay`: display each picture for a duration of 1000 ms (default) before displaying the next picture.
* `repeat`: number of loops for picture animation (-1=continuous, 0=disabled, n=n-times). The default is -1 (continuous).
* `x`: change the x-offset for displaying the picture counting from top-left on the screen.
* `y`: change the y-offset for displaying the picture counting from top-left on the screen.

*Methods:*
* `enable()`: enable logo video filter.
* `disable()`: disable logo video filter.
* `file('file.png')`: display my file.png as logo on the screen.

##VlcDeinterlace

*Methods:*
* `enable( 'mode' )`: enable deinterlacing with 'mode'. You can enable it with 'blend', 'bob', 'discard', 'linear', 'mean', 'x', 'yadif' or 'yadif2x' mode. Enabling too soon deinterlacing may cause some problems. You have to wait that all variable are available before enabling it.
* `disable()`: disable deinterlacing.

##VlcAudio

*enum `Output`:*
* `Stereo`
* `ReverseStereo`
* `Left`
* `Right`
* `Dolby`

*Read only properties:*
* `count`: returns the number of audio track available.

*Read/write properties:*
* `track`: a value between [1-65535] which indicates the audio track to play or that is playing. a value of 0 means the audio is/will be disabled.
* `mute` (+`muteChanged` signal. _from v.0.2.6_): boolean value to mute and unmute the audio.
* `volume` (+`volumeChanged` signal. _from v.0.2.6_): a value between [0-200] which indicates a percentage of the volume.
* `channel`: integer value between [1-5] that indicates which audio channel mode is used.
* `delay`: (_from v.0.2.4_)

*Methods:*
* `toggleMute()`: boolean toggle that mutes and unmutes the audio based upon the previous state.
* `description(i)`: give the i-th audio track name. 0 corresponds to disable and 1 to the first audio track.

##VlcSubtitle

*enum `Type`:*
* `Microdvd`: subtitles with `.sub` extension (_from v.0.2.5_)
* `Subrip`: subtitles with `.srt` extension (_from v.0.2.5_)

*Read only properties:*
* `count`: returns the number of subtitle available.

*Read/write properties:*
* `track`: get and set the subtitle track to show on the video screen. The property takes an integer as input value [1..65535]. If subtitle track is set to 0, the subtitles will be disabled. If set to a value outside the current subtitle tracks range, then it will return -1.
* `delay`: (_from v.0.2.4_)

*Methods:*
* `description(i)`: give the i-th subtitle name. 0 correspond to disable and 1 to the first subtitle.
* `load( url )`: (_from v.0.2.5_)
* `bool loadFromString( Type type )`: (_from v.0.2.5_)

*Signals:*
* `loadFinished`: emitted on `load( url )` success (_from v.0.2.5_)
* `loadError`: emitted on `load( url )` fail (_from v.0.2.5_)

##VlcPlaylist

*enum `Mode`:*
* `Normal`: play till last item.
* `Loop`: infinite repeat all items.
* `Single`: play current playlist item and stop.

*Read only properties:*
* `itemCount`: number that returns the amount of items currently in the playlist.
* `isPlaying`: a boolean that returns true if the current playlist item is playing and false when it is not playing.

*Read/write properties:*
* `currentItem` (+`currentItemChanged` signal): returns current item index.
* `mode`: playlist mode.

*Methods:*
* `add(mrl)`: add a playlist item.
* `add(VlcMediaDesc)`: add a playlist item from another playlist. (_from v.0.2.6_)
* `addWithOptions(mrl, options)`: add a playlist item with options.
* `play()`: start playing the current playlist item.
* `playItem(i)`: start playing the item whose identifier is i.
* `pause()`:
* `togglePause()`: toggle the pause state for the current playlist item.
* `stop()`: stop playing the current playlist item.
* `next()`: iterate to the next playlist item.
* `prev()`: iterate to the previous playlist item.
* `clear()`: empty the current playlist, all items will be deleted from the playlist.
* `removeItem(i)`: remove the item from playlist whose identifier is i.
* `advanceItem(i, count)`: change item position within playlist. (_from v.0.2.3_)

*Subobjects:*
* `items`: return the collection of VlcMediaDesc objects for playlist items.

##VlcMediaDesc

*Read only properties:*
* `artist`: returns artist meta information field.
* `genre`: returns genre meta information field.
* `copyright`: returns copyright meta information field.
* `album`: returns album meta information field.
* `trackNumber`: returns trackNumber meta information field.
* `description`: returns description meta information field.
* `rating`: returns rating meta information field.
* `date`: returns date meta information field.
* `URL`: returns URL meta information field.
* `language`: returns language meta information field.
* `nowPlaying`: returns nowPlaying meta information field.
* `publisher`: returns publisher meta information field.
* `encodedBy`: returns encodedBy meta information field.
* `artworkURL`: returns artworkURL meta information field.
* `trackID`: returns trackID meta information field.
* `mrl`:

*Read/write properties:*
* `title` (+`titleChanged` signal): returns title meta information field.
* `setting`: returns setting meta information field.
* `disabled`: allow skip playlist item on `next()`/`prev()`. (_from v0.2.3_)

##VlcVideoSurface

*enum `FillMode`:*
* `Stretch`
* `PreserveAspectFit`
* `PreserveAspectCrop`

*Read/write properties:*

* `fillMode` (+`fillModeChanged` signal): (_from v0.2_)
* `source` (+`sourceChanged` signal): source VlcPlayer object.
