# Welcome to the FlashCGM wiki!

## Update
There have been a few feature updates that frankly have been slow to come.  Finally however I have what I feel is a good v1.0 release.  Changes from 0.9 include Versa-Lite support, settings cleanup and modification (high/low levels and units are locally stored now, reduces a lot of function calls and should reduce battery use if only slightly.).  Battery level graphic was also added above the time.  A bunch of code-cleanup and breaking it up into blocks has improved the maintainability of the code and should make it easier to add future features.

Getting this setup for support info on the watch face as it gets released to the Fitbit gallery.  I assume I still have errors in here and if you see one, let me know so I can fix it.

Next release:
V1.1.0 will add a BG delta between current and previous reading above the BG value.  Work has begun on this already.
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

Versa:

![Versa Main](https://github.com/PedanticAvenger/FlashCGM/blob/master/WebContent/FlashCGM-Versa-Main.png?raw=true)
![Versa Graph](https://github.com/PedanticAvenger/FlashCGM/blob/master/WebContent/FlashCGM-Versa-Graph.png?raw=true)
![Versa Alert](https://github.com/PedanticAvenger/FlashCGM/blob/master/WebContent/FlashCGM-Versa-Alert.png?raw=true)

Versa-Lite:

![Versa-Lite Main](https://github.com/PedanticAvenger/FlashCGM/blob/master/WebContent/FlashCGM-VLite-Main.png?raw=true)
![Versa-Lite Graph](https://github.com/PedanticAvenger/FlashCGM/blob/master/WebContent/FlashCGM-VLite-Graph.png?raw=true)
![Versa-Lite Alert](https://github.com/PedanticAvenger/FlashCGM/blob/master/WebContent/FlashCGM-VLite-Alert.png?raw=true)


Settings Page:

You can adjust general watch face color theme as well as specifically pick the colors used to display the CGM text on the main face.  The graph colors are not currently configurable.

![Settings Screen1](https://github.com/PedanticAvenger/FlashCGM/blob/master/WebContent/Settings1.png?raw=true)
![Settings Screen2](https://github.com/PedanticAvenger/FlashCGM/blob/master/WebContent/Settings2.png?raw=true)
***

## Setting Up

The only "settings" relate to Theme, telling the watch face where your data is located, and your preferred BG Units/High/Low level preference.

**If you are using xDrip+** instance (Android only) on the local phone then you can leave the URL fields blank, it should automatically look at the correct place for data as I developed this as an xDrip user and made that the defaults. _**Remember to enable the internal webserver in your xdrip+ configuration!  Note: Currently might require a recent Nightly Build to have the proper status endpoint on the internal xDrip+ webserver.**  Currently the target BG values will NOT match what you have set in xDrip+, but everything else will still work.  Request with xDrip+ dev filed waiting for integration.  To get around this personally, I point the settings URL to my nightscout site (as below) and the data to xdrip._

**If you are using Nightscout** (Honestly the expected majority of users.) your Data URL should be https://{yournightscoutFQDN}/api/v1/entries/sgv.json

**If you are using Spike (iOS)** your data URL should be http://127.0.0.1:1979/api/v1/sgv.json

***
## Things to note:
1. If your CGM misses a poll, the last good reading is displayed as grey on the main face with time since update shown.  This will reset once fresh data is available.
2. BG Display theme option has been removed after requests from many users to have the color match the dot colors on the graph for a more "glance ready" indicator. Simplified the settings page.  Trend arrow color is independent and varies based on rate of change.
3. API keys for nightscout are not yet incorporated into this build.  xDrip local polling of data via 127.0.0.1 address does NOT require API key. This is on my list to add but in the meantime open API access to sgv.json isrequired.