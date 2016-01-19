This page holds a collection of useful information that we have gathered along the way.

== Hiding the Plugin Window with CSS ==

=== The Wrong Way ===

When using:

<source lang="css">display: none</source>

On the plugin object tag or any of the parent element's that holds WebChimera, the plugin will be closed and then reopened after the html element has been made visible again. When the plugin is closed due to being hidden, the Plugin and/or Player API's will not work and will result in a JavaScript error.

<br />
This is not a bug, this is the normal behavior of browsers when using NPAPI plugins. However, there are ways to hide the plugin with CSS and still keep it active.

<br />
=== The Right Way ===

To hide the plugin while keeping it active use either:

<source lang="css">overflow: hidden</source>

or

<source lang="css">visibility: hidden</source>

on the wrapper of the plugin object tag, after which you could make the wrapper be 1px width and height, which would practically hide the entire plugin window. In the player demos, the wrapper element's id is "player_wrapper".

<br />
Keep in mind, with these methods you could even only hide part of the plugin window to make it seem as if other html elements are above the plugin window. This could for example be used in order to create a html+css+js toolbar for the player.

<br />
''From my experience, <code>visibility: hidden</code> may sometimes give a visual error, while <code>overflow: hidden</code> works great for this task.''

<br />

== Overlaying HTML Elements over the Plugin Window ==

In OSX, the plugin is natively windowless and you can place HTML Elements over the Plugin.

<br />
On Windows though, this is a lot more complicated but is still possible. '''Here are three different methods of accomplishing this task:'''

<br />
=== Overflow Hidden ===

You could use <code>overflow: hidden</code> or <code>visibility: hidden</code> as described above to modify the width and/or height of the wrapper html element in order to hide only part of the plugin window to make it seem as if another html element is above the plugin.

<br />
This method is quite limited as it can only hide the full width/height of the plugin, but it is a good method if you for example want to create a html+css+js toolbar.

<br />
=== Iframe Shim ===

By using the Iframe Shim Technique, this is an old hack that will allow you to place a html element even straight in the middle of the plugin. [http://editor.webchimera.org/iframe_shim see the demo]

<br />
This method requires 2 html elements, a div (the element that will show on top of the plugin window) and an iframe. The div will need to be placed exactly on top of the iframe and have the same width/height. If this is done correctly, then the div will show over the plugin.

<br />
There is a limitation to this too though, as the iframe always needs to have a background color, so the <code>background-color</code> that you set for the iframe will be the background of the div too and you cannot set the background to rgba with transparency or set transparency in html for the iframe.

<br />
=== FBVLC Mode ===

WebChimera is a project started long ago, it's main purpose was to attempt to find a solution to overlaying elements over vlc on the web. It's ancestor is FBVLC which was a plugin that brought VLC to the web with a "windowless" feature. This feature allowed the use of html elements over the video but playback speed leaved much to be desired.

<br />
As FBVLC is a predecessor to WebChimera, the plugin also has backwards compatibility for it. Instructions on how to start WebChimera in FBVLC mode can be [[Plugin Embedding#FBVLC_Mode|seen here]]. Embedding WebChimera in FBVLC mode will not allow the use of any QML file, so WebChimera Player will not work, you will need to create your entire user interface in html+css+js.
