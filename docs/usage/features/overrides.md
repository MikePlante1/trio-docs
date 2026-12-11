# Overrides

## What is an Override?
An Override is a set of parameters you can place on Trio temporarily. With an Override, you can alter a variety of variables to increase or decrease insulin delivery:

- Basal Rate Adjustment
- Inversely change ISF, CR, or both
- Override Target
- Disable SMBs, always or between chosen hours
- Override Max SMB Minutes and Max UAM Minutes
- Set a time frame for the override or enable indefinitely until you cancel

!!! tip "Good To Know"
    Overrides adjust your core profile settings. They do not influence the Oref algorithm adjustments to the sensitivity ratio used.
    
There are multiple cases when an Override may be useful. Below you will find a few examples. This list is not all-inclusive and you may find additional uses for Overrides as you use Trio.

In addition to Overrides, Trio also has a more automated, less customizable feature called [Temporary Targets](temp-targets.md).

- - - 

## How Do I Set an Override?
Overrides can be found under the Adjustments tab at the bottom of the Trio app screen. Choose **Overrides** at the top of the Adjustments screen.

You can also find your saved Overrides listed here, under **Override Presets**.

Overrides can be set remotely using [Loop Follow](../../configuration/settings/features/remote-control.md) or automated using [Shortcuts](../../configuration/settings/features/shortcuts.md#activate-override).

!!! warning "Not medical advice"
    An override changes how much insulin Trio delivers for as long as it runs. The right percentage, target and duration are individual. Discuss them with your care team, start with small changes, and watch your glucose closely when you try a new override.

### Create an Override

1. Tap **Add Override +** at the top right of the Adjustments screen.
2. Fill in the options you need (see [Override Options](#override-options)).
3. Tap **Start Override** to start it right away, or give it a name and tap **Save as Preset** to keep it for later.

The buttons stay disabled, with a hint underneath, until the override is valid. You must either turn on **Enable Indefinitely** or set a **Duration**, and at least one option must differ from its default value.

### Override Options

| Option | What it does | Values |
| --- | --- | --- |
| **Name** | The name shown for a preset and on the main screen. | Free text |
| **Basal Rate Adjustment** | Scales your scheduled basal rate. 100% means no change. Above 100% gives more insulin, below 100% gives less. | 40%-150%, in steps of 1% or 5% |
| **Also Inversely Change** | Chooses which other settings are scaled with the same percentage, in the opposite direction: **ISF/CR**, **ISF**, **CR** or **None**. | Default: ISF/CR |
| **Override Target** | Replaces your glucose target while the override runs. | 72-270 mg/dL (4-14 mmol/L) |
| **Disable SMBs** | **Don't Disable** leaves SMBs as they are. **Disable** turns off SMBs while the override runs. **Disable on Schedule** turns them off only between the **From** and **To** hours you choose. | Default: Don't Disable |
| **Override Max SMB Minutes** | Lets you set different **SMB** (Max SMB Basal Minutes) and **UAM** (Max UAM Basal Minutes) values while the override runs. Not shown when SMBs are disabled by the override. | 0-180 min, in steps of 5 min |
| **Enable Indefinitely** | The override runs until you stop it. | Default: ON |
| **Duration** | Shown when Enable Indefinitely is off. The override ends by itself after this time. | Up to 23 hr 55 min, in steps of 5 min |

"Inversely" means the settings move in the direction that matches the basal change. For example, with a Basal Rate Adjustment of 120% and **ISF/CR** selected, Trio delivers 120% of your scheduled basal, and your ISF and carb ratio numbers are made smaller (divided by 1.2), so corrections and meal doses become stronger as well. With 80%, basal is reduced and the ISF and CR numbers become larger, so everything is weaker.

!!! note "Overrides and Dynamic ISF"
    - If you use Dynamic ISF with the logarithmic formula, overriding your ISF only adjusts the limits of the ISF the algorithm is allowed to set.
    - If you use Dynamic ISF with the sigmoid formula, overriding your ISF adjusts the ISF used at your glucose target, which carries through to the ISF used at other glucose levels. Overriding your glucose target changes the glucose level at which your therapy ISF applies.

### Start, Edit and Stop

- **Start a preset:** tap it in the **Override Presets** list. If [Require Adjustments Confirmation](../../configuration/settings/features/user-interface.md#require-adjustments-confirmation) is on, Trio asks you to confirm first.
- **Edit or delete a preset:** swipe left on it. Deleting a preset that is currently running also stops it.
- **Reorder presets:** press and hold a preset, then drag it.
- **Edit the running override:** tap the "… is running" bar at the top of the Adjustments screen, change the values and tap **Save Override**. The form closes and the change applies right away. If you edit the running override directly, the preset it was started from stays unchanged. If you edit a preset that is currently running, the change also applies to the running override.
- **Stop an override:** tap **Stop Override** on the Adjustments screen, or tap the cancel button on the adjustment panel of the main screen.

An override ends when its duration is over, when you stop it, or when you start another override.

### What You See While an Override Runs

- The adjustment panel on the [main screen](../interface.md#adjustment-status) shows the override name, its details and a bar for the time remaining.
- The main chart marks the time the override was active.
- Past overrides are listed in the **Adjustments** tab of the History screen.

One override and one temp target can be active at the same time. The main screen then shows both side by side.

### Overrides and Therapy Profiles

An override is a temporary change on top of your therapy settings. A [Therapy Profile](../../configuration/settings/therapy/therapy-profiles.md) is a complete saved set of therapy settings. If you switch to another Therapy Profile while an override is running, the override stays on and is applied on top of the new profile. See [Overrides and Temporary Targets](../../configuration/settings/therapy/therapy-profiles.md#overrides-and-temporary-targets) on the Therapy Profiles page.

- - - 

## Examples of Use
