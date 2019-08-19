# Welcome to the FlashCGM wiki!

## Update
There have been a few feature updates that frankly have been slow to come.  I've been moving my code to Typescript strict mode compliance and this exercise has highlighted the ... well... piss poor coding standards I had when I first banged this together.  Coupled to this is that my Ionic up and died on me so I'm further slowed down waiting for a replacement to arrive so I can test code on something more useful than the simulator.  All the negative aside, there has been good progress on code cleaning and I'm about 90% complete this work.  It very nearly compiles now!  Hope progress will improve once this is behind me.


Getting this setup for support info on the watch face as it gets released to the Fitbit gallery.  I assume I still have errors in here and if you see one, let me know so I can fix it.
First of all, many thanks to Fitbit for publishing the Flashring watch face code.  As anyone reading this code can probably guess I'm not a javascript pro and I found that code to be a good launching off point, plus I just liked how it looked on the Ionic. ;)

## How it looks:
The original design was done on the Ionic then ported to the Versa.  
The aim was to have a main watch face with the information I thought was relevant to me, health stats for the day (Steps, Stairs, Calories, HR), date and time, and finally the CGM information that was currently relevant. Once that was completed having a graph of the previous 2 hours was also valuable but not for every time I glanced at the watch so I added it to a second screen.
You access the graph by tapping once on the space where the CGM data is.
Once in the graph, tap anywhere to return to the main screen.

The graph auto-ranges to fit the min and max values in the 2 Hr period.

Ionic:

![Ionic Main](https://github.com/PedanticAvenger/FlashCGM/blob/master/WebContent/FlashCGM-Ionic-Main.png?raw=true)
![Ionic Graph Screen](https://github.com/PedanticAvenger/FlashCGM/blob/master/WebContent/FlashCGM-Ionic-Graph.png?raw=true)

Versa:

![Versa Main](https://github.com/PedanticAvenger/FlashCGM/blob/master/WebContent/FlashCGM-Versa-Main.png?raw=true)
![Versa Graph](https://github.com/PedanticAvenger/FlashCGM/blob/master/WebContent/FlashCGM-Versa-Graph.png?raw=true)

Alert Screen (_Need a new screen capture of alert.  Snooze options are now 4 hours and 30 minutes._):

![Alert Screen](https://github.com/PedanticAvenger/FlashCGM/blob/master/WebContent/FlashCGM-Alert.png?raw=true)

Settings Page:

You can adjust general watch face color theme as well as specifically pick the colors used to display the CGM text on the main face.  The graph colors are not currently configurable.

![Settings Screen](https://github.com/PedanticAvenger/FlashCGM/blob/master/WebContent/Settings.png?raw=true)
***

## Setting Up

The only "settings" relate to either Theme or to telling the watch face where your data is located.
Settings are inherited from the data source to reduce duplication of things like 
* Setting your appropriate units
* Setting your target high and low values

**If you are using xDrip+** instance (Android only) on the local phone then you can leave the URL fields blank, it should automatically look at the correct place for data as I developed this as an xDrip user and made that the defaults. _**Remember to enable the internal webserver in your xdrip+ configuration!  Note: Currently might require a recent Nightly Build to have the proper status endpoint on the internal xDrip+ webserver.**  Currently the target BG values will NOT match what you have set in xDrip+, but everything else will still work.  Request with xDrip+ dev filed waiting for integration.  To get around this personally, I point the settings URL to my nightscout site (as below) and the data to xdrip._

**If you are using Nightscout** (Honestly the expected majority of users.) your Settings URL should be https://{yournightscoutFQDN}/api/v1/status.json and your Data URL should be https://{yournightscoutFQDN}/api/v1/entries/sgv.json?count=24

**If you are using Spike (iOS)** your settings will need to come from the status.json endpoint implemented in Spike at http://127.0.0.1:1979/api/v1/status.json.  Your data URL should be http://127.0.0.1:1979/api/v1/sgv.json?count=24  

***
## Things to note:
1. If your CGM misses a poll, the last good reading is displayed as grey on the main face with time since update shown.  This will reset once fresh data is available.
2. BG Display theme option has been removed after requests from many users to have the color match the dot colors on the graph for a more "glance ready" indicator. Simplified the settings page.  Trend arrow color is independant and varies based on rate of change.
3. API keys for nightscout are not yet incorporated into this build.  xDrip local polling of data via 127.0.0.1 address does NOT require API key. This is on my list to add but in the meantime open API access to status.json and sgv.json are required.