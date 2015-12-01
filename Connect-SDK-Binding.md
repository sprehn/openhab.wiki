Connect SDK binding is currently work in progress.
You can beta test this version, if you like.

Documentation of the Connect SDK binding Bundle

## Introduction

The Connect SDK binding allows you to connect an LG WebOS TV to the openhab bus. 
Other devices supported by the [ConnectSDK](http://connectsdk.com/) framework (e.g. AppleTV) are currently not supported.

For installation of the binding, please see Wiki page [[Bindings]].

## Binding Configuration
The binding polls each thermostat that is configured in your items, at the _refresh_ rate (as set in the cfg file - see below). 

For this binding no configuration is required in your openhab.cfg file. It is all done in your items file.

## Item Binding Configuration
Item strings simply consist of three components - the device name (can be an IP or hostname on your network), the Control Class and the actual property. All three parameters are only separated by a colon.

    String LG_TV0_Channel    	"Channel: [%s]" { connectsdk="lgwebostv.fritz.box:TVControl:channel" }
    Switch LG_TV0_ChannelUp    	"Channel Up" { connectsdk="lgwebostv.fritz.box:TVControl:up" , autoupdate="false"}
    Switch LG_TV0_ChannelDown   "Channel Down" { connectsdk="lgwebostv.fritz.box:TVControl:down",  autoupdate="false" }
    /* read only properties */
    String LG_TV0_ChannelName	"Channel: [%s]" { connectsdk="lgwebostv.fritz.box:TVControl:channelName" }
    String LG_TV0_Program    	"Program: [%s]" { connectsdk="lgwebostv.fritz.box:TVControl:program" }
    
    Number LG_TV0_Volume	 "Volume: [%s]" { connectsdk="192.168.1.128:VolumeControl:volume" }
    Switch LG_TV0_VolumeUp		 "Volume Up" { connectsdk="lgwebostv.fritz.box:VolumeControl:up", autoupdate="false" }
    Switch LG_TV0_VolumeDown	 "Volume Down" { connectsdk="lgwebostv.fritz.box:VolumeControl:down", autoupdate="false"}
    Dimmer LG_TV0_VolumeUpDown	"Volume"  { connectsdk="lgwebostv.fritz.box:VolumeControl:updown"}
    Switch LG_TV0_Mute	 	 "Mute" { connectsdk="lgwebostv.fritz.box:VolumeControl:mute" }
    
    Switch LG_TV0_Power	 	 "Power" { connectsdk="lgwebostv.fritz.box:PowerControl:power" }
    
    String LG_TV0_MediaPlayState "State" { connectsdk="lgwebostv.fritz.box:MediaControl:playState"}
    Switch LG_TV0_MediaRewind	"Rewind"  { connectsdk="lgwebostv.fritz.box:MediaControl:rewind", autoupdate="false" }
    Switch LG_TV0_MediaPlay		"Play"  { connectsdk="lgwebostv.fritz.box:MediaControl:play", autoupdate="false" }
    Switch LG_TV0_MediaPause	"Pause"  { connectsdk="lgwebostv.fritz.box:MediaControl:pause", autoupdate="false" }
    Switch LG_TV0_MediaForward	"Forward"  { connectsdk="lgwebostv.fritz.box:MediaControl:forward", autoupdate="false" }
    Switch LG_TV0_MediaStop		"Stop"  { connectsdk="lgwebostv.fritz.box:MediaControl:stop", autoupdate="false" }
    
    String LG_TV0_Input		"Input" { connectsdk="lgwebostv.fritz.box:ExternalInputControl:input" }
    
    String LG_TV0_Toast		{ connectsdk="lgwebostv.fritz.box:ToastControl:toast" }

The following class property combinations are, and their associated item types are shown below. The R and RW in the description column indicate which properties are read only (RO) or read/write (RW).

| Property     | Type Supported   | Description     |
| ------------- | ---------------- | --------------- |
| TODO       | Number | RO Current channel |

This is an example of a matching sitemap fragment:


	Frame label="TVControl" {
		Text item=LG_TV0_Channel
		Selection item=LG_TV0_Channel mappings=[1=ARD, 2=ZDF, 6=VOX]
		Switch item=LG_TV0_ChannelUp mappings=[ON="Up"]
		Switch item=LG_TV0_ChannelDown mappings=[ON="Down"]
		Text item=LG_TV0_ChannelName
		Text item=LG_TV0_Program
	}
	Frame label="TVVolume" {
		Text item=LG_TV0_Volume
		Switch item=LG_TV0_VolumeUp mappings=[ON="Up"]
		Switch item=LG_TV0_VolumeDown mappings=[ON="Down"]
		Switch item=LG_TV0_Mute
	}
	Frame label="TVPower" {
		Switch item=LG_TV0_Power
	}
	Frame label="TVInput" {
		Selection item=LG_TV0_Input mappings=[HDMI_1=Playstation, HDMI_3="Apple TV"]
	}
	Frame label="TVMedia" {
		Text item=LG_TV0_MediaPlayState
		Switch item=LG_TV0_MediaRewind mappings=[ON="Rewind"]
		Switch item=LG_TV0_MediaPlay mappings=[ON="Play"]
		Switch item=LG_TV0_MediaPause mappings=[ON="Pause"]
		Switch item=LG_TV0_MediaForward mappings=[ON="Forward"]
		Switch item=LG_TV0_MediaStop mappings=[ON="Stop"]
	}