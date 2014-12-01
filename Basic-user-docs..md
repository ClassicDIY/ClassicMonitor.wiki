Here is some basic information about the app;

The gauges display in landscape orientation, you can adjust the scale of each gauge by tapping on it, once you're happy with the scale, you can lock it by checking the 'Lock Scale' box in the settings, this will save your scale values for the next time you start the app.
If you have a WhizBang Jr, the battery current gauge will be bi-directional indicating the current flowing in or out of the battery, you will also see the State Of Charge %, tap on it to get the large SOC view.
The main power gauge include two LED indicators that represent the state of the aux ports 1 and 2.
Swipe left or select the Calendar tab to view the calendar page, this will display the amount of kWh per day harvested by your system, (Float) will be included in the days where this states is achieved. You can navigate to earlier months with the < & > buttons on the page or return to the current month by pressing the crosshair button.
Swipe left again or select the chart tab to view a chart of the average power per hour of the last 24 hours.

Settings:
There are three sections in the settings page;
Connections.
Gauges.
PVOutput.

Under Connections you can set the modbus port (usually 502), you can also enter the static IP address of your classic or you can have the app scan your subnet for the classic by choosing a start address and the number of addresses to scan. It can take a few minutes to scan 255 addresses, once it finds the classic, it will remember this address and try it first the next time you start the app.

Under Gauges, you can have the bi-directional gauge display in watts rather than amps, you can also lock the scale as mentioned above.

PVOUtput
The latest feature allows you to record your daily energy log to the web even if your classic is not connected to the internet. When you display the calendar page, the app will save the day logs to a file on your device, once the app detect that it has access to the internet, it will upload the day logs to PVOutput.org. You will need to create an account on PVOutput.org, copy the API key and your System ID and paste the values into the PVoutput section of the settings. PVOutput requires a restricted the upload rate to one entry per 10 seconds, so it will take some time for the initial upload. The app remembers the last upload date and will only upload new values after the last upload. Note: this feature is still in beta and has not been fully tested.