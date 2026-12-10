# Live Activity

## Enable Live Activity
**Default:** _OFF_

With Live Activities enabled, Trio displays your current data on your phone's Lock Screen and the Dynamic Island. Once this is enabled, more settings appear: [Display Glucose Forecasts](#display-glucose-forecasts), [Lock Screen Widget Style](#lock-screen-widget-style) and [Watch/Carplay Widget Style](#watchcarplay-widget-style).

You find these settings in **Settings > Notifications > Live Activity**.

!!! note "Live Activities must be allowed in iOS"
    If Live Activities are turned off for Trio in iOS Settings, this screen only shows the message "Live Activities must be enabled under iOS Settings to allow Trio to display live data." and an **Open iOS Settings** button. Turn on Live Activities for Trio there, then return to Trio.

![Live Activity](img/live-activity.png){ width="600px" }
{ align=center }

!!! tip "Fix hidden Live Activity values on lock screen"
    
    If Trio Live Activities appear greyed out when your iPhone is locked and you want them to remain visible at all times, you need to adjust [this setting](#show-live-activity-values-on-locked-iphone).

### Show Live Activity Values on Locked iPhone

If **Trio Live Activities appear greyed out (blurred/hidden) when your iPhone is locked**, this is caused by a privacy setting in iOS.

![Trio Live Activities Values Hidden](img/trio-live_activities-values_hidden.png)
{align="center"}

To show all Live Activities even when the phone is locked:

- Open the Apple **Settings** app.
- Tap **`Face ID & Passcode`**.
- Enter your passcode if prompted.
- Scroll down to the **`Allow Access When Locked`** section.
- Enable the toggle for **Live Activities**.

!!! info "This setting affects all apps"
    
    Once enabled, Live Activities from Trio—and other apps—will be shown on the Lock Screen.

- - -

## Display Glucose Forecasts
**Default:** _OFF_

When enabled, the chart in the **Detailed** Live Activity on the Lock Screen also shows Trio's glucose forecasts. They are drawn the same way as on the main screen, as a cone or as lines. To switch between the two, change [Forecast Display Type](../features/user-interface.md#forecast-display-type).

!!! note
    A forecast is the algorithm's estimate, not a guarantee of where your glucose will go.

- - -

## Lock Screen Widget Style
**Default:** _Simple_

Customize your Live Activity on the Lock Screen by choosing between "Simple" or "Detailed". Both styles have a **Widget Configuration** option below the picker.

You'll find more details on both "Simple" and "Detailed" styles below:

<div class="grid" markdown>

=== "Simple"
    Trio's simple widget displays your current glucose reading, trend arrow, delta, and the timestamp of the current reading.  
    
    ![Simple Widget](img/la-simple.png){ width="500px" }
    { align=center }
    
    **Widget Configuration** for the Simple style has one setting, with a preview at the top:
    
    **Font Size** (Glucose Reading Font)  
    **Default:** _Large_  
    **Options:** _Small, Medium, Large, Extra Large_
    
    This changes the size of the glucose reading and its trend arrow. The delta and the time of the last reading are not affected. The sizes also follow your iPhone's text size setting.
    
=== "Detailed"
    The detailed widget displays your live glucose graph.  
    
    ![Detailed Widget](img/la-detailed.png){ width="600px" }
    { align=center }
    
    An active override or temporary target is also shown on the widget.
    
    **Widget Configuration** for the Detailed style lets you choose which information is shown next to the graph and in which order. There are 4 slots. By default they show Glucose, Trend, Delta, then IOB, COB and Last Updated. The available items are:
    
    - Glucose and Trend
    - Glucose and Trend (Colored)
    - Glucose, Trend, Delta
    - Glucose, Trend, Delta (Colored)
    - Glucose, Trend, Delta (Double Width), which takes up 2 slots
    - Glucose, Trend, Delta (Double Width, Colored), which takes up 2 slots
    - Insulin on Board (IOB)
    - Carbs on Board (COB)
    - Last Updated (time of the last loop cycle)
    - Total Daily Dose
    
    Drag an item to move it. Drag one up from **Available Widgets** to add it, or drop it back onto the list to remove it.

    ![Widget Configuration](img/widget-configuration.png){ width="400px" }
    { align=center }
    
</div>

- - -

## Watch/Carplay Widget Style
**Default:** _Simple_

The Trio Live Activity can also appear in the Smart Stack on a paired Apple Watch (this needs iOS 18 or newer) and, where your iOS version supports it, in CarPlay. This setting chooses how it looks there.

- **Simple** displays the current glucose reading, trend arrow, delta and the timestamp of the current reading.
- **Detailed** displays a glucose chart as well as the current glucose, delta and the timestamp of the current reading.

This is separate from the Trio Apple Watch app. See [Smart Watch](../devices/smart-watch.md) for the watch app and its complications.

- - -

## Dynamic Island

On iPhones with a Dynamic Island, the Live Activity also appears there while you use other apps.

- The compact view shows the current glucose reading with its trend arrow on the left and the delta on the right.
- Press and hold the Dynamic Island to expand it. The expanded view shows glucose, trend, delta and the time of the last update. If the Lock Screen style is **Detailed**, it also shows the glucose chart.
- Tap it to open Trio.

- - -

## Good to Know

- If the Live Activity shows "Live Activity Expired. Open Trio to Refresh", open Trio to restart it. iOS limits how long a Live Activity can run without the app being opened.
- The Live Activity can lag behind the Trio app, because iOS decides when it is refreshed. Check the time shown on it, and open Trio before making a treatment decision.
- Trio does not provide separate Home Screen or Lock Screen widgets for the iPhone. The Live Activity and the [Apple Watch complications](../devices/smart-watch.md) are the at-a-glance displays.

- - -
