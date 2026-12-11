# Temporary Targets

## What is a Temporary Target?
Temporary Targets, also called Temp Targets, are glucose targets set by the user for a short period of time. Temp targets can be used to increase or decrease insulin delivery.

There are multiple cases when a temp target may be useful. Below you will find a few examples. This list is not all-inclusive and you may find additional uses for temp targets as you use Trio.

In addition to temp targets, Trio also has a more customizable feature called [Overrides](overrides.md).

- - -

## How Do I Set a Temporary Target?
Temp Targets can be found under the Adjustments tab at the bottom of the Trio app screen. Choose **Temp Targets** at the top of the Adjustments screen.

You can also find your saved Temp Targets listed here, under **Temporary Target Presets**.

Temp targets can be set remotely using [Loop Follow](../../configuration/settings/features/remote-control.md) or automated using [Shortcuts](../../configuration/settings/features/shortcuts.md#temporary-target).

!!! warning "Not medical advice"
    A temp target changes how much insulin Trio delivers while it runs. Which target and duration suit you is individual. Discuss this with your care team and watch your glucose closely when you try a new temp target.

### Create a Temp Target

1. Tap **Add Temp Target +** at the top right of the Adjustments screen.
2. Fill in the options below.
3. Tap **Start Temp Target** to start it, or give it a name and tap **Save as Preset** to keep it for later.

| Option | What it does | Values |
| --- | --- | --- |
| **Name** | The name shown for a preset and on the main screen. | Free text |
| **Target Glucose** | The glucose target Trio uses while the temp target runs. It replaces the target from your therapy settings. | 80-200 mg/dL (4.4-11.1 mmol/L) |
| **Sensitivity Adjustment** | Only shown when the target is not 100 mg/dL (5.5 mmol/L) and the matching [Target Behavior](../../configuration/settings/algorithm/target-behavior.md) setting is on. **Standard** uses your Half Basal Exercise Target setting. **Custom** shows a slider to choose the insulin percentage for this temp target yourself. | Standard or Custom |
| **Start Time** | When the temp target begins. Choose a later time to schedule it. | Now or later |
| **Duration** | How long the temp target runs. A duration is required. Temp targets cannot run indefinitely. | Up to 23 hr 55 min, in steps of 5 min |

A temp target with a future start time is listed under **Scheduled Temp Targets** with the time until it starts. A preset cannot be saved with a future start time.

### How a Temp Target Changes Insulin Delivery

A temp target always changes the glucose level Trio aims for. It can also change how much insulin Trio gives overall:

- With [High Temp Target Raises Sensitivity](../../configuration/settings/algorithm/target-behavior.md#high-temp-target-raises-sensitivity) on, a target **above** 100 mg/dL (5.5 mmol/L) reduces insulin delivery. The form shows the result, for example "70% Insulin".
- With [Low Temp Target Lowers Sensitivity](../../configuration/settings/algorithm/target-behavior.md#low-temp-target-lowers-sensitivity) on, a target **below** 100 mg/dL (5.5 mmol/L) increases insulin delivery, up to your Autosens Max setting.
- With both settings off, only the target changes.

!!! note "15% minimum"
    Sensitivity changes from temp targets have a built-in minimum of 15%. Even a very high temp target cannot reduce insulin delivery below 15% of normal. Autosens Max limits how much insulin can be increased. Autosens Min does not remove the 15% minimum.

Whether SMBs are allowed during a temp target depends on your [SMB settings](../../configuration/settings/algorithm/smb-settings.md), for example [Allow SMB with High TempTarget](../../configuration/settings/algorithm/smb-settings.md#allow-smb-with-high-temptarget).

### Start, Edit and Stop

- **Start a preset:** tap it in the **Temporary Target Presets** list. If [Require Adjustments Confirmation](../../configuration/settings/features/user-interface.md#require-adjustments-confirmation) is on, Trio asks you to confirm first.
- **Edit or delete a preset:** swipe left on it. Deleting a preset that is currently running also stops it.
- **Reorder presets:** press and hold a preset, then drag it.
- **Edit the running temp target:** tap the "… is running" bar at the top of the Adjustments screen.
- **Stop a temp target:** tap **Stop Temp Target** on the Adjustments screen, or tap the cancel button on the adjustment panel of the main screen.

A temp target ends when its duration is over, when you stop it, or when you start another temp target. The adjustment panel on the [main screen](../interface.md#adjustment-status) shows the name, target and time remaining. Past temp targets are listed in the **Adjustments** tab of the History screen.

One temp target and one [override](overrides.md) can be active at the same time. If you switch to another [Therapy Profile](../../configuration/settings/therapy/therapy-profiles.md#overrides-and-temporary-targets) while a temp target is running, the temp target stays on and applies on top of the new profile.

- - -

## Examples of Use

### Cardio Exercise

!!! tip "Tips"
    
    - Set a high temp target 1-2 hours before your exercise
    - Enable exercise-related settings to reduce insulin delivered while exercising
    - Pack a snack when you plan to exercise

Cardiovascular exercise can have immediate and extended effects on glycemic control. Generally, individuals will find their blood sugar drops during and continue to drop for 3-4 hours after. They may also experience increased insulin sensitivity for 24 hours after this type of exercise.

In preparation for exercise, you can use the following temp target features to reduce the occurence of lows:

- Set a temp target >100 mg/dL (>5.5 mmol/L) approximately 1-2 hours before you start exercising.
- *Enable* [High Temp Target Raises Sensitivity](../../configuration/settings/algorithm/target-behavior.md#high-temp-target-raises-sensitivity).
- If you want SMBs automatically disabled while exercising with a temp target above 100 mg/dL (>5.5 mmol/L), ensure [Allow SMB With High Temptarget](../../configuration/settings/algorithm/smb-settings.md#allow-smb-with-high-temptarget) is *OFF*.
- If you want SMBs to continue even when you set a temp target above 100 mg/dL (>5.5 mmol/L), ensure [Allow SMB With High Temptarget](../../configuration/settings/algorithm/smb-settings.md#allow-smb-with-high-temptarget) is *ON*.
    
Having access to fast-acting carbs during this type of exercise is essential. Pack a snack in case you need a source of simple carbohydrates during your routine. Some find they need a slow acting carb before they exercise and others find having carbs on board leads to insulin on board, which leads to lows. Your diabetes may vary, so follow what you need.
 
- - -

### Pre-Meal or Eating Soon

!!! tip "Tips"
    
    - Set a low temp target 1-2 hours before meals to help with spikes
    - Enable "Low Temptarget Lowers Sensitivity" to allow for greater insulin delivery

Some users don't want to pre-bolus, but still would like a small boost of insulin before their meal. You can achieve this by setting a lower temp target than your usual glucose target approximately 1-2 hours before you plan to eat. How much you lower the target glucose will correlate to how much additional insulin will be calculated.

In preparation for meals, you can use the following temp target features to boost insulin delivery and reduce post-meal spikes:

- For a small boost in insulin delivery, set a temp target approximately 20-40 mg/dL (approx 1-2 mmol/L) below your target, 1-2 hours prior to meals.
- Enable [Low Temptarget Lowers Sensitivity](../../configuration/settings/algorithm/target-behavior.md#low-temp-target-lowers-sensitivity) to give yourself more insulin for the upcoming meal and to bring your blood sugar down faster to the pre-meal range. Note: If you use this option, your temp target must be below 100 mg/dL (5.5 mmol/L) to trigger this feature.

- - -

### Recovery From a Low Blood Sugar

!!! tip "Tips"
    
    - Set a high temp target for 30-60 minutes following a low
    - Disable "Allow SMBs with High Temp Target"
    - Save this as a pre-set Temp Target so you can enable it easily and have the option to enable it remotely
    
When you are recovering from a low blood sugar, you especially do not want Trio to over-correct for the rapid rise in glucose readings. To prevent this, users often set a temp target above 100 mg/dL (>5.5 mmol/L) for a duration of 30-60 minutes following a low blood sugar. This will reduce the correction given for the rapid rise in glucose if you do the following:

- Set a temp target >100 mg/dL (>5.5 mmol/L) that is also higher than your usual target glucose for between 30-60 minutes
- Turn *OFF* [Allow SMB With High Temptarget](../../configuration/settings/algorithm/smb-settings.md#allow-smb-with-high-temptarget)
- Turn *ON* [High Temp Target Raises Sensitivity](../../configuration/settings/algorithm/target-behavior.md#high-temp-target-raises-sensitivity)
