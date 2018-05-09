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

![Ionic Main](https://github.com/raymond-richmond/FlashCGM/blob/master/resources/Ionic-Main-May1-2018.png?raw=true)
![Ionic Graph Screen](https://github.com/raymond-richmond/FlashCGM/blob/master/resources/Ionic-Graph-May1-2018.png?raw=true)

Versa:

![Versa Main](https://github.com/raymond-richmond/FlashCGM/blob/master/resources/Versa-Main-May1-2018.png?raw=true)
![Versa Graph](https://github.com/raymond-richmond/FlashCGM/blob/master/resources/Versa-Graph-May1-2018.png?raw=true)

***

## Setting Up

The only "settings" relate to either Theme or to telling the watch face where your data is located.
Settings are inherited from the data source to reduce duplication of things like 
* Setting your appropriate units
* Setting your target high and low values

If your data is available by an xDrip+ instance (Android only) on the local phone then leave the URL fields blank, it should automatically look at the correct place for data.  **Note: Currently might require a current Nightly Build to have the proper status endpoint on the internal xDrip+ webserver.  Without it the target BG values will NOT match, but everything else will still work.  Request with xDrip+ dev filed waiting for integration.

If you are using Nightscout (Honestly the expected majority of users.) your Settings URL should be https://{yournightscoutFQDN}/api/v1/status.json and your Data URL should be https://{yournightscoutFQDN}/api/v1/entries/sgv.json?count=24

If you are using Spike (iOS) your settings will need to come from nightscout as the status.json endpoint does not appear to be implemented in Spike at this time, URL will likely be https://{yournightscoutFQDN}/api/v1/status.json and your data URL should be http://127.0.0.1:1979/sgv.json?count=24  I have not had a chance to reach out to the Spike dev to see about getting the status endpoint integrated.

***
## Things to note:
1. Update to the watch face CGM data does NOT happen when the screen is off.  Once the screen turns on the watch queries the phone for updated information.  This can take 5 to 10 seconds, usually updates while you are watching but you may want to turn the face on again to ensure it is updated.  Considered making it update all the time but it really eats through the battery on the watch.  Will solicit user feedback about if this should be changed or not in the future.
2. If your CGM misses a poll, the last good reading is displayed as grey on the main face with time since update shown.  This will reset once fresh data is available.