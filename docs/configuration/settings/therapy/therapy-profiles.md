# Therapy Profiles

!!! tip "Highlights"

    - A therapy profile is a named set of basal rates, carb ratios, insulin sensitivities and glucose targets.
    - Trio always uses exactly one profile, the active profile.
    - You can switch profiles by hand or on a weekly schedule.
    - Activating a profile sends its basal rates to your pump. The switch only happens if the pump accepts them.

!!! warning "Switching profile changes insulin delivery"

    A profile switch replaces your basal rates, carb ratios, insulin sensitivities and glucose targets all at once. Trio starts dosing with the new values right away.

    Agree the values of every profile with your care team before you use it. Check each profile carefully after you create or edit it. This page explains how the feature works. It is not medical advice.

## What Is a Therapy Profile?

A therapy profile holds four schedules:

- [Basal Rates](basal-rates.md)
- [Carb Ratios](carb-ratios.md)
- [Insulin Sensitivities](isf.md)
- [Glucose Targets](glucose-targets.md)

Some people need different settings at different times, for example on work days and weekends, during a menstrual cycle, during illness, or in a sports season. With profiles you can store a full set of settings for each situation and switch between them.

These things are **not** part of a profile. They stay the same whichever profile is active:

- Everything in [Units and Limits](units-limits.md), such as Maximum Insulin on Board (IOB), Maximum Bolus and Maximum Basal Rate
- All Algorithm settings, such as SMB, Dynamic ISF and Autosens settings
- Pump settings, such as the duration of insulin action
- [Overrides](../../../usage/features/overrides.md) and [Temporary Targets](../../../usage/features/temp-targets.md)

### The Default Profile

Trio always has a profile named **Default**. It cannot be renamed or deleted.

If you never create a second profile, nothing changes for you. Trio uses the Default profile, and the therapy settings screens work as before.

### Upgrading From an Earlier Version

When you update from Trio 1.0.x, your existing basal rates, carb ratios, insulin sensitivities and glucose targets become the Default profile. Default is the active profile. You do not need to do anything.

## Where to Find It

Go to **Settings > Therapy > Therapy Profiles**.

The screen has three parts:

- **Profiles**: the list of your profiles. The active one is marked "Active".
- **Scheduled Switches**: the weekly starts you have set up, if any.
- **Save Current Settings as New Profile**: the button that creates a new profile.

![Therapy Profiles screen](img/therapy_profiles_list.png){ width="300px"  }
{align=center}

## Create a Profile

A new profile always starts as a copy of the active profile.

1. Go to **Settings > Therapy > Therapy Profiles**.
2. Tap **Save Current Settings as New Profile**.
3. Enter a name and tap **Save**.
4. Tap the new profile in the list, then change its values. See [Edit a Profile](#edit-a-profile).

Creating a profile does not activate it. Trio keeps using the active profile until you switch.

To make a copy of a profile that is not active, activate it first, then use **Save Current Settings as New Profile**.

### Limits and Name Rules

- You can have at most 20 profiles, including Default.
- A name can be at most 32 characters long.
- A name must not be empty, must not contain a period (`.`), and must not start with `$`.
- Each name must be unique. Upper and lower case do not count as a difference, so you cannot have both "Sport" and "sport".
- The name "Default" is reserved.

## View a Profile

Tap a profile in the list to open it. The page shows:

- Whether the profile is "Active" or "Not active"
- Its Basal Rates, Carb Ratios, Insulin Sensitivities and Glucose Targets, each with an **Edit** row
- The buttons **Activate Profile**, **Rename Profile** and **Delete Profile**, where they apply

![A Therapy Profile](img/therapy_profile_detail.png){ width="300px"  }
{align=center}

## Edit a Profile

You can edit any profile, active or not.

1. Open the profile.
2. Tap **Edit** under the schedule you want to change.
3. Change the entries and tap **Save**.

The editor is the same one used elsewhere in Therapy Settings. A banner at the top shows "Profile" with the profile's name, and "Active" or "Not active", so you can see which profile you are changing.

- **Editing the active profile** changes the settings Trio is dosing with. If you change basal rates, Trio sends them to the pump. The change is only saved if the pump accepts it.
- **Editing a profile that is not active** only changes the stored values. Nothing is sent to the pump until you activate that profile.

The four entries in **Settings > Therapy** (Glucose Targets, Basal Rates, Carb Ratios, Insulin Sensitivities) always edit the **active** profile. When you have more than one profile, they show the same banner.

!!! note "If the profile changes while you are editing"

    If the active profile is switched or changed while an editor is open, for example by a scheduled switch, Trio does not save your edit. It shows an "Unable to Save" message. Open the screen again to edit the current values.

## Rename a Profile

1. Open the profile.
2. Tap **Rename Profile**.
3. Enter the new name and tap **Rename**.

Scheduled switches that use the profile follow the new name. The Default profile cannot be renamed.

## Delete a Profile

1. Open the profile.
2. Tap **Delete Profile**, then confirm with **Delete**.

You cannot delete the active profile or the Default profile. To delete the active profile, activate another one first.

Deleting a profile also removes every scheduled switch that uses it. Trio tells you how many will be removed before you confirm. At those times, the profile that was active before simply stays active until the next scheduled start.

## Activate a Profile

1. Open the profile.
2. Tap **Activate Profile**.
3. Read the confirmation, then tap **Activate**.

What happens next:

1. Trio checks that every value in the profile is allowed. See [Profiles That Cannot Be Activated](#profiles-that-cannot-be-activated).
2. Trio sends the profile's basal rates to the pump.
3. Only when the pump accepts them does Trio start using the profile's carb ratios, insulin sensitivities and glucose targets.
4. Trio runs a new calculation with the new profile.

If you have scheduled switches, the confirmation also tells you how long the profile will stay active, for example until the next scheduled start.

### If the Switch Does Not Work

If the profile cannot be activated, Trio shows a "Profile Not Changed" message with the reason, and keeps using the profile that was active before. Common reasons:

| Message | What it means |
| --- | --- |
| No pump is connected, so the basal rates cannot be sent to the pump. | A pump must be paired with Trio to switch profile. |
| The pump did not accept the basal rates | The pump was out of range or reported an error. Bring the phone and pump close together and try again. |
| Insulin delivery is suspended. Resume delivery before changing the basal rates. | Trio does not send basal rates to a suspended pump. Resume delivery first. |

In rare cases Trio may report that the pump "may still hold the basal rates" of one profile while Trio uses another. If you see this message, check the basal schedule on the pump and activate the profile you want again.

### Overrides and Temporary Targets

Overrides and temporary targets are not part of a profile. One that is running when you switch **stays on** and applies on top of the newly active profile.

For example, an override that sets basal to 80% will give 80% of the new profile's basal rates. Check whether a running override or temporary target still makes sense after a switch.

## Scheduled Switches

A scheduled switch makes Trio activate a profile automatically at a set weekday and time, every week.

Each scheduled switch is a **start**: the profile starts at that time and stays active until the next scheduled start. There is no end time. To go back to another profile later, add a second start for that profile.

For example, to use a "Weekend" profile from Saturday morning to Monday morning, add two starts:

- Saturday 07:00, Weekend starts
- Monday 07:00, Default starts

### Add a Scheduled Switch

1. Go to **Settings > Therapy > Therapy Profiles**.
2. Tap **Add Scheduled Switch**.
3. Choose the **Profile**, the **Weekday** and the **Time**.
4. Tap **Save**.

Tap an existing scheduled switch to change it. Swipe left on it to **Delete** it or to **Pause** it.

The text under the list shows what comes next, for example which profile starts next and when.

### Rules for Scheduled Switches

- You can have at most 14 scheduled switches.
- Switches repeat every week. You cannot schedule a switch for a single calendar date.
- Two switches cannot start at the same weekday and time. Trio will not let you save the second one.
- A new or changed switch only runs at its next time. If you add a switch for a time that has already passed today, it first runs next week.
- Times follow the time zone of your phone.

### Switching by Hand When You Have a Schedule

You can still activate a profile yourself at any time. That profile stays active until the next scheduled start. Then the schedule takes over again.

If the scheduled profile is already active at the scheduled time, nothing happens.

### Pause a Scheduled Switch

A paused start does not run. Turn on **Paused** in the switch, or swipe left and tap **Pause**. The row shows "Paused".

When you resume a paused start, nothing is switched at that moment. The start runs again at its next time.

### What Happens at the Scheduled Time

Trio checks for a due scheduled switch each time it is about to run a loop cycle, and when the app starts. It makes the switch before the loop, so the loop doses with the new profile. A scheduled switch follows the same steps as a switch by hand: the pump must accept the basal rates first.

When the switch is done, Trio sends a **Profile Switched** notification.

!!! warning "A scheduled switch is not guaranteed to happen on time"

    A scheduled switch needs Trio to be running and the pump to be reachable. The switch can be late or may not happen at all:

    - If a bolus is in progress, Trio waits and tries again on the next loop cycle.
    - If the pump does not accept the basal rates, for example because it is out of range or suspended, Trio tries again on the next loop cycle.
    - If the switch has not happened 30 minutes after the scheduled time, you get a **Scheduled Switch Not Done** notification asking you to open Trio.
    - If Trio has not been able to switch within 24 hours, it gives up on that start and tells you. The profile that was active stays active.
    - If the profile cannot be activated, Trio stays on the current profile and sends a **Scheduled Switch Not Done** notification with the reason.

    Do not rely on a scheduled switch without checking. Look at the profile name on the Home screen when the time matters to you.

You can choose how these notifications are delivered in Trio's notification settings.

## The Active Profile on the Home Screen

When you have more than one profile, the name of the active profile is shown in a small label at the top left of the main chart on the Home screen.

When Default is your only profile, no label is shown.

## Profiles That Cannot Be Activated

Trio checks every profile against your pump and your limits. A profile that fails the check is marked with an orange warning triangle and the text "Cannot be activated", followed by the reason. You see it in the profile list, on the profile's page, and on any scheduled switch that uses the profile. The **Activate Profile** button is turned off for that profile.

This can happen when:

- A basal rate in the profile is above your [Maximum Basal Rate](units-limits.md#max-basal). This can happen after you lower Maximum Basal Rate. When you lower it, the Units and Limits screen lists the profiles that would be affected.
- A basal rate is not one your pump can deliver. This can happen after you change to a different pump model. When you add a pump, Trio sends a **Profiles Need Attention** notification that names the affected profiles.
- A value is outside the range the editors allow, or a schedule is not valid. This is mostly possible for profiles that were changed remotely or imported.

The same warning can appear on the **active** profile, with the text "Cannot be switched back to after another profile is activated". Trio keeps using the active profile as it is. But once you switch away from it, you cannot switch back until you have corrected it.

### How to Fix It

1. Open the profile and read the reason in the warning.
2. Tap **Edit** under the schedule named in the reason.
3. Correct the values and tap **Save**.

For basal rates, the editor shows a warning at the top. Each rate that is too high or not supported is shown as the nearest rate that can be saved. Check every rate before you tap **Save**. Do not assume the nearest rate is the right one for you.

If more than one schedule has a problem, correct them one at a time. The warning disappears when the whole profile passes the check.

A scheduled switch to a profile that cannot be activated will not switch until the profile is corrected.

### Allowed Values

| Setting | Allowed values |
| --- | --- |
| Basal rate | A rate your pump supports, above 0 U/hr and not above your Maximum Basal Rate |
| Carb ratio | 1 to 50 g/U, in steps of 0.1 |
| Insulin sensitivity | 9 to 540 mg/dL per unit (0.5 to 30 mmol/L per unit) |
| Glucose target | 72 to 180 mg/dL (4 to 10 mmol/L) |

Every schedule starts at midnight, has start times on the hour or half hour, and can have at most 48 entries.

## Profiles and Other Features

### Nightscout

If Nightscout upload is turned on, Trio uploads all your profiles and scheduled switches to your Nightscout site. Each switch is also uploaded as a "Profile Switch" entry. A switch made by a schedule or by a remote command is noted as "Scheduled" or "Remote".

When you set up Trio for the first time and import your settings from Nightscout, Trio can also import the other profiles stored there. See [New User Setup](../../new-user-setup.md).

### Remote Control

If [Remote Control](../features/remote-control.md) is turned on, a caregiver app that supports Trio's profile commands can activate, save and delete profiles and change the scheduled switches. A remote change goes through the same checks as a change made in Trio. A remote switch also needs the pump to accept the basal rates. See [Remote Control: Therapy Profiles](../features/remote-control.md#therapy-profiles).

### Apple Watch and Shortcuts

In Trio 1.1.0 you cannot view or switch profiles from the Apple Watch app or with Shortcuts.

### Settings Export

The settings export includes a "Therapy Profiles" category with all profiles and scheduled switches.

### Tidepool

Tidepool receives the settings of the active profile. After a switch, Trio uploads the new settings.
