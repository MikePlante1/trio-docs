# User Interface
## Trio User Interface

![Trio 1.0 UI](img/light_vs_dark_mode.png){width="600"}
{align="center"}

- - -

## Main Screen

**The main screen of Trio can be divided into four sections:**

![Trio Main Screen](img/light_mode_sections.png){width="500"}
{align="center"}

Use the links below to learn more about each section:  
[Current Status](#current-status) | [Graph & History](#graph-and-history) | [Adjustment Status](#adjustment-status) | [Action Buttons](#action-buttons)

!!! note "Screenshots"
    Some images on this page were taken with an earlier version of Trio. The layout in v1.1.0 differs in places. The text describes v1.1.0.

- - -

### Current Status

The Current Status section functions as an easy reference point for a variety of important data points.  
Use the tabs below to learn more about each section:  

![Trio Current Status](img/current_status.png){width="400"}
{align="center"}  

<div class="grid" markdown>

=== "Current Glucose"
    Here you will find a centered bobble containing your current glucose reading, the time since the last glucose reading, the change in glucose from the previous reading, and an arrow that indicates the trending direction of your glucose.

    - **Trend arrow:** the pointer on the edge of the bobble turns to show whether glucose is rising, steady or falling. When your CGM reports a fast change, extra small arrows are added to the pointer: one extra arrow for a double arrow (rising or falling quickly) and two extra arrows for a triple arrow (changing very quickly).
    - **Old readings:** if the newest reading is more than 12 minutes old, the number is replaced by dashes, because Trio does not loop on readings that old.
    - **HIGH:** a reading of 400 mg/dL (22.2 mmol/L) is shown as "HIGH".
    - **Sensor status:** during sensor warmup, and near the end of a sensor's life, a ring around the bobble and a small tag below it show the sensor progress or time left. If the sensor has a problem, for example signal loss or a failed sensor, the bobble shows a symbol and a short message instead of a glucose value.
    - **Add CGM:** if no CGM is set up yet, the bobble shows "Add CGM".
    - **Tap** the bobble to open your CGM settings.

    ![Current Glucose](img/current_glucose.png){width="300"}
    {align="center"}
    
    !!! tip "Pro Tip"
        Press and hold the bobble to open the alarm snooze options. See [Snoozing Alarms](../configuration/settings/notifications/trio-notifications.md#snoozing-alarms).
    
=== "Pump Info"

    The pump panel is to the left of the bobble. Tap it to open your pump settings. If no pump is set up yet, it shows "Add pump". If the pump reports a status that needs your attention, a short status message is shown here instead of the usual values.

    === "Omnipod Users"
        ![Pump Info Omnipod](img/pump_info_omnipod.png){width="300"}
        {align="center"}
    
        * **Reservoir Status:** Units Remaining in your pod  
        * **Remaining Pod Life:** Remaining time left on your current pod  
        **Keep in mind:** 50+ U means more than 50 units of insulin are left. Omnipod only provides an exact value for the reservoir if the amount is less than 50 Units. 
    
    === "Other Pumps"
        ![Pump Info Medt](img/pump_info_medt.png){width="300"}
        {align="center"}
    
        * **Reservoir Status:** Units remaining in your reservoir  
        * **Pump Battery:** Pump battery percentage remaining. This is only shown for pumps that report a battery level.  
    

=== "Loop Info"
    To the right of the bobble, you will find the current looping status and the time since the last loop cycle. Below that, next to an arrow icon, is your **eventual glucose**: the glucose level Trio forecasts you will end up at. Tap the loop indicator to open the Loop Status screen with details of the last loop cycle.
    
    ![Loop Info](img/loop_info.png){width="300"}
    {align="center"}
    
    In **Closed Loop**, the Loop Indicator is a full circle. It tells you how long it has been since the last loop cycle using specific colors:
        
    <span style="color: #6FCE96;">:fontawesome-regular-circle:</span> **Green:**  
        It has been **_5 minutes or less_** since a successful loop cycle
        
    <span style="color: #FFC145;">:fontawesome-regular-circle:</span> **Yellow:**  
        It has been **_6-10 minutes_** since a successful loop cycle
        
    <span style="color: #EB5757;">:fontawesome-regular-circle:</span> **Red:**  
        It has been **_10+ minutes_** without a successful loop cycle
        
    <span style="color: #d9d9d9;">:fontawesome-regular-circle:</span> **Grey:**  
        No data or not enough data to complete a loop cycle

    While a loop cycle is running, a spinner is shown with the word "looping". If you have set a temporary basal rate on the pump yourself, the indicator shows "Manual".

    In the other dosing modes the circle is drawn **open** (with a gap on each side) and no time is shown next to it:

    - **Open Loop:** Trio does not change your insulin. The ring is green while your devices are communicating with Trio and red when there is a device problem.
    - **Low Glucose Suspend:** the ring has a raised hand symbol in the middle.
    - **Basal Testing:** the ring has a waveform symbol in the middle.

    In the last two modes the ring colour follows the same green, yellow and red timing as in Closed Loop.
        
    !!! tip "Pro Tip"
        If you pull down on the main screen, it will force a loop cycle. "Forcing loop…" is shown while it runs. This is not available in Open Loop.
    
=== "Current Metrics"
    Below the bobble is a row with your current **COB** (fork and knife icon), your current **IOB** (syringe icon) and the **alarm bell**. COB and IOB were determined by the calculations made in the most recent loop cycle. The current basal rate is no longer in this row. It is shown at the top right of the chart.
    
    ![Current Metrics](img/current_metrics.png){width="300"}
    {align="center"}

    **Alarm bell**

    - A bell means your alarms are active. Tap it to open the snooze options.
    - While alarms are snoozed, the bell changes to a crossed-out bell with the time remaining, for example "45m" or "1h 30m". Tap it to change or end the snooze.
    - Pressing and holding the glucose bobble opens the same snooze options.

    What a snooze does and does not silence is explained in [Snoozing Alarms](../configuration/settings/notifications/trio-notifications.md#snoozing-alarms).

    **While you touch the chart**

    When you press and hold on the chart, this row temporarily shows the time, glucose, IOB and COB for the point under your finger.

</div>

- - -

### Graph and History

The middle of the screen graphs your blood sugar data and entered carbs overlaid with Trio's insulin delivery and glucose forecasting.  
Use the tabs below the image to learn more about each section.  

Two small labels sit on top of the chart:

- **Top left: active Therapy Profile.** If you have more than one [Therapy Profile](../configuration/settings/therapy/therapy-profiles.md), the name of the active profile is shown here with a person icon. With only one profile, nothing is shown. See [The Active Profile on the Home Screen](../configuration/settings/therapy/therapy-profiles.md#the-active-profile-on-the-home-screen).
- **Top right: current basal rate.** This is the rate the pump is delivering now, in U/hr. It shows "Suspended" when the pump is suspended, and a raised hand icon when the temporary basal was set by you on the pump.

**Chart gestures**

- **Drag** to move the chart through time.
- **Pinch** to zoom smoothly, between one hour and a full day on screen.
- **Double-tap** to step through the zoom presets of 6, 12 and 24 hours.
- **Press and hold** to inspect a single reading with its IOB and COB. Keep your finger down and slide to move along the curve.

![Trio Graph and History](img/graph_and_history.png){width="400"}
{align="center"}

<div class="grid" markdown>

=== "Basal Adjustments"
    Here you will find the adjustments made to your basal delivery. See below for more details:  
    
    ![Basal Line](img/blue_basal_line.png){width="40" style="vertical-align: middle;"}  **Therapy Basal Reference Line:** The rate you entered in settings. (In Trio 0.2.x, this was called "Profile Basal Rate")  
    ![No Adjustment](img/no_adjustment.png){width="40" style="vertical-align: middle;"}  **No Basal Adjustment** Basal is being delivered at your current therapy basal rate.  
    ![Basal Increase](img/basal_increase.png){width="40" style="vertical-align: middle;"}  **Basal Increase** Basal increased above your current therapy basal rate.  
    ![Basal Decrease](img/basal_decrease.png){width="40" style="vertical-align: middle;"}  **Basal Decrease** Basal decreased below your current therapy basal rate.  
    
=== "Current & Previous Activity"
    This section shows a combined view of your previous, current, and forecasted activity.
    
        
    === "![Cone of Uncertainty](img/cone_of_uncertainty.png){width="20" style="vertical-align: middle;"}  **Cone of Uncertainty**"
        
        !!! info inline end "Graph Legend"
    
            <span style="color: #35c759;">:fontawesome-solid-circle:</span>  CGM Glucose Value  
            <span style="color: #35c759;">:fontawesome-solid-circle-dot:</span>  CGM Glucose Value (Smoothed)  
            <span style="color: red;">:fontawesome-solid-droplet:</span>  Manual Glucose Entry  
            ![Bolus Icon](img/bolus.png){width="15" style="vertical-align: middle;"}  Bolus (SMB or Manual)  
            ![Carb Icon](img/carb.png){width="15" style="vertical-align: middle;"}  Carb Entry  
            <span style="color: #a1845c;">:fontawesome-solid-circle:</span>  Fat-Protein Carb Equivalent (FPU)  
            ![Override Icon](img/override_icon.png){width="15" style="vertical-align: middle;"}  Override Active  
            ![Temp Target Icon](img/temp_target_icon.png){width="15" style="vertical-align: middle;"}  Temp Target Active  
            ![Target Glucose Icon](img/target_glucose.png){width="15" style="vertical-align: middle;"}  Target Glucose  
        
        
        This forecast option displays the full range of possible forecasted predictions as a simplified view of oref's four forecast lines.  
        
    === "![Forecast Lines](img/forecast_lines.png){width="20" style="vertical-align: middle;"}  **Forecast Lines**"
        
        !!! info inline end "Graph Legend"
    
            <span style="color: #35c759;">:fontawesome-solid-circle:</span>  CGM Glucose Value  
            <span style="color: #35c759;">:fontawesome-solid-circle-dot:</span>  CGM Glucose Value (Smoothed)  
            <span style="color: red;">:fontawesome-solid-droplet:</span>  Manual Glucose Entry  
            ![Bolus Icon](img/bolus.png){width="15" style="vertical-align: middle;"}  Bolus (SMB or Manual)  
            ![Carb Icon](img/carb.png){width="15" style="vertical-align: middle;"}  Carb Entry  
            <span style="color: #a1845c;">:fontawesome-solid-circle:</span>  Fat-Protein Carb Equivalent (FPU)  
            ![Override Icon](img/override_icon.png){width="15" style="vertical-align: middle;"}  Override Active  
            ![Temp Target Icon](img/temp_target_icon.png){width="15" style="vertical-align: middle;"}  Temp Target Active  
            ![Target Glucose Icon](img/target_glucose.png){width="15" style="vertical-align: middle;"}  Target Glucose  
        
        
        <span style="color: #1895ff;">:fontawesome-solid-circle:</span>  **IOB Forecast:** Forecasts future glucose readings based on the amount of insulin still active in the body  
        <span style="color: #6f62f3;">:fontawesome-solid-circle:</span>  **ZT Forecast:** Forecasts the worst-case future glucose reading scenario if no carbs are absorbed and insulin delivery is stopped until glucose begins to rise  
        <span style="color: #ffc246;">:fontawesome-solid-circle:</span>  **COB Forecast:** Forecasts future glucose readings by considering the amount of carbohydrates still being absorbed in the body  
        <span style="color: #d12bf7;">:fontawesome-solid-circle:</span>  **UAM Forecast:** Forecasts future glucose levels based on the difference between expected glucose and actual glucose readings
    
    - - -
        
    === "![Static Glucose](img/static_glucose.png){width="18" style="vertical-align: middle;"} Static Glucose Color"
        
        !!! info inline end "Threshold Graph Legend"
    
            ![High Threshold Static Icon](img/high_threshold_static.png){width="15" style="vertical-align: middle;"}  High Threshold   
            ![Low Threshold Static Icon](img/low_threshold_static.png){width="15" style="vertical-align: middle;"}  Low Threshold  
            <span style="color: #fe9607;">:fontawesome-solid-circle:</span>  Above Range Glucose  
            <span style="color: #35c759;">:fontawesome-solid-circle:</span>  In Range Glucose  
            <span style="color: #ff3131;">:fontawesome-solid-circle:</span>  Below Range Glucose      
            
        ![Static Color Graph](img/static_color_graph.png){width="300"}
        {align="center"}
        
    === "![Dynamic Glucose](img/dynamic_glucose.png){width="20" style="vertical-align: middle;"} Dynamic Glucose Color"
    
        !!! info inline end "Threshold Graph Legend"
    
            ![High Threshold Dynamic Icon](img/high_threshold_dynamic.png){width="15" style="vertical-align: middle;"}  High Threshold (=180)  
            ![Low Threshold Dynamic Icon](img/low_threshold_dynamic.png){width="15" style="vertical-align: middle;"}  Low Threshold (=70)  
            ![Above Target Icon](img/above_target_glucose_icon.png){width="15" style="vertical-align: middle;"}  Above Target  
            ![At Target Icon](img/at_or_near_target.png){width="15" style="vertical-align: middle;"}  At or Near Target  
            ![Below Target Icon](img/below_target_glucose_icon.png){width="15" style="vertical-align: middle;"}  Below Target  
            
            _*The colors of the threshold lines are also dynamic, so the exact coloring will depend on your settings_ 
        
        ![Dynamic Color Graph](img/dynamic_color_graph.png){width="300"}
        {align="center"}
    
=== "Active Insulin & Carbs"
    This section shows the decay of your active insulin and carbohydrates.  
    
    ![Active Insulin Carbs](img/active_ins_carb.png){width="300"}
    {align="center"}
    
    Insulin is shown in <span style="color: #7d8cf2;">blue</span> and carbs are shown in <span style="color: #ff8340;">orange</span>.
    
=== "Stats & Display Info"
    Here you will find the statistics panel and display information.
    
    ![Stats and Display](img/stats_and_display.png){width="300"}
        {align="center"}
    
    === "Statistics"
        The panel at the bottom of the main screen, just above the tab bar, shows a short summary of your statistics, for example your Time in Range, a range distribution bar, or your average glucose and GMI. Tap it to open the statistics view. You can learn more about the statistics page [here](features/statistics.md). What the panel shows is chosen in [Home Statistics Panel](../configuration/settings/features/user-interface.md#home-statistics-panel).

        The same panel is used for important notices. When one of these applies, it replaces the statistics until it is resolved:

        - **Notifications Disabled:** alarms cannot alert you. Tap to fix.
        - **Meal-Time Reminder:** a countdown with a stop button, while a [meal-time reminder](features/bolus-calculator.md#remind-me-to-eat) is running.
        - **Time Change Detected:** the pump clock differs from the phone.
        - **No Recent Glucose:** there has been no reading for more than 12 minutes. Tap to add a fingerstick reading.
        - A notice naming your dosing mode, when it is Low Glucose Suspend or Basal Testing.
        - **Max IOB is 0 U:** automated dosing is limited. Tap to review.
        - **Tidepool Login Required:** uploads to Tidepool are paused.
        - **New Release:** tap to see what is new in this version.
            
    === "Time Frame"
        There is no time frame button any more. The chart opens with 6 hours on screen. Double-tap the chart to step through 6, 12 and 24 hours, or pinch to zoom anywhere between one hour and a full day.
            
    === "Legend"
        Tapping the info button at the bottom right of the chart will open a detailed, in-app description of the chart gestures and of each item shown on the graph.

</div>

- - -

### Adjustment Status

Under the graph you'll find the current status of any adjustment currently active. Adjustments include boluses in progress, temp targets, and overrides. Tap the panel to open the Adjustments screen.  
Use the tabs below to learn more:    

<div class="grid" markdown>

=== "No Active Adjustment"
    ![No Active Adjustment](img/no_active_adjustment.png){width="300"}
    {align="center"}
    
    - This is the default view when there is no bolus-in-progress, active override, or active temp target
    - It reads "No Active Adjustment" and "Profile at 100%"
    
=== "![Bolus Active Icon](img/bolus_icon.png){width="10" style="vertical-align: middle;"} Bolus in Progress"
    ![Bolus in Progress](img/bolus_in_progress.png){width="300"}
    {align="center"}
    
    - Shows the status of current bolus, first "Initiating…" and then "Bolusing" with the amount delivered so far
    - Press the ![Cancel Icon](img/x_square.png){width="20" style="vertical-align: middle;"} to cancel the current bolus
    
=== "![Override Icon](img/icon_override.png){width="15" style="vertical-align: middle;"} Active Override"
    ![Active Override](img/override_active.png){width="300"}
    {align="center"}
    
    - Shows the name and details of the current override running, with a bar for the time remaining
    - Press the ![Cancel Icon](img/x_square.png){width="20" style="vertical-align: middle;"} to cancel the override
    
=== "![Temp Target Icon](img/target.png){width="15" style="vertical-align: middle;"} Active Temp Target"
    ![Active Temp Target](img/temp_target_active.png){width="300"}
    {align="center"}
    
    - Shows the name and details of the current temp target running, with a bar for the time remaining
    - Press the ![Cancel Icon](img/x_square.png){width="20" style="vertical-align: middle;"} to cancel the temp target

=== "Override and Temp Target Together"
    - An override and a temp target can be active at the same time. The panel is then split in two halves, the override on the left and the temp target on the right
    - Press the ![Cancel Icon](img/x_square.png){width="20" style="vertical-align: middle;"} and choose **Stop Override**, **Stop Temp Target** or **Stop All Adjustments**

</div>

- - -

### Action Buttons

At the bottom of the screen, you have a tab bar with four tabs (Main, History, Adjustments and Settings) and the round treatment button in the middle. Use the tabs below to learn more about each section:  

How the tab bar looks depends on your iOS version and device:

- **iOS 26 and newer:** Trio uses the new iOS "glass" tab bar. The tabs are shown as icons without text.
- **Older iOS versions:** Trio uses the classic tab bar, with a text label under each icon.
- **Foldable iPhones with a wide screen:** when iOS places the tab bar vertically at the side of the screen, the treatment button moves into that side bar with it.

The tabs and the treatment button do the same thing in every layout.

![Trio Actions](img/actions.png){width="400"}
{align="center"}

<!-- Intentionally left off the "s" in the nested Adjustments tab title because it keeps jumping to the Adjustments tab above -->

<div class="grid" markdown>

=== "![Main Icon](img/icon_main.png){width="15" style="vertical-align: middle;"} Main"
    This button takes you back to the home screen no matter where you are in the app.
    
=== "![History Icon](img/icon_history.png){width="15" style="vertical-align: middle;"} History"
    This button brings up the History screen. Here you will find previous treatments, meal entries, glucose readings & manual glucose entries, and previous use of adjustments. Here you can add a finger stick glucose entry by tapping **Add Glucose +** at the top right. The **Statistics** button at the top of the screen opens the statistics view.  

    Before anything is deleted, Trio asks you to confirm ("Delete Insulin?", "Delete Carbs?", "Delete Glucose?").  
    **More information about each tab:**
    
    === "Treatments"
        - Scroll to see previously enacted Temp Basals, Boluses, SMBs and other pump events. External insulin entries are marked "External"
        - Use **Filter** to choose which types of entries are listed
        - Swipe left to delete inaccurate bolus and SMB entries. You cannot delete Temp Basal entries
        - Only delete an insulin entry if that insulin was really not delivered. Deleting insulin that was delivered makes Trio believe you have less insulin on board than you do
        
    === "Meals"
        - Scroll to see previously entered carb, fat, and protein entries
        - Swipe left to edit or delete inaccurate entries. In the editor you can change the carbs, fat, protein, time and note, then tap **Save and Update**. Trio replaces the old entry and recalculates
        - Fat and protein carb equivalents (FPUs) are listed as "Fat / Protein". Deleting a meal also deletes all of its FPU entries
        - Tap "Show Future" or "Hide Future" to expose and remove future carb entries (This does not delete them, only allows you to see or not see them)
        
    === "Glucose"
        - Scroll to see previous glucose readings
        - Swipe left to delete inaccurate entries
        - CGM readings are marked with their trend arrow and finger stick readings are marked with "🩸"
        - If glucose smoothing is on, the smoothed value is shown in brackets next to the reading
        
    === "Adjustment"
        - Scroll to see previous temp targets and overrides that have been enacted
        - Temp Targets are indicated by a green target icon
        - Overrides are indicated by a purple time icon
        
=== "<span style="color: #7d8cf2;">:fontawesome-solid-circle-plus:</span> Carb & Bolus Entry"
    This button opens the Treatments screen, also known as the [bolus calculator](features/bolus-calculator.md).

    If [Quick-Pick Treatments](features/bolus-calculator.md#quick-pick-treatments) is turned on, pressing and holding this button opens the Quick-Pick Treatments sheet instead.
    
=== "![Adjustments Icon](img/icon_adjust.png){width="15" style="vertical-align: middle;"} Adjustments"
    This button opens the Overrides and Temp Targets screen.  
    More information about each option:
    
    === "Overrides"
        - Add an override by tapping **Add Override +** at the top right
        - With an override, you can:
            - Name your override to save it as a preset
            - Increase or decrease basal by a percentage (40% to 150%)
            - Attribute that % change to both ISF and CR, just one of them, or neither of them
            - Override your target glucose
            - Allow, disable or disable on schedule all SMBs
            - Override your Max SMB Basal Minutes and/or Max UAM Basal Minutes
            - Enable indefinitely or for a set length of time
        - You can save it as a preset to enact later or start the override now
            - If you need to edit or delete a preset override, just swipe left on the override
            - Press, hold and drag a preset to change the order
        - While an override is running, tap the "… is running" bar at the top to edit it, or tap **Stop Override**
        - More details are on the [Overrides](features/overrides.md) page
        
    === "Temp Targets"
        - Add a temp target by tapping **Add Temp Target +** at the top right
        - With a Temp Target, you can:
            - Name your temp target to save it as a preset
            - Set your temporary target glucose (80 to 200 mg/dL, 4.4 to 11.1 mmol/L)
            - Choose a standard or custom sensitivity adjustment, if your Target Behavior settings allow it
            - Set it to start now or in the future
            - Set the duration of your temp target
        - You can save it as a preset to enact later, start the temp target now, or set a start time for a future time and/or date.
            - If you need to edit or delete a preset temp target, just swipe left on the temp target
            - Press, hold and drag a preset to change the order
        - Temp targets with a future start time are listed under **Scheduled Temp Targets**
        - More details are on the [Temporary Targets](features/temp-targets.md) page
                
=== "![Settings Icon](img/icon_settings.png){width="15" style="vertical-align: middle;"} Settings"
    This button opens the settings menu. At the top is **Dosing Mode** (called "Closed Loop" in earlier versions). Below it you will find the menus listed here, with links to the matching pages in these docs:

    - [Dosing Mode](../configuration/settings/closed-loop.md)
    - [Devices](../configuration/settings/devices/index.md)
    - [Therapy](../configuration/settings/therapy/index.md)
    - [Algorithm](../configuration/settings/algorithm/index.md)
    - [Features](../configuration/settings/features/index.md)
    - [Notifications](../configuration/settings/notifications/index.md)
    - [Services](../configuration/settings/services/index.md)
    - Support & Community
    
</div>

- - -
