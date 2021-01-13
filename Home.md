# Welcome to the FlashCGM wiki!

## Update
Tweaks in the 2.x tree include support for OS5 (Sense and Versa 3 watches) and customizable snooze buttons for alerts which are now each independently configurable.  This change brings some changes to the control panel which MUST be dealt with before the watchface will work so please take that into account and look at the screen cap examples below if you need help. 

Next release:
Investigating (not yet promising mind you) always on screen options to have at minimum BG value displayed, will be researching and playing.
Also will be looking into the health indicators at the bottom and seeing if they can be re-organized and selected so if you only want two you can have only two.  I need to point out that it won't be fast as I have low free time and I'm just hacking around on a language that is NOT my strength but it has been suggested a few times so I will look into it.

## How it looks:
The original design was done on the Ionic then ported to the Versa.  
The aim is to have a main watch face with the information I felt was relevant, health stats for the day (Steps, Stairs, Calories, HR), date and time, and finally the CGM information that was current.  The Versa-lite drops stairs on the stats as that model doesn't have a barometer which is used to calculate stairs. Having a graph of the previous 2 hours was also valuable but not for every time I glanced at the watch so I added it to a second screen, I have since updated the graph to show 4 hours of history, the screen supports it, it is still readable, so why not. :)
You access the graph by tapping once on the space where the CGM data is.
Once in the graph, tap anywhere to return to the main screen.

The graph auto-ranges to fit the min and max values in the 4 Hr period.

Ionic:

![Ionic Main](https://github.com/PedanticAvenger/FlashCGM/blob/master/WebContent/FlashCGM-Ionic-Main.png?raw=true)
![Ionic Graph Screen](https://github.com/PedanticAvenger/FlashCGM/blob/master/WebContent/FlashCGM-Ionic-Graph.png?raw=true)
![Ionic Alert Screen](https://github.com/PedanticAvenger/FlashCGM/blob/master/WebContent/FlashCGM-Ionic-Alert.png?raw=true)

Versa/Versa2:

![Versa Main](https://github.com/PedanticAvenger/FlashCGM/blob/master/WebContent/FlashCGM-Versa-Main.png?raw=true)
![Versa Graph](https://github.com/PedanticAvenger/FlashCGM/blob/master/WebContent/FlashCGM-Versa-Graph.png?raw=true)
![Versa Alert](https://github.com/PedanticAvenger/FlashCGM/blob/master/WebContent/FlashCGM-Versa-Alert.png?raw=true)

Versa-Lite:

![Versa-Lite Main](https://github.com/PedanticAvenger/FlashCGM/blob/master/WebContent/FlashCGM-VLite-Main.png?raw=true)
![Versa-Lite Graph](https://github.com/PedanticAvenger/FlashCGM/blob/master/WebContent/FlashCGM-VLite-Graph.png?raw=true)
![Versa-Lite Alert](https://github.com/PedanticAvenger/FlashCGM/blob/master/WebContent/FlashCGM-VLite-Alert.png?raw=true)

Versa 3 and Sense caps to come:

Settings Page:

You can adjust general watch face color theme as well as specifically pick the colors used to display the CGM text on the main face.  The graph colors are not currently configurable.

![Settings Screen1](https://github.com/PedanticAvenger/FlashCGM/blob/master/WebContent/Settings1.png?raw=true)
![Settings Screen2](https://github.com/PedanticAvenger/FlashCGM/blob/master/WebContent/Settings2.png?raw=true)
***

## Setting Up

The only "settings" relate to Theme, telling the watch face where your data is located, and your preferred BG Units/High/Low level and alert preference.  Also now included is the amount of time (in minutes) alerts will be snoozed for on the left and right buttons.  This was originally configured for me (who being left handed thinks that way and it was backwards to some folks) so now if you want different values you can configure it.  I built this to wake me up in the middle of the night if I go Hypo primarily so I strongly suggest at least one button in the 15 minute to 30 minute range, the other can be longer usually for going Hyper where that often takes more time to come back in-line.  Please don't set them to 120 and 240 minutes, that just isn't safe.

**If you are using xDrip+** instance (Android only) on the local phone then you can leave the URL fields blank, it should automatically look at the correct place for data as I developed this as an xDrip user and made that the defaults. _**Remember to enable the internal webserver in your xdrip+ configuration!  Note: Currently might require a recent Nightly Build to have the proper status endpoint on the internal xDrip+ webserver.** _

**If you are using Nightscout** (Honestly the expected majority of users.) your Data URL should be https://{yournightscoutFQDN}/api/v1/entries/sgv.json

**If you are using Spike (iOS)** your data URL should be http://127.0.0.1:1979/api/v1/sgv.json

***
## Things to note:
1. If your CGM misses a poll, the last good reading is displayed as grey on the main face with time since update shown.  This will reset once fresh data is available.
2. BG Display theme option has been removed after requests from many users to have the color match the dot colors on the graph for a more "glance ready" indicator. Simplified the settings page.  Trend arrow color is independent and varies based on rate of change.
3. API keys for nightscout are not yet incorporated into this build.  xDrip local polling of data via 127.0.0.1 address does NOT require API key. This is on my list to add but in the meantime open API access to sgv.json is required.