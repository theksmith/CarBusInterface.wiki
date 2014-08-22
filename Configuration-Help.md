# Configuring the App (v0.7)

Tap on the notification in the Android status bar to enter the settings screen.

![notification screenshot](https://lh4.googleusercontent.com/-F3PyUKbvA58/U-jVVuv5_II/AAAAAAAAB8M/azGfpsql8hA/s800/Screenshot_2014-08-11-07-09-35.png)

![settings screenshoot](https://lh3.googleusercontent.com/-_VP1wx_Qh-w/U-jVUL0idxI/AAAAAAAAB8A/fELN_HUmeZo/s800/Screenshot_2014-08-11-07-09-36.png)


# Settings Screen


## Options

Items in this section are tappable action buttons. The descriptions are self explanatory.


## General Settings


### ODB2 Interface Device

Turn on bluetooth and pair with your OBD2 adapter _before_ attempting to choose the device here.


### OBD2 Interface Startup Commands

Enter the ELM327 AT commands needed to configure the OBD2 device for your particular vehicle and monitoring scenario. End each command with a semicolon. Always begin with the commands: `ATL1; ATE0;`

Consult the [ELM327 Datasheet](http://www.elmelectronics.com/DSheets/ELM327DS.pdf) for more information.

Tips:

* Issue formatting commands such as `ATS1` and `ATH1` so you know for sure that the monitored bus messages will be formatted consistent with your expectations.

* In most scenarios you will want to specify a protocol `ATSP` instead of leaving it set to _automatic detection_.

* If you have trouble with your OBD2 dongle sometimes not connecting, try beginning the command list with `ATZ;` to always reset the adapter at app startup.

* For the simplest systems, your final command will likely be one to monitor messages sent _to_ a specific ID with `ATMR##` or messages sent _from_ a specific ID with `ATMT##`. You could also monitor _all_ bus messages with `ATMA`, but that will likely affect performance. Note that most newer vehicles are using CAN BUS protocols which are more complex. For those vehicles you'll probably need to set additional filters and/or even change the ID of the OBD2 adapter.

For more information on connecting to your specific vehicle, see this article: [part 1 (hardware interface)](http://theksmith.com/technology/hack-vehicle-bus-cheap-easy-part-1/)


## Car Interface Monitors

Configure a monitor for each bus message that you wish to listen for and respond to.


### Monitor 1 Config, Monitor 2 Config, etc.

**FORMAT:**
Message Text | Silence Errors | Bounce Group Time | Short Group Time | Long Group Time | Long Group Watch Time | Short Group Action | Long Group Action

**EXAMPLE:**
`3D 11 00 02 D4 | false | 120 | 30 | 100 | 300 | *BUTTON_ROOT=KEYCODE_HOME | *BUTTON_ROOT=KEYCODE_APP_SWITCH`

* **Message Text:** This is the exact string to watch for in the data stream of bus messages coming from the vehicle via the OBD2 adapter. Determining what bus messages are broadcast when the specific event you are wanting to respond to occurs is the most difficult part of using this application. For more information on how to sleuth these messages out (besides Googling), see this article: [part 2 (interpreting the data)](http://theksmith.com/technology/hack-vehicle-bus-cheap-easy-part-2/)

* **Silence Errors:** Should be the word _true_ or _false_. A value of _true_ prevents any error pop-up messages when attempting the actions (so set to _false_ normally).

The idea behind the next few **Group Time** values is that bus messages often repeat, and you may want to deal with those repeats as a group instead of every single instance. This may happen with physical buttons when they are held down, pressed several times, or even due to unwanted [contact bounce](http://en.wikipedia.org/wiki/Switch#Contact_bounce). There may be other scenarios besides buttons/switches that result in repeating messages as well. If each **Group Time** value is zero, then every single message will be responded to with the **Short Group Action**.

* **Bounce Group Time:** Should be zero or a positive integer. This is how long in milliseconds to ignore any repeating bus messages once an action has been taken. Usually used to ignore contact bounce, but you might also just want to limit how often a response can re-occur. 

* **Short Group Time:** Should be zero or a positive integer. This is the minimum time in milliseconds to group together repeating bus messages as a _short_ event. Each time a _short_ event is encountered, the **Short Group Action** will be taken.

* **Long Group Time:** Should be zero or a positive integer. This is the minimum time in milliseconds to group together repeating bus messages as a _long_ event. Each time a _long_ event is encountered, the **Long Group Action** will be taken.

* **Long Group Watch Time:** Should be zero if not using _long_ events, or else a positive integer greater than the **Long Group Time** value. This is the maximum time in milliseconds to wait to find a _long_ event. Note that the larger this value is, the slower the response will be for identifying _short_ events as well (i.e. the decision on whether an event is long or short can't be made until this time limit expires).

* **Short Group Action** & **Long Group Action:** These are strings representing what actions to take for this monitor. The **Short Group Action** is required; the **Long Group Action** is optional. Possible values:

 * `*ALERT=` - Shows a popup alert (Android Toast) with the message specified after the equal sign. Use this during troubleshooting to verify your monitors are being seen reliably, then move on to specifying the action you really want to accomplish. Example: `*ALERT=Button #2 was pressed!`

 * `*VOLUME=UP` or `*VOLUME=DOWN` - Increases/Decreases the system volume.

 * `*VOLUME_HIDDEN=UP` or `*VOLUME_HIDDEN=DOWN` - Same as above but does not show the volume slider dialog during the change.

 * `*MEDIA_BUTTON=` - Attempts to simulate a hardware media button without requiring root privileges. This may not always work as intended, if you have root access then just use `*BUTTON_ROOT=` instead. Specify which button using one of the [Android KEYCODE_MEDIA_* constants](http://developer.android.com/reference/android/view/KeyEvent.html) after the equal sign. Example: `*MEDIA_BUTTON=KEYCODE_MEDIA_PLAY_PAUSE`

 * `*BUTTON_ROOT=` - Attempts to simulate a hardware button but requires root privileges. Specify which button using any of the [Android KEYCODE_* constants](http://developer.android.com/reference/android/view/KeyEvent.html) after the equal sign. Example: `*BUTTON_ROOT=KEYCODE_HOME`

 * `*INTENT=` - Sends a basic implicit intent. This is often used for things like "call this number" or "open this URL". The Android system will respond with the appropriate app or an app-chooser dialog. Specify which intent after the equal sign as the _value_ of any [Android ACTION_* constant](http://developer.android.com/reference/android/content/Intent.html). Optionally specify URI data to pass with the intent by appending a double asterisk `**` and then the data. Example: `*INTENT=android.intent.action.VIEW**http://google.com`

 * `*TASKER=` - Attempts to execute a [Tasker](https://play.google.com/store/apps/details?id=net.dinglisch.android.taskerm) task. Specify the task name after the equal sign. Optionally specify an additional value to pass to the task by appending a double asterisk `**` and then the value. You can specify as many values as needed by adding more double asterisks `**` and values. Within the Tasker task the values will appear as local variables %par1, %par2, etc. Example: `*TASKER=Play a playlist**Dubstep Mixes**004`

 * `any shell command` - Any text that doesn't start with one of the above tokens will will be executed as a shell command. If your command requires root privileges the simply prefix it with `su -c `. Example: `su -c am start -n com.android.settings/com.android.settings.Settings`



_Be sure to check out the [[Configuration Samples page|Configuration-Samples]] for ideas and to share your own config!_