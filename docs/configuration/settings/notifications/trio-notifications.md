# Notifications
Notifications give you important Trio information without requiring you to open the app. It is essential that these are allowed in your iPhone system settings. You can tailor them to your needs in this section.

You may notice a few different alerts and warnings in regards to notifications. Click on the tabs below to see what they are and how to remedy them.  

<div class="grid" markdown>

=== "Notifications ON"
    You are good to go! Your notifications are turned on. Proceed to the options on the app screen to customize your alarms and notifications.
    
    ![Notifications On](img/notifications-on.PNG){ width="300px" }
    {align=center}
    
=== "Notifications OFF"
    Your notifications are off. Open iOS Settings and enable them
    
    ![Notifications OFF](img/notifications-off.PNG){ width="200px" }
    {align=center}

=== "Notifications Warning Popup"
    If notifications are off, this warning will pop up on the notifications screen. Follow the instructions to turn them on in iOS Settings.
    
    ![Notifications Warning Popup](img/notifications-warning.PNG){ width="200px" }
    {align=center}

=== "Safety Notifications Warning"
    If you ignore the warnings, you will see this banner across the top of the main Trio screen. Tap the warning and follow the instructions to resolve the issue.
    
    ![Notifications OFF Warning](img/safety-notifications-off.png){ width="200px" }
    {align=center}

</div>

## The Notifications Screen

Open **Settings > Notifications** in Trio. The screen has four sections:

| Section | What is in it |
|---|---|
| **Mute Trio Alarms** | The **Snooze All Alarms** button. See [Snoozing Alarms](#snoozing-alarms). |
| **Manage iOS Preferences** | Shows whether iOS notifications for Trio are **On** or **Off**, and an **Open iOS Settings** shortcut. |
| **Notification Center** | [Glucose Alarms](#glucose-alarms), [Device Alarms](#device-alarms) and [Day & Night Windows](#day-night-windows). |
| **Other Notifications** | [Live Activity](live-activity.md) and [Calendar Events](calendar-events.md). |

!!! warning "Alarms are a backup, not a guarantee"
    Trio's alarms depend on your iPhone, on iOS permissions, on the Trio app still running, and on your CGM (continuous glucose monitor) delivering readings. Any of these can fail. Do not rely on Trio alarms as your only warning of low or high glucose. Check your glucose regularly and keep a backup method for alerts if you or your care team think you need one. This page is not medical advice.

- - -

## iOS Permissions

Trio needs these iOS permissions for alarms to reach you:

| Permission | Where it is asked | What it is for |
|---|---|---|
| **Notifications** | During onboarding | Every banner, lock screen notification, sound and app badge. Without it, Trio can only show alarms inside the open app. |
| **Time Sensitive Notifications** | iOS Settings > Trio > Notifications | Lets Trio's alarms be delivered right away instead of being held back, for example in a notification summary. Keep this turned on. |
| **Alarms** (iOS 26 and newer only) | During onboarding. If you set up Trio before v1.1.0, Trio asks the next time you open the app. | Lets Trio ring alarms that have **Override Silence & Focus Mode** turned on, even when the iPhone is silenced, a Focus is on, or iOS has paused Trio in the background. |

!!! important "Allow the Alarms permission on iOS 26 and newer"
    If you tap **Don't Allow** on the alarms prompt, Trio falls back to playing override alarms itself. That fallback can only play while Trio is still running. You can change the permission later in iOS Settings > Trio.

Trio does not use Apple's separate "Critical Alerts" permission. Standard builds of Trio do not include it, so you will not see a Critical Alerts switch for Trio in iOS Settings.

### When an Alarm Can Break Through Silent Mode or a Focus

Every glucose alarm and every device alarm tier has an **Override Silence & Focus Mode** switch. What happens depends on that switch and on your iOS version:

| Alarm setup | What to expect |
|---|---|
| **Override Silence & Focus Mode** is OFF | The alarm is sent as a Time Sensitive notification. It follows the iPhone's silent mode and volume. A Focus can hide or silence it, unless you allow Time Sensitive notifications or the Trio app in that Focus in iOS Settings. |
| Override is ON, iOS 26 or newer, **Alarms** permission allowed | iOS itself rings the alarm, with a **Stop** button. This works with silent mode on and with a Focus on. Once Trio has handed the alarm to iOS, it rings even if iOS pauses Trio a moment later. |
| Override is ON, iOS older than 26, or iOS 26 and newer with the Alarms permission denied | Trio plays the alarm sound itself and vibrates. This ignores silent mode and Focus, but it **only works while Trio is running**. If iOS has paused or closed Trio, or you force-closed it, you only get a normal notification, which silent mode or a Focus can silence. |
| Override is ON but **Play Sound** is OFF | No alarm sound is played at all. You only get the banner and notification. |

More details that matter:

- Trio has to be running, in the foreground or background, to notice a glucose or device problem and raise an alarm. If Trio was force-closed, or iOS has stopped it, glucose alarms are not raised at all. The only exception is the [Trio Not Active](#trio-not-active) warning, which is scheduled in advance.
- An override alarm rings for a short burst, between about 6 and 30 seconds depending on the tone. It does not ring continuously until you respond.
- When Trio plays the alarm itself (third row above), it tries to raise a very low iPhone volume to about half for the duration of the alarm, then puts it back. This is not always possible when Trio is in the background, so the alarm can be quiet if your volume is turned down.
- An alarm that is snoozed, disabled, or outside its [Day or Night window](#day-night-windows) does not fire, whatever the override switch says.
- Bluetooth speakers, headphones and CarPlay can change where the sound plays.

!!! warning "Test your alarms"
    After changing alarm settings, a Focus, or your iOS version, check that you can hear an alarm in the situations that matter to you, such as overnight with the phone silenced. Use the play button in the tone picker to preview a sound, and remember that the preview follows the silent switch while a real override alarm does not.

- - -

## Snoozing Alarms

Snoozing mutes alarms for a while. There are two kinds of snooze.

### Snooze All Alarms

This mutes Trio's alarms for a duration you choose.

1. Tap **Snooze All Alarms** in **Settings > Notifications**. You can also tap the bell button on the main screen, or press and hold the glucose reading on the main screen.
2. Pick **Snooze 15 min**, **Snooze 1 hr**, **Snooze 3 hrs** or **Snooze 6 hrs**.

While a snooze is active:

- The bell button on the main screen shows a crossed-out bell and the time remaining.
- The **Snooze Alerts** sheet shows "Snoozed until" with the end time. Swipe that row to the left and tap **End Snooze** to stop the snooze early.
- The same snooze options are offered on Trio's alarm notifications on the iPhone lock screen and on Apple Watch. See [Smart Watch](../devices/smart-watch.md) for the watch.

!!! warning "What Snooze All does not mute"
    - **Urgent Low Glucose** still fires, as long as its **Override Silence & Focus Mode** switch is on (the default). If you turned that switch off, Snooze All mutes Urgent Low Glucose too.
    - Alarms that are sent as critical still come through. This includes device alarms in the **Critical** tier (for example an occlusion, a pump fault, or Trio not looping for 2 hours), and any other device alarm tier where you turned on **Override Silence & Focus Mode**.
    - A meal-time reminder that you set yourself still fires.

### Dismissing a Single Alarm

When an alarm fires while Trio is open, it appears as a banner at the top of the screen. Several alarms stack; tap the stack to expand it.

Dismissing an alarm never switches it off for good. It snoozes **only that kind of alarm**:

| Action | Result |
|---|---|
| Tap the banner, or swipe it up | Snoozes that kind of alarm for 15 minutes. |
| Tap the moon icon on the banner, or press and hold the banner | Choose 15 minutes, 1 hour, 3 hours or 6 hours. |
| Tap **Snooze all (15 min)** above an expanded stack | Snoozes each alarm in the stack for 15 minutes. |
| Tap, swipe away or clear the notification on the lock screen | Snoozes that kind of alarm for 15 minutes. |
| Use a snooze action on the notification | Snoozes that kind of alarm for the chosen time. |
| Tap **Stop** on a ringing iOS alarm (iOS 26 and newer) | Stops the sound and snoozes that kind of alarm for 15 minutes. |

"That kind of alarm" means:

- For a glucose alarm: all alarms of the same type. Snoozing a Low Glucose alarm does not snooze Urgent Low Glucose, High Glucose or any other type.
- For a device alarm in the **Time-Sensitive** or **Normal** tier: all alarms in that tier.
- Device alarms in the **Critical** tier, and the "Trio Not Active" warnings, are only acknowledged. They are not snoozed, so they can fire again if the problem comes back or continues.

**Urgent Low Glucose** and critical alarms can only be snoozed for 15 minutes at a time.

- - -

## Glucose Alarms

**Settings > Notifications > Glucose Alarms** lists every glucose alarm Trio can raise. Alarms are grouped under **Enabled**, **Disabled** and, when it applies, **Handled by CGM App**.

![Glucose Alarms with their default settings](img/glucose-alarms.png){ width="300px" }
{align=center}

Trio comes with one alarm of each type:

| Alarm | Fires when | Default | On by default |
|---|---|---|---|
| **Urgent Low Glucose** | Glucose is at or below the threshold | 54 mg/dL (3.0 mmol/L) | Yes. Cannot be disabled. |
| **Low Glucose** | Glucose is at or below the threshold | 72 mg/dL (4.0 mmol/L) | Yes |
| **Falling Fast** | Glucose is dropping at least as fast as the chosen rate | 10 mg/dL per 5 minutes (0.5 mmol/L per 5 minutes), only when below 140 mg/dL (8.0 mmol/L) | No |
| **Low Glucose Soon** | Trio's forecast for 20 minutes from now is at or below the threshold | 72 mg/dL (4.0 mmol/L) | Yes |
| **High Glucose** | Glucose is at or above the threshold | 270 mg/dL (15.0 mmol/L) | Yes |
| **Rising Fast** | Glucose is rising at least as fast as the chosen rate | 10 mg/dL per 5 minutes (0.5 mmol/L per 5 minutes), only when above 140 mg/dL (8.0 mmol/L) | No |
| **Carbs Required** | The algorithm suggests eating at least this many grams of carbs to avoid a low | 10 g | Yes |

Tap an alarm to edit it. Tap **+** to add a second alarm of the same type, for example a different Low Glucose threshold at night. You can only add one when the existing alarm of that type is not set to **Day & Night**. Swipe left on an alarm to delete it. Trio always keeps at least one alarm of each type; turn off **Enabled** instead if you do not want it.

!!! note "Updating from an earlier version"
    The older settings **Play Alarm Sound**, **Always Notify Pump / CGM / Carb / Algorithm**, **Glucose Notifications** and **Add Glucose Source to Alarm** no longer exist. They are replaced by the alarms described on this page. Review your alarm thresholds after updating, because the new alarms start with the default values above.

### Who Alerts You: Trio or Your CGM App

Some CGM setups have their own app that already alerts you for low and high glucose. To avoid double alarms, Trio can leave those alerts to the CGM app. This is controlled by **Use CGM App Alerts** at the bottom of the Glucose Alarms screen.

| Your CGM setup | Who raises low, high and rate alarms |
|---|---|
| Dexcom G6 or ONE with the Dexcom app also running on this phone | The Dexcom app, unless you turn off **Use CGM App Alerts** |
| Dexcom G7 or ONE+ with the Dexcom app also running on this phone | The Dexcom app, unless you turn off **Use CGM App Alerts** |
| xDrip4iOS as the glucose source | xDrip4iOS, unless you turn off **Use CGM App Alerts** |
| Dexcom G6, ONE, G7, ONE+ or Stelo connected directly to Trio, without the Dexcom app | Trio |
| Any other CGM or glucose source (for example Libre, Nightscout, Medtronic Enlite, Syai) | Trio |

When the CGM app is in charge:

- Trio's **Urgent Low Glucose**, **Low Glucose**, **High Glucose**, **Falling Fast** and **Rising Fast** alarms move to the **Handled by CGM App** section and **do not fire in Trio**. This includes Urgent Low Glucose.
- **Low Glucose Soon** and **Carbs Required** still fire from Trio, because they are based on Trio's own forecast, which the CGM app cannot calculate.
- If your CGM has no companion app, the **Use CGM App Alerts** switch is greyed out and Trio handles the alarms.

!!! warning "Make sure someone is alerting you"
    If **Use CGM App Alerts** is on, check that low and high alerts are actually turned on and audible in your CGM app. Trio cannot see the CGM app's alert settings. If you are not sure, turn off **Use CGM App Alerts** so Trio alerts you too.

When a sensor is connected directly to Trio, Trio also raises that sensor's own alerts, such as "sensor expires soon", "sensor expired" or "sensor failed". These are [Device Alarms](#device-alarms).

### Alarm Settings {: #glucose-alarm-limits }

Each glucose alarm has the same set of options.

**General**

| Setting | What it does |
|---|---|
| **Name** | The title shown on the banner and notification. |
| **Enabled** | Turns the alarm on or off. Not shown for Urgent Low Glucose, which is always on. |
| **Override Silence & Focus Mode** | Lets the alarm break through silent mode and Focus, within the limits described in [When an Alarm Can Break Through Silent Mode or a Focus](#when-an-alarm-can-break-through-silent-mode-or-a-focus). Default: ON for Urgent Low Glucose, OFF for all other alarms. |

**Threshold**

| Alarm | Setting | Default | Range |
|---|---|---|---|
| Urgent Low Glucose | Urgent Low Threshold | 54 mg/dL (3.0 mmol/L) | 54 - 80 mg/dL (3.0 - 4.4 mmol/L) |
| Low Glucose | Low Threshold | 72 mg/dL (4.0 mmol/L) | 54 - 100 mg/dL (3.0 - 5.6 mmol/L) |
| Low Glucose Soon | Low Threshold | 72 mg/dL (4.0 mmol/L) | 54 - 100 mg/dL (3.0 - 5.6 mmol/L) |
| High Glucose | High Threshold | 270 mg/dL (15.0 mmol/L) | 100 - 400 mg/dL (5.6 - 22.2 mmol/L) |
| Carbs Required | Carbs Required Threshold | 10 g | 5 - 50 g |

Falling Fast and Rising Fast have two values each. See [Falling Fast and Rising Fast](#falling-fast-and-rising-fast).

**Active During**

Choose **Day & Night**, **Day** or **Night**. The times are set in [Day & Night Windows](#day-night-windows).

**Alert Sound**

| Setting | What it does |
|---|---|
| **Play Sound** | Default: ON. When OFF, the alarm shows a banner and notification but plays no sound, even with Override Silence & Focus Mode on. |
| **Tone** | Opens the tone picker. See [Alarm Sounds](#alarm-sounds). |

How the alarms behave:

- A glucose alarm fires once when the condition starts. It does not repeat while glucose stays past the threshold. It can fire again after glucose has recovered by 5 mg/dL (0.3 mmol/L) past the threshold and then crosses it again, or after a snooze ends while glucose is still past the threshold.
- Trio only raises glucose alarms from readings that are less than 12 minutes old. **If your CGM stops sending readings, glucose alarms stop too.**
- When Urgent Low Glucose is firing, Low Glucose stays quiet. When either is firing, Falling Fast and Low Glucose Soon stay quiet. When High Glucose is firing, Rising Fast stays quiet.
- **Low Glucose Soon** uses the lowest of Trio's forecast lines at 20 minutes ahead. It needs a recent loop calculation, so it does not work when Trio is not looping.
- **Carbs Required** is a suggestion from the algorithm, not a treatment instruction. Follow the low treatment plan you agreed with your care team.

### Falling Fast and Rising Fast

These two alarms watch how quickly glucose is changing, not its level. They are OFF by default.

| Setting | Alarm | Default | Range |
|---|---|---|---|
| **Fall Rate** (Drop in 5 Minutes) | Falling Fast | 10 mg/dL (0.5 mmol/L) | 5 - 30 mg/dL (0.3 - 1.7 mmol/L) |
| **Only When Below** | Falling Fast | 140 mg/dL (8.0 mmol/L) | 70 - 400 mg/dL (4.0 - 22.0 mmol/L) |
| **Rise Rate** (Rise in 5 Minutes) | Rising Fast | 10 mg/dL (0.5 mmol/L) | 5 - 30 mg/dL (0.3 - 1.7 mmol/L) |
| **Only When Above** | Rising Fast | 140 mg/dL (8.0 mmol/L) | 70 - 400 mg/dL (4.0 - 22.0 mmol/L) |

- The rate is the average change per 5 minutes, measured over the last 15 minutes. Trio needs at least 3 CGM readings covering at least 10 minutes, so a single jumpy reading does not set it off. Manually entered glucose values are not used.
- Falling Fast only fires while glucose is at or below **Only When Below**. Rising Fast only fires while glucose is at or above **Only When Above**.
- Falling Fast is an early warning. It is not a prediction that you will go low.

### Alarm Sounds

Tap **Tone** in any alarm to open **Choose Tone**. Tap the play button next to a sound to preview it.

| Choice | What it is |
|---|---|
| **Acoustic** | A set of sounds written for each alarm type. Use the **Urgency Level** slider to choose **Mild**, **Medium** or **Harsh**. Each level is a different recording, from gentle to hard to ignore. This is the default, at Medium. |
| **Electronic** | A second set in a different style, with the same **Mild**, **Medium** and **Harsh** levels. |
| **Voice** | A spoken alarm that says what is happening. Choose between two voices, **Amy** and **Bryce**. The voice alarms are in English. |
| **Other Sounds** | A list of simple tones, such as Alarm, Chime or Honk, that can be used on any alarm. |

!!! note
    A voice alarm announces your glucose situation out loud. Think about who else may hear it before choosing it.

### Show Glucose App Badge
**Default:** _OFF_

This setting is at the bottom of the Glucose Alarms screen. It adds your current glucose reading to the top right of the Trio app icon as a red notification badge.

!!! note
    Changing this setting takes effect on the _next_ glucose reading. In mmol/L, the badge shows the value multiplied by 10, because a badge cannot show a decimal point (for example, 5.6 mmol/L is shown as 56).

- - -

## Device Alarms

**Settings > Notifications > Device Alarms** controls how Trio presents alarms that come from your pump, a CGM connected directly to Trio, and Trio itself (for example when it stops looping).

You cannot change which events raise an alarm. Instead, every event belongs to one of three tiers, and you choose how each tier behaves. Open a tier to see the list of events under **Applies To (Cannot be changed)**. Which events can actually occur depends on your pump and CGM.

| Tier | Examples | Sound by default | Override Silence & Focus Mode by default |
|---|---|---|---|
| **Critical** | Occlusion, pump fault, reservoir empty, pump battery empty, Trio not looping for 2 hours | ON | ON |
| **Time-Sensitive** | Reservoir low, pump battery low, pod or patch expired, CGM sensor expiring or expired, glucose data stale | OFF | OFF |
| **Normal** | Pod or patch expiration reminder, time change detected, algorithm error | OFF | OFF |

With the default settings, only Critical device alarms make a sound. Time-Sensitive and Normal alarms show a banner and notification silently. Turn on **Play Sound** for a tier if you want to hear them.

Settings for each tier:

| Setting | What it does |
|---|---|
| **Enabled** | Turns the whole tier off or on. Not shown for the Critical tier, which is always on. |
| **Override Silence & Focus Mode** | See [When an Alarm Can Break Through Silent Mode or a Focus](#when-an-alarm-can-break-through-silent-mode-or-a-focus). Turning it on for the Time-Sensitive or Normal tier also means those alarms are no longer muted by **Snooze All Alarms**. Events in the Critical tier always override silence and Focus, even if you turn this switch off for that tier. To make the Critical tier silent, turn off **Play Sound** instead. |
| **Active During** | **Day & Night**, **Day** or **Night**. |
| **Play Sound** and **Tone** | Same as for glucose alarms. See [Alarm Sounds](#alarm-sounds). |

Tap **+** to add a variant of a tier for **Day** or **Night** only, for example a quieter tone at night. Trio uses the Day or Night variant when one matches the current time, and the **Day & Night** entry otherwise.

!!! warning "Think before turning off a tier or its sound"
    Disabling the Time-Sensitive tier hides events such as a low reservoir, an expired pod or stale glucose data. Turning off **Play Sound** on the Critical tier means an occlusion or pump fault will not make a sound from Trio. Your pump or pod may still beep on its own, but do not count on hearing it.

### Trio Not Active (Loop Not Running) {: #trio-not-active }

Trio warns you when it has not completed a loop cycle:

- A **Time-Sensitive** "Trio Not Active" notification at 20, 40, 60, 80 and 100 minutes after the last successful loop.
- A **Critical** "Trio Not Active" alarm at 120 minutes.

These follow the settings of the Time-Sensitive and Critical tiers above. As soon as Trio loops again, the remaining warnings are cancelled. With the default settings, the warnings from 20 to 100 minutes are silent banners and only the 120 minute alarm makes a sound.

!!! warning "These warnings may not break through silent mode"
    Trio schedules these notifications ahead of time so that iOS can deliver them even when Trio itself has stopped running. In that case they arrive as ordinary notifications. The sound that overrides silent mode and Focus can only be started while Trio is running. If your phone is silenced or in a Focus and Trio has stopped, you may only see the notification, not hear it.

Trio does **not** send these warnings while you are in open loop, while a manual temporary basal is running, or while the pump is suspended.

- - -

## Day & Night Windows {: #day-night-windows }

**Settings > Notifications > Day & Night Windows** sets two times that are shared by Glucose Alarms and Device Alarms.

| Setting | Default |
|---|---|
| **Day Starts** | 6:00 AM |
| **Night Starts** | 10:00 PM |

Night runs from **Night Starts** until **Day Starts** the next morning. An alarm set to **Day** only fires during the day window, and one set to **Night** only fires during the night window.

!!! warning
    If you set an alarm to **Day** only, add a matching **Night** alarm unless you really want no alarm of that type overnight. **Urgent Low Glucose** follows these windows too.
