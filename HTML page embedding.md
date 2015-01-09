##Native Mode
```
<object type="application/x-chimera-plugin" width="320" height="240">
<param name="debug" value="true" />
</object>
```
###Native Mode specific parameters
* `qml`:
* `qmlsrc`: qml source url.

##FBVLC Mode
_supported only on Windows platform for now_

```
<object type="application/x-fb-vlc" width="320" height="240">
<param name="windowless" value="true" />
</object>
```

###FBVLC Mode specific parameters
* `windowless`: Specifies whether windowed or windowless mode is used. Default: 'false'.

##Parameters
* `autoplay`, `autostart`: Specifies whether the plugin starts playing on load. Default: 'true'.
* `allowfullscreen`, `allowfullscreen`, `allow-fullscreen`, `fullscreenenabled`, `fullscreen-enabled`: Specifies whether the user can switch into fullscreen mode. Default: 'true'.
* `bgcolor`: Specifies the background color of the video player. Default: '#000000'.
* `network-caching`: Specifies ñaching value for network resources, in milliseconds.
* `mute`: Specifies whether the audio volume is initially muted. Default: 'false'.
* `loop`, `autoloop`: Specifies whether the video loops on end. Default: 'false'.
* `target`, `mrl`, `filename`: Specifies the source location of the media to load.
* `adjust-filter`: Specifies whether 'adjust' video filter is enabled (same as libvlc '--video-filter=adjust' option). Default: 'false'.
* `marquee-filter`: Specifies whether 'marquee' filter is enabled (same as libvlc '--sub-filter=marq' option). Default: 'false'.
* `logo-filter`: Specifies whether 'logo' filter is enabled (same as libvlc '--sub-filter=logo' option). Default: 'false'.
* `debug`: Specifies whether debug mode is enabled (same as libvlc '--vvv' option). Default: 'false'.
* `use-proxy`: Specifies whether http proxy setting from browser will be used. Default: 'true'.

##Deperecated Parameters
* `src` - since it has some issues with Safari on OS X platform.