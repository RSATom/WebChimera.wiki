## Getting started with QML

QML (Qt Meta-Object Language) is a simple declarative language based on JavaScript. We assume that most people who want to use WebChimera came from HTML/CSS/JavaScript world so since plugin uses QML for player UI customization lets take a short tour of QML by creating a simple player skin.

For the start lets look at the [basic skin](http://editor.webchimera.org/basic).
```qml
Rectangle {
    id: bg
    color: bgcolor

    VlcVideoSurface {
        id: videoOutput
        source: vlcPlayer
        anchors.fill: parent

	MouseArea {
		anchors.fill: parent;
		onClicked: vlcPlayer.togglePause();
	}
    }
}
```
First of all you need to be familiar with concept of anchors. You can find an [easy to go guide](http://qt-project.org/doc/qt-5/qtquick-positioning-anchors.html) on [Qt official site](http://qt-project.org).

Now in order to provide button for play/pause behaviour lets add one more rectangle
```qml
Rectangle {
    id: bg
    color: bgcolor

    VlcVideoSurface {
        id: videoOutput
        source: vlcPlayer
        anchors.fill: parent

	MouseArea {
		anchors.fill: parent;
		onClicked: vlcPlayer.togglePause();
	}
        
        Rectangle {
                id: ppBtn
                color: 'white'
                anchors.horizontalCenter: parent.horizontalCenter
                anchors.bottom: parent.bottom
                anchors.bottomMargin: 20
        }
    }
}
```
Now we have a simple white rectangle which will be our play-pause button. Try to click it.. Oh, nothing happens. Lets add now toggle pause functionality to our button.
```qml
Rectangle {
    id: bg
    color: bgcolor

    VlcVideoSurface {
        id: videoOutput
        source: vlcPlayer
        anchors.fill: parent

	MouseArea {
		anchors.fill: parent;
		onClicked: vlcPlayer.togglePause();
	}
        
        Rectangle {
                id: ppBtn
                color: 'white'
                anchors.horizontalCenter: parent.horizontalCenter
                anchors.bottom: parent.bottom
                anchors.bottomMargin: 20

                MouseArea {
                        anchors.fill: parent
                        onClicked: vlcPlayer.togglePause() 
                }
        }
    }
}
```
To achieve toggle pause functionality we added a [MouseArea](http://qt-project.org/doc/qt-4.8/qml-mousearea.html) element to hold user clicks. All going ok, but we want our button to change depending on player state. From [QML API reference](https://github.com/RSATom/WebChimera/wiki/QML-API) we know that ```vlcPlayer``` object have ```mediaPlayerPlaying``` and ```mediaPlayerPaused``` events. Lets connect our button with these ones. We can achieve this with [Connections element](http://qt-project.org/doc/qt-5/qml-qtqml-connections.html) as you can see in following code example.
```qml
Rectangle {
    id: bg
    color: bgcolor

    VlcVideoSurface {
        id: videoOutput
        source: vlcPlayer
        anchors.fill: parent

	MouseArea {
		anchors.fill: parent;
		onClicked: vlcPlayer.togglePause();
	}
        
        Rectangle {
                id: ppBtn
                color: 'white'
                anchors.horizontalCenter: parent.horizontalCenter
                anchors.bottom: parent.bottom
                anchors.bottomMargin: 20

                MouseArea {
                        anchors.fill: parent
                        onClicked: vlcPlayer.togglePause() 
                }

                Connections {
                        target: vlcPlayer
                        onMediaPlayerPlaying: ppBtn.color = 'green'
                        onMediaPlayerPaused: ppBtn.color = 'red'
                }
        }
    }
}
```