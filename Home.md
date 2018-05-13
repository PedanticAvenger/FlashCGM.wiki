# Welcome to the FlashCGM wiki!

Getting this setup for support info on the watch face as it gets released to the Fitbit gallery.  I assume I still have errors in here and if you see one, let me know so I can fix it.
First of all, many thanks to Fitbit for publishing the Flashring watch face code.  As anyone reading this code can probably guess I'm not a javascript pro and I found that code to be a good launching off point, plus I just liked how it looked on the Ionic. ;)

## How it looks:
The original design was done on the Ionic then ported to the Versa.  
The aim was to have a main watch face with the information I thought was relevant to me, health stats for the day (Steps, Stairs, Calories, HR), date and time, and finally the CGM information that was currently relevant. Once that was completed having a graph of the previous 2 hours was also valuable but not for every time I glanced at the watch so I added it to a second screen.
You access the graph by tapping once on the space where the CGM data is.
Once in the graph, tap anywhere to return to the main screen.

The graph auto-ranges to fit the min and max values in the 2 Hr period.

(These need to be updated to reflect "time since last update" indicator change.)

Ionic:

![Ionic Main](https://github.com/PedanticAvenger/FlashCGM/blob/master/WebContent/FlashCGM-Ionic-Main.png?raw=true)
![Ionic Graph Screen](https://github.com/PedanticAvenger/FlashCGM/blob/master/WebContent/FlashCGM-Ionic-Graph.png?raw=true)

Versa:

![Versa Main](https://github.com/PedanticAvenger/FlashCGM/blob/master/WebContent/FlashCGM-Versa-Main.png?raw=true)
![Versa Graph](https://github.com/PedanticAvenger/FlashCGM/blob/master/WebContent/FlashCGM-Versa-Graph.png?raw=true)

Alert Screen:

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

**If you are using xDrip+** instance (Android only) on the local phone then leave the URL fields blank, it should automatically look at the correct place for data.  **Note: Currently might require a current Nightly Build to have the proper status endpoint on the internal xDrip+ webserver.  Without it the target BG values will NOT match, but everything else will still work.  Request with xDrip+ dev filed waiting for integration.

**If you are using Nightscout** (Honestly the expected majority of users.) your Settings URL should be https://{yournightscoutFQDN}/api/v1/status.json and your Data URL should be https://{yournightscoutFQDN}/api/v1/entries/sgv.json?count=24

**If you are using Spike (iOS)** your settings will need to come from the status.json endpoint implemented in Spike at http://127.0.0.1:1979/api/v1/status.json.  At this time, not all the data points are there yet so the URL will likely have to be nightscout if you are using it until the API is updated in Spike, that nightscout endpoint should be https://{yournightscoutFQDN}/api/v1/status.json and your data URL should be http://127.0.0.1:1979/sgv.json?count=24  Migues (the Spike dev) has acknowledged that he will look into incorporating all the relevant info into the endpoint.

***
## Things to note:
1. If your CGM misses a poll, the last good reading is displayed as grey on the main face with time since update shown.  This will reset once fresh data is available.
2. Alerts for high/low targets being passed sometimes requires hitting the appropriate snooze button more than once.  A few watch faces use this alert code and have the same issue and we are investigating why this behavior is happening.