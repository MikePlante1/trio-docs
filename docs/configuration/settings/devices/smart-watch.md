# Smart Watch

You find the watch settings in Trio under `Settings > Devices > Smart Watch`. The screen has two entries: **Apple Watch** and **Garmin**.

## Apple Watch

On an Apple Watch, you can add carbs and boluses, start a saved override or temporary target, snooze alarms, and display glucose, IOB (insulin on board), COB (carbs on board), etc.

Trio has a companion app for the Apple Watch.  
The companion app shows your glucose, the loop status and current insulin and carbs onboard. 
It also lets you add carbs, do a manual bolus, and start or stop a preset override or temporary target.
However, the companion app only serves as a remote control for the iPhone app; the connection to the pump, and all looping and dosing, is still done through your iPhone, and you will have to bring it with you.

!!! warning "The watch cannot loop without the iPhone"
    Trio on the watch never talks to your pump. If your iPhone is out of reach or switched off, no boluses, carbs, overrides or temporary targets can be sent from the watch, and Trio does not adjust your insulin. With some Dexcom sensors the watch can still show glucose on its own. See [Read on Apple Watch](#read-on-apple-watch).

The Trio watch app needs watchOS 10.6 or newer.  
Newer versions of the Apple Watch have better battery life and support an always-on display.

### What the Watch App Shows

The watch app has three pages. Swipe up or down, or turn the Digital Crown, to move between them.

1. **Glucose**: your current glucose in a round "bubble" with the trend arrow, the change since the last reading, and how many minutes old the reading is. IOB is shown at the top left and COB at the top right.
2. **Glucose chart**: your recent glucose readings. If [Show Forecast on Watch](#show-forecast-on-watch) is on, the forecast is drawn too.
3. **Alarm snooze**: a bell that shows whether alarms are active or snoozed. See [Snooze Alarms from the Watch](#snooze-alarms-from-the-watch).

The trend arrow shows a **double arrow** when your CGM reports a fast rise or fall, and a **triple arrow** for a very fast rise or fall.

When the information is too old, the watch shows `--` in place of the numbers, or "STALE DATA". Do not act on old numbers. Open Trio on your iPhone to check.

Three buttons sit at the bottom of the watch app:

| Button | What it does |
|---|---|
| Override (clock with arrows) | Start one of your saved override presets, or stop the running one. |
| **+** | Open **Pick Treatment**: **Meal**, **Bolus**, or meal and bolus together. |
| Temporary target (target symbol) | Start one of your saved temporary target presets, or stop the running one. |

Which buttons you see depends on the [Watch Usage Mode](#watch-usage-mode). The buttons are greyed out when the watch has no current data from the iPhone.

!!! note
    Overrides and temporary targets must first be saved as presets in Trio on the iPhone. The watch cannot create new ones.

### Bolus and Carbs from the Watch

- **Meal** logs carbs. The amount cannot be higher than your `Max Carbs` setting. Fat and protein cannot be entered on the watch.
- **Bolus** asks the iPhone for a recommended amount and shows it. You can change the amount with the Digital Crown or the + and - buttons. It cannot be higher than your `Max Bolus` setting.
- **Meal and bolus together** asks for the carbs first, then the bolus. If you dial the bolus down to 0, the button changes to **No Bolus, Log Carbs** and only the carbs are logged.

To deliver a bolus, tap **Enact Bolus**. On the **Confirm** screen, turn the Digital Crown until the bar is full. A small arrow shows which way to turn. Nothing is sent until the bar is full. **Cancel** stops the bolus.

Trio protects you from sending something you did not mean to:

- **Entries expire after 2 minutes.** If you start a carb or bolus entry and leave it untouched for more than 2 minutes (for example because you lowered your wrist), the watch throws it away. It shows "Entry expired after 2 minutes. Nothing was sent. Please enter it again."
- **A bolus of 0 U is never sent.**
- **If the iPhone cannot be reached**, the watch shows "iPhone not reachable. Nothing was sent."
- **If the iPhone does not answer within 15 seconds**, the watch stops waiting and shows "No answer from iPhone. Check Trio on your iPhone before trying again."

!!! warning "No answer does not always mean nothing happened"
    If the watch says there was no answer from the iPhone, the request may still have arrived. Always check Trio on your iPhone (IOB, the bolus and the carb entry) **before** you enter the bolus or carbs again. Entering them twice could give you too much insulin.

#### Safety checks on watch boluses

Every bolus requested from the watch is checked by Trio on the iPhone before it goes to the pump:

- **Above `Max Bolus`**: the bolus is blocked. There is no way to confirm past this on the watch.
- **Above `Max IOB`**: if the bolus would bring your IOB above your `Max IOB` setting, the watch shows the reason and nothing is delivered yet. The watch shows "To bolus anyway, dial crown." You can turn the Digital Crown again to confirm, or tap **Cancel**. This second confirmation always needs the full number of crown turns, even if [Confirm Bolus Faster](#confirm-bolus-faster) is on.
- **IOB not available**: if Trio does not know your current IOB, the same warning and second confirmation appear.

This matches the bolus screen on the iPhone, where `Max Bolus` is a hard limit and the other warnings can be confirmed.

!!! warning
    Take a warning about `Max IOB` seriously. It means you already have a lot of active insulin for your settings. Confirming past it is your own decision. If these warnings appear often, discuss your settings with your care team.

If you entered carbs together with the bolus, the carbs are logged even if the bolus is blocked or cancelled.

### Snooze Alarms from the Watch

The third page of the watch app shows a bell.

- "Alarms active" means no snooze is running.
- "Snoozed until" with a time means alarms are snoozed. The bell also shows the minutes that are left.

Tap the bell to open **Snooze Alerts**. You can choose **Snooze 15 min**, **Snooze 1 hr**, **Snooze 3 hrs** or **Snooze 6 hrs**. While a snooze is running, **End Snooze** stops it early.

The snooze is applied in Trio on your iPhone, the same as [Snooze All Alarms](../notifications/trio-notifications.md#snooze-all-alarms) there. A snooze set on the iPhone also shows on the watch. Trio's alarm notifications on the watch offer the same snooze choices.

Snoozing works in every [Watch Usage Mode](#watch-usage-mode).

!!! warning
    A snooze silences alarms you may need. Read [Snoozing Alarms](../notifications/trio-notifications.md#snoozing-alarms) to learn which alarms a snooze does and does not silence before you rely on it.

### Apple Watch Settings

These settings are in Trio on the iPhone under `Settings > Devices > Smart Watch > Apple Watch`.

#### Confirm Bolus Faster
**Default:** _OFF_

When this is on, you need fewer turns of the Digital Crown to confirm a bolus on the watch. It only changes the number of turns. The safety checks stay the same.

Leave this off if you worry about confirming a bolus by accident.

#### Watch Usage Mode
**Default:** _Companion_

Watch Usage Mode limits what can be started from the Apple Watch. It is useful when the watch is worn by a child, or is often left unlocked, and you do not want it to be able to change insulin delivery.

| Mode | Bolus, carbs and meals | Overrides and temporary targets | View data and snooze alarms |
|---|:---:|:---:|:---:|
| **Companion** (default) | Yes | Yes | Yes |
| **Adjustments** | No | Yes | Yes |
| **View** | No | No | Yes |

- The watch hides the buttons for actions the selected mode does not allow. If a screen for such an action is already open when you change the mode, the watch closes it.
- Trio on the iPhone also refuses those requests. So a watch app that has not updated yet cannot get around the setting. The watch then shows "Not allowed by the Watch Usage Mode in Trio settings."
- The mode can only be changed in Trio on the iPhone, not on the watch.

!!! warning "What Watch Usage Mode does not do"
    - It only limits the Trio **watch app**. It does not limit Trio on the iPhone, [Shortcuts](../features/shortcuts.md), or [Remote Control](../features/remote-control.md).
    - In **Adjustments** mode the watch can still start and stop overrides and temporary targets. These change how much insulin Trio gives. Choose **View** if the watch should not be able to change anything.
    - Alarms can be snoozed from the watch in every mode, including **View**.
    - Anyone who can open Trio settings on the iPhone can change the mode.

#### Show Forecast on Watch
**Default:** _OFF_

Shows Trio's glucose forecast on the chart page of the watch app.

#### Critical Alerts on Watch
**Default:** _OFF_

When this is on, the **Urgent Low** alarm that the watch raises for its **own** readings sounds even when the watch is in Silent Mode. The watch asks for permission the first time.

This only applies when the watch is reading your sensor itself. See [Read on Apple Watch](#read-on-apple-watch) and [Alarms from the watch's own readings](#alarms-from-the-watchs-own-readings).

#### Watch Battery to Nightscout
**Default:** _OFF_

When this is on, the watch reports its battery level, and whether it is charging, to the iPhone. Trio adds this to the device status it uploads to Nightscout, where follower apps can show it.

It is off by default because anyone who can see your Nightscout site can see it too. See [Nightscout](../services/nightscout.md).

#### Read on Apple Watch

This section is only shown when your CGM (continuous glucose monitor) can share its connection with the watch. In Trio v1.1.0 this works with the **Dexcom G7** and **Dexcom G6** CGM types in Trio.

With **Read on Apple Watch** on, the watch can get readings straight from your sensor. This helps when your iPhone is out of reach.

- The watch shows the readings from your iPhone first. If they stop coming, the watch reads the sensor itself.
- You then see a small watch symbol to the left of the glucose bubble. The symbol turns yellow when the sensor needs attention (for example warm-up) and red when the sensor has failed or expired.
- The Apple Watch settings screen only shows whether it is **On** or **Off**. To change it, tap **Open CGM Settings** and use the **Read on Apple Watch** switch in your CGM's settings.

!!! warning "Readings on the watch do not keep Trio looping"
    Readings that the watch takes itself stay on the watch (and optionally go to Nightscout, see below). They are **not** passed to Trio on the iPhone and Trio does not dose from them. While your iPhone has no readings, Trio cannot adjust your insulin, even though the watch shows your glucose. Your pump continues as it does whenever Trio stops looping.

##### Upload Watch Readings to Nightscout
**Default:** _OFF_

When your iPhone stops getting readings, the watch sends its own readings to Nightscout, so your followers still see them.

The watch needs internet for this, through your iPhone, Wi-Fi or cellular. Without it, the watch sends the readings later, up to one day after they were taken.

##### Alarms from the watch's own readings

While the watch is using its own readings because the iPhone's readings have stopped, the watch raises glucose alarms itself. It uses the alarm thresholds you set in Trio on the iPhone. If the Low or High alarm is off in Trio, the watch does not raise that alarm either.

The watch cannot play the iPhone's alarm sounds. You can tell the alarms apart by their taps on your wrist:

| Alarm | Taps | Repeats while it lasts |
|---|---|---|
| **Urgent Low** | Three strong taps, a short pause, then again, for about 30 seconds or until you open Trio on the watch | Every 5 minutes |
| **Low Glucose** | One strong tap | Every 15 minutes |
| **High Glucose** | Two short taps | Every 60 minutes |

- A snooze silences the Low and High alarms on the watch. **Urgent Low is not silenced by a snooze.**
- The tap patterns are only felt while watchOS keeps the Trio watch app running. Otherwise you get a normal notification with the standard tap.
- Turn on [Critical Alerts on Watch](#critical-alerts-on-watch) if the Urgent Low alarm should sound in Silent Mode.

!!! warning
    Do not rely on the watch as your only low glucose alarm. A watch can be out of battery, out of range of the sensor, or have the Trio app closed by watchOS.

#### Complication Settings

A complication is a small piece of information on your watch face. Trio offers five. Add them in the watch face editor under **Trio**.

| Complication | Shows |
|---|---|
| **Trio Glucose** | Glucose and trend. |
| **Trio Gauge** | Glucose inside a ring that fills from low to high. Rectangular slots add IOB and COB. |
| **Trio IOB** | Insulin on board first, with COB and glucose alongside. |
| **Trio Chart** | Glucose and IOB next to the last three hours of readings. Rectangular slots only. |
| **Trio Loop** | Whether Trio is looping. Green: looped in the last 5 minutes. Yellow: up to 10 minutes ago. Red: longer ago. Below is the time of the last loop. |

| Setting | Default | What it does |
|---|---|---|
| **Corner Label** | IOB | The curved text on Trio Glucose corner slots. |
| **Small Line** | Delta | The text under the glucose on Trio Glucose circular slots, beside the ring on Trio Gauge rectangular slots, and the second line of Trio Chart. |
| **Mark Stale After** | 15 min | Once the reading is older than this, the glucose shows `--` with the reading's age. IOB and COB show `--` when the loop has not run within that time. You can choose 10 to 30 minutes in steps of 5. |
| **Color Mode** | Color | **Color**: the glucose number uses the same colors as Trio on your iPhone. **Monochrome**: the glucose number is white. |

For **Corner Label** and **Small Line** you can choose **Nothing**, **IOB**, **COB**, **Delta** (the change since the last reading) or **Loop Age** (minutes since the last loop). Trio IOB has a fixed layout, so only **Mark Stale After** applies to it.

**Complication Previews** shows what each complication looks like with your settings. The previews use sample data, not your own.

!!! warning "Complications can show old numbers"
    When the watch app is closed, watchOS limits how often complications refresh. They can fall behind the iPhone, sometimes by a lot. Always check the age of the reading before you act on a number from a complication. If you want every reading on your watch face, use the Contact Image below.

#### Contacts Configuration

Under **Contact Image**, tap **Contacts Configuration**.

Trio can draw your data into the photo of a contact on your iPhone. You pick what it shows, like glucose, trend, IOB, COB or the last loop. Add that contact to a watch face with the Contacts complication. Unlike the Trio complications, the Contact Image changes with every new reading.
<!-- TODO: Add contacts configuration instructions -->

- - -

## Garmin

Garmin watches only display data and do not allow interaction for adding carbs or insulin. Two components can be installed on Garmin watches: a watch face that continuously displays information, and a data field that shows glucose information during activities.
Both components are independent of each other.
Trio sends the data to the watch itself. You add the watch to Trio through the Garmin Connect app, and the watch needs to be connected to the phone that runs Trio.
The watch face updates with Trio loop cycles.

### Releases
The supported watch faces and data fields may be offered in the Garmin Connect IQ store. If you cannot find them there for your watch, the watch app needs to be individually compiled for your watch model. You can do this yourself using VS Code with the monkeyC plugin and a Garmin SDK. If not, see the link below for the released watches.

### How to do it
1. Choose a folder on your Mac and get the latest release from [this GitHub repo](https://github.com/mountrcg/garminWatch).
2. You need `*.prg` files for your watch model from the release and OpenMTP from [OpenMTP](https://openmtp.ganeshrvel.com) to transfer them to the watch.
3. Install and start OpenMTP.
4. Connect your Garmin watch via a data USB cable to the MacBook and allow the USB connection. The Garmin watch USB mode should be set to MTP.
5. Transfer `*.prg` files for your watch model to the `/GARMIN/APPS` folder.
6. Wait for the transfer to finish and disconnect the watch.
7. Add the Garmin watch in Trio settings: `Settings > Devices > Smart Watch > Garmin > Add Device`. Trio opens Garmin Connect so you can pick the watch.
8. Set up what Trio sends to the watch. See [Garmin App Settings](#garmin-app-settings).
9. Choose the Trio watch face on the watch and enjoy.

### Garmin App Settings

Once a Garmin watch has been added, `Settings > Devices > Smart Watch > Garmin` opens the **Garmin App Settings** screen. Tap **Garmin Devices** at the top left to go back to the list of watches, where you can add a watch or swipe to remove one.

| Setting | Default | What it does |
|---|---|---|
| **Watchface Selection** | Trio | Which watch face Trio sends data to: **Trio**, **Swissalpine**, or **Complication**. **Complication** is not a watch face. It is a watch app that offers glucose, IOB, COB and sensitivity ratio as complications, for use with any watch face that has Connect IQ complication slots. |
| **Disable Watchface Data** | ON | While this is on, Trio sends **no** data to the watch face. Switch it off to start sending data. |
| **Datafield Selection** | Trio | Which data field Trio sends data to: **Trio**, **Swissalpine**, or **None**. It works independently of the watch face. Choose **None** if you do not use a data field. |
| **Data Choice 1** | COB | An extra value shown on the watch: **COB**, **ISF** (insulin sensitivity factor) or **Sens Ratio** (sensitivity ratio). |
| **Data Choice 2** | TBR | A second extra value: **TBR** (temporary basal rate) or **evBG** (eventual glucose, the glucose Trio's algorithm currently predicts you will end up at). |

!!! warning "Switching watch faces"
    - Change **Watchface Selection** in Trio **before** you switch the watch face on your Garmin watch. Trio then stops sending data and shows **Watchface Changed**. Switch the watch face on the watch, then tap **Resume Data Transmission**.
    - If you want to use a watch face that does not show Trio data, switch **Disable Watchface Data** on first. Otherwise the Trio watch face may not get current data when you go back to it, and you may have to install it on the watch again.

### Hints
The watch face will not display information after another has been used. In that case, you have to uninstall the Trio watch face and reinstall it. No similar side effects occur with the data field. Using the [Disable Watchface Data](#garmin-app-settings) switch as described above helps to avoid this.

If you use more than one phone with Garmin Connect and the same Garmin watch, the connection between watch and phone can become unreliable, depending on which phone is nearby.

If your watch is not listed in the Release section, please ask about it in the Garmin channel on Discord.

!!! note
    The values on a Garmin watch can be out of date, for example when the watch has lost its connection to the phone. Check Trio on your iPhone before you make a treatment decision.

- - -
