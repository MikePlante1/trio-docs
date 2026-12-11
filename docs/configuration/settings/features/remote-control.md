## Remote Control Overview

Trio can accept remote commands from *Nightscout* or from *LoopFollow*. There are a variety of options, but the final control of whether remote commands will be enacted rests with the Trio user. They can enable or disable remote control.

!!! warning "*Nightscout* version must be 15.0.2 or newer"
    To properly display the OpenAPS pill with Trio 0.5.x (or newer), your *Nightscout* version must be 15.0.2 (or newer). If you do not see the expected treatments or pills in the *Nightscout* dashboard, follow the steps to [Configure for OpenAPS](#configure-for-openaps).

The most powerful arrangement, for Trio 0.5.x (or newer), is to configure the *LoopFollow* app to use the Trio Remote Control (TRC) setting.

The limited use of remote control with *Nightscout*, i.e., entry of Carb Correction and Temporary Targets when Careportal is authenticated, continues to be supported with Trio.

| *Nightscout* URL or App | Options|
|:--|:--|
| ***Careportal*** | Carb Correction<br>Temporary Target<br>Temporary Target Cancel |

Additional remote capabilities are offered for Trio using the *LoopFollow* app with these versions:

* Trio 0.5.x (or newer)
* *LoopFollow* version 2.4.0 (or newer)


| *LoopFollow* Remote Type | Options|
|:--|:--|
| ***Nightscout*** | Set and Cancel Temp Target |
| **Trio Remote Control** | Meal (Carbs or Carbs & Bolus)<br>Edit or delete a meal<br>Bolus<br>Temp Target<br>Overrides<br>Therapy Profiles |

??? question "How does this differ from Trio 0.2.x?"
    Trio can use *Nightscout* Careportal to enter `Carb Correction`, and start and cancel `Temporary Target`.
    
    * This was available in Trio 0.2.x and continues to be available in Trio 0.5.x (or newer).

    Trio 0.2.x supported other remote options (using announcements via Careportal). 
    
    * Those options were replaced by the more secure Trio Remote Control for Trio 0.5.x (or newer)
    * **Using announcements to provide remote control of the Trio phone is no longer supported**

- - -

## Trio Remote Control

**Default:** _OFF_

Remote control must be enabled on the Trio phone or no remote information is accepted by the Trio phone.

> You can search for this screen in Trio settings or go through the sequence: Trio, Settings, Features, Remote Control.

A Shared Secret is shown on the same screen. Trio creates one for you the first time you open the screen. This is only used if you want to [Configure *LoopFollow* Trio Remote Control](https://loopfollowdocs.org/remote/remote-control-trio/#configure-loopfollow-trio-remote-control).

![Trio remote control settings](img/trio-enable-remote-control.png){width="300"}
{align="center"}

When Remote Control is enabled on the Trio app and the *LoopFollow* phone is properly configured, you can add carbs, send boluses, set or cancel overrides or temporary targets from the *LoopFollow* phone to the Trio phone via *Apple* push notifications.

The `SHARED SECRET` should be copied from the Trio phone and added to the [`Shared Secret`](https://loopfollowdocs.org/remote/remote-control-trio/#shared-secret_1) row of the *LoopFollow* Remote Settings screen as part of the configuration for using *LoopFollow*.

The screen has two buttons:

* **Copy Secret** copies the Shared Secret so you can paste it into *LoopFollow*.
* **Generate Secret** replaces the Shared Secret with a new one. The old secret stops working at once. You must enter the new secret in *LoopFollow* before remote commands work again. Use this if you think someone else knows your secret.

!!! danger "Keep the Shared Secret private"
    Anyone who has your Shared Secret and the other *LoopFollow* remote settings may be able to send insulin commands to the Trio phone. Do not post it in screenshots, chats or support requests. Share it only with the caregivers you trust to dose insulin.

!!! warning "Important"
    The ability for the Trio app to be remotely controlled will be **disabled** when `Enable Remote Control` is turned OFF, even if you have *LoopFollow* configured with the correct shared secret or your *Nightscout* URL has Careportal access. This is for the protection of the Trio user, so that they **always** are the primary controller of their insulin dosing app.

- - -

## *LoopFollow* Overview

The most flexible remote control for a caregiver to help their loved one is to use the *LoopFollow* app on the caregiver's phone. It is available only for iOS devices: iPhone, iPad or Mac.

The remote commands are sent from the *LoopFollow* phone to the *Trio* phone using Apple Push Notifications. A real-time response is returned to the *LoopFollow* phone for most cases with either success or failure, with the reason.

The documentation for *LoopFollow* can be reached by typing `loopfollowdocs.org` in a browser.

To configure *LoopFollow* for *Trio Remote Control*, read these two pages in detail:

* [LoopFollowDocs: Remote Control Overview](https://loopfollowdocs.org/remote/remote-control-overview/)
* [LoopFollowDocs: Trio Remote Control](https://loopfollowdocs.org/remote/remote-control-trio/)

- - -

## Use *LoopFollow* Trio Remote Control

Once the *LoopFollow* phone is configured, and while the Trio phone is handy, test sending Remote Commands. It is good to also have a browser open with the *Nightscout* site displayed.

Remember to give the system time to update.

The sequence for a remote command is 

* *LoopFollow* sends the command via *Apple Push Notifications* (APNS)
* *Apple Push Notifications* passes the command to *Trio*
    * *Trio* performs additional safety checks and either accepts or rejects the command
* *Trio* sends a real-time response via *Apple Push Notifications*
* *Apple Push Notifications* sends the response to the *LoopFollow* phone

*Trio* also uploads the treatments to *Nightscout* and *LoopFollow* presents those treatments on the *LoopFollow* main screen. When *Trio* rejects a command, it also uploads a note with the reason to *Nightscout*.

*LoopFollow* also provides logs and reports for these treatements.

![loopfollow trio remote control choices](img/lf-trc.jpg){width="300"}
{align=center}

!!! note "Your version of *LoopFollow* decides what you can send"
    This page describes what Trio v1.1.0 accepts and how Trio checks each command. Editing and deleting meals and the Therapy Profile commands are new in Trio v1.1.0. They only appear in *LoopFollow* if your *LoopFollow* version supports them. The *LoopFollow* screens may look different from the steps and pictures below. Check the [LoopFollowDocs](https://loopfollowdocs.org/remote/remote-control-trio/) for your version.

### Checks Trio Makes on Every Command

Trio checks every remote command before it does anything:

1. **Remote Control is on.** If `Enable Remote Control` is off, the command is ignored.
2. **The Shared Secret matches.** Commands are encrypted with the Shared Secret. A command made with a different secret cannot be read and is rejected.
3. **The command is recent.** A command that was sent more than 12 minutes ago is rejected. A command dated more than 2 minutes in the future is rejected too. The phones' clocks must be roughly correct. Push notifications can be delayed, so an older command is refused and not carried out late.
4. **The command is new.** The same command is never carried out twice, even if it arrives twice.
5. **One at a time.** Commands are handled one after another, in the order they arrive.

After these checks, the checks for the type of command follow. They are described in the sections below.

### Commands Trio Accepts

This table is for reference. *LoopFollow* fills in these values for you.

| Command (`command_type`) | Values it carries | What Trio does |
|---|---|---|
| `bolus` | `bolus_amount` (units) | Delivers a bolus after the [bolus checks](#remote-bolus). |
| `meal` | `carbs`, `fat`, `protein` (whole grams, at least one of them), optional `bolus_amount`, optional `scheduled_time` | Logs a meal, and delivers the bolus if one is included. See [Remote Meal](#remote-meal). |
| `edit_meal` | `meal_id`, `carbs`, `fat`, `protein`, `scheduled_time` (all needed) | Replaces a meal. See [Edit or Delete a Meal](#edit-or-delete-a-meal). |
| `delete_meal` | `meal_id` | Deletes a meal. |
| `temp_target` | `target` (mg/dL, whole number), `duration` (minutes) | Starts a temporary target. |
| `cancel_temp_target` | none | Stops the running temporary target. |
| `start_override` | `overrideName` | Starts the override preset with that name. |
| `cancel_override` | none | Stops the running override. |
| `switch_profile`, `save_profile`, `delete_profile`, `save_scheduled_switches` | Therapy Profile data | See [Therapy Profiles](#therapy-profiles). |

Every command also carries the time it was sent, and can carry the details Trio needs to send its answer back to the *LoopFollow* phone. Trio rejects any command type it does not know.

### Remote Meal

The Remote Meal command allows you to log carbohydrates (and optionally fat and protein) to Trio from LoopFollow, with or without an accompanying bolus.

#### How to Send a Remote Meal

1. Open LoopFollow and tap the Remote Control button
2. Select "Meal" from the command options
3. Enter the meal details:
    - **Carbs** (required): Grams of carbohydrates
    - **Fat** (optional): Grams of fat
    - **Protein** (optional): Grams of protein
    - **Bolus** (optional): Units of insulin to deliver with the meal
    - **Schedule** (optional): Time to log the carbs (for pre-bolusing)
4. Tap "Send" to transmit the command

#### What Happens When Trio Receives a Meal Command

1. **Validation**: Trio checks that:
    - At least one of carbs, fat, or protein is provided
    - Carbs don't exceed your Max Carbs setting
    - Fat doesn't exceed your Max Fat setting
    - Protein doesn't exceed your Max Protein setting
    - If a bolus is included, it is within your Max Bolus and Max IOB settings (see Remote Bolus section)
    - No carb entry was recorded on the Trio phone that the sender had not seen (prevents accidental duplicates, see [Treatments the Sender Did Not Know About](#treatments-the-sender-did-not-know-about))
    - If a bolus is included, no significant insulin was delivered that the sender had not seen

    If any check fails, nothing is logged and no insulin is delivered.

2. **Carb Entry Creation**: Trio creates a carb entry with:
    - The carbs, fat and protein you specified
    - The note "📡", which marks it as a remote entry
    - Fat and protein converted to carb equivalents (FPU, Fat Protein Units) if fat OR protein is present
    - Scheduled time (if provided)

3. **Bolus Delivery** (if bolus amount was included):
    - The bolus is delivered immediately (even if the meal is scheduled)
    - If the bolus fails after the carbs were stored, the carbs stay logged. Trio answers "Carbs were stored, but the bolus failed" with the reason. Do not send the whole meal again. Check Trio first.

4. **Response Notification**: *Trio* sends a success or failure notification to *LoopFollow* via APNS

5. **Upload to Nightscout**: The meal entry is logged to Nightscout for your records

!!! warning "Scheduled Meals with Bolus"
    When entering meals and choosing to schedule the meal, any bolus included in the meal is enacted immediately. Only the carb entry is entered according to the schedule.

#### Safety Features

- **Duplicate Prevention**: Won't log carbs if a carb entry exists that the sender had not seen
- **Limit Enforcement**: Respects your Max Carbs, Max Fat, and Max Protein settings
- **FPU Calculation**: Creates Fat Protein Units when the meal includes fat or protein
- **Nightscout Logging**: All remote meals are logged for audit trail

#### Use Cases

- **Pre-bolusing**: Schedule a meal for 15-30 minutes in the future while delivering insulin now
- **Macronutrient Tracking**: Log fat and protein together with the carbs
- **Meal + Bolus**: Deliver a complete meal bolus remotely in one command
- **Caregiver Support**: Parents can log meals for children at school

When entering meals and choosing to schedule the meal, any bolus included in the meal is enacted immediately. Only the carb entry is entered according to the schedule.

![scheduled meal warning](img/lf-trc-scheduled-meal.png){width="300"}
{align=center}

### Edit or Delete a Meal

New in Trio v1.1.0: a meal that is already in Trio can be changed or removed remotely. This is meant for correcting a mistake, for example a wrong carb amount.

**Delete a meal** removes the meal, together with the fat and protein carb equivalents that belong to it.

**Edit a meal** replaces the meal with a new one. The command must carry the new carbs, fat, protein and meal time. The note of the original meal is kept.

Trio rejects the command when:

- the meal cannot be found. It may already have been deleted or changed on the Trio phone.
- the meal is older than 24 hours, or is dated more than 12 hours in the future. For an edit, the same limits apply to the new meal time.
- for an edit: an amount is negative, all amounts are zero (delete the meal instead), or an amount is above your Max Carbs, Max Fat or Max Protein setting.
- the command also carries a bolus, temp target or override value. Editing or deleting a meal never delivers insulin.

After a change, Trio recalculates right away, so COB (carbs on board) and the next dosing decision use the corrected meal.

!!! warning "Insulin already given is not changed"
    Editing or deleting a meal does not take back a bolus or any other insulin that was already delivered for it. If you remove or reduce carbs after insulin was given, watch glucose closely and be ready to treat a low. If you are unsure what to do, contact your care team.

### Treatments the Sender Did Not Know About

A caregiver decides on a bolus or meal from what *LoopFollow* shows. If something happened on the Trio phone that *LoopFollow* did not show yet, that decision could be wrong. So Trio refuses:

- **a remote bolus** (alone or with a meal) when insulin was delivered that the sender could not have known about, and that insulin adds up to 20% or more of the requested bolus. All insulin boluses count: manual boluses, automatic boluses (SMBs), external insulin, other remote boluses, and a bolus that is still being delivered.
- **a remote meal** when any carb entry was recorded that the sender could not have known about.

"Could not have known about" means:

- the treatment is dated after the command was sent, or
- if *LoopFollow* tells Trio which treatment was the newest one it had seen in *Nightscout*, and Trio uploads to *Nightscout*: the treatment was uploaded after that one, or has not been uploaded yet.

Trio looks back 6 hours for this check. The answer tells you what was found, for example "Command rejected: 1.5 U of insulin was delivered after the command was sent (or after the newest treatment you had seen)." Refresh *LoopFollow*, look at the current IOB and treatments, and then decide again.

!!! note
    Because of this check, a remote bolus can be refused when the Trio phone has not been able to upload to *Nightscout* for a while. The answer then says that insulin "has not been uploaded to Nightscout yet".

### Remote Bolus

The Remote Bolus command allows you to deliver insulin remotely via LoopFollow. This is one of the most powerful remote features and includes multiple safety checks.

#### How to Send a Remote Bolus

1. Open LoopFollow and tap the Remote Control button
2. Select "Bolus" from the command options
3. Enter the bolus amount in units (U)
4. Tap "Send" to transmit the command

#### What Happens When Trio Receives a Bolus Command

1. **Validation**: Trio performs these safety checks:
    - Bolus amount is provided
    - Bolus amount doesn't exceed your Max Bolus setting
    - Current IOB (Insulin on Board) is known
    - Current IOB + bolus amount doesn't exceed Max IOB
    - No significant insulin was delivered that the sender had not seen (see [Treatments the Sender Did Not Know About](#treatments-the-sender-did-not-know-about))

2. **Insulin Delivery**: If all checks pass:
    - Trio answers "Initiating bolus..."
    - Trio sends the bolus command to your insulin pump
    - When the pump has accepted the bolus, Trio answers "Bolus started"

    If Trio cannot tell whether the pump delivered the bolus, it answers "Bolus may have been delivered. Check the history before sending another bolus." Follow that advice. Do not simply send the bolus again.

3. **Response Notification**: *Trio* sends a success or failure notification to *LoopFollow* via APNS

4. **Upload to Nightscout**: The bolus is uploaded to Nightscout like any other bolus.

#### Safety Features

**Max Bolus Protection**
Your Max Bolus setting (configured in Trio settings) prevents delivery of dangerously large boluses. A remote bolus request exceeding this limit will be rejected.

**Example**: If Max Bolus = 10 U, a remote request for 12 U will fail with error message.

**Max IOB Protection**
Trio calculates your current Insulin on Board and ensures the new bolus won't exceed your Max IOB safety limit.

**Formula**: `Current IOB + Requested Bolus ≤ Max IOB`

**Example**:
- Current IOB: 8 U
- Max IOB: 12 U
- Remote bolus request: 5 U
- Result: REJECTED (8 + 5 = 13 U, which exceeds 12 U limit)

**Duplicate Bolus Prevention**
Trio refuses the bolus if insulin adding up to 20% or more of the requested amount was delivered that the sender had not seen. See [Treatments the Sender Did Not Know About](#treatments-the-sender-did-not-know-about).

**Example**:
- Remote request: 5 U
- A 4.5 U bolus was given on the Trio phone just after the command was sent
- 20% of 5 U = 1 U
- Since 4.5 U is more than 1 U, the request is REJECTED

**Purpose**: Prevents accidental double-dosing if LoopFollow doesn't yet show a bolus that was just delivered.

**Time Window Validation**
All remote commands include the time they were sent. Trio rejects commands that are:
- More than 12 minutes old (prevents a delayed or replayed command from being carried out late)
- Dated more than 2 minutes in the future (allows for small clock differences only)

#### Error Messages

If a remote bolus fails, you'll receive a notification explaining why. The messages start with "Command rejected:".

| Message contains | Meaning | Action |
|-------|---------|--------|
| "exceeds the maximum allowed" | Requested bolus is larger than the Max Bolus setting | Check the amount. Max Bolus is a safety limit; discuss changes to it with the care team |
| "would exceed max IOB" | Current IOB + bolus is above Max IOB | There is already a lot of active insulin. Review before deciding. Max IOB is a safety limit; discuss changes to it with the care team |
| "current IOB is not available" | Trio does not know the current IOB | Check that Trio is looping on the Trio phone |
| "was delivered after the command was sent (or after the newest treatment you had seen)" | Insulin was delivered that you had not seen | Refresh LoopFollow, check IOB and recent boluses, then decide again |
| "has not been uploaded to Nightscout yet" | Trio has insulin that is not in Nightscout yet | Wait for the upload, refresh LoopFollow, then decide again |
| "the message is too old" | The command was sent more than 12 minutes ago | Check both phones have the correct time and a data connection; decide again from current data |
| "invalid future timestamp" | The clocks of the two phones differ by more than 2 minutes | Set both phones to automatic date and time |
| "shared secret does not match" (shown as a note in Nightscout only, Trio cannot answer LoopFollow in this case) | The secrets in LoopFollow and Trio differ | Enter the same Shared Secret in both apps |
| "Bolus may have been delivered" | The pump did not confirm the bolus | Check the history in Trio before sending another bolus |

#### Use Cases

- **Meal Boluses**: Deliver insulin for meals when away from phone
- **Correction Boluses**: Correct high blood sugar remotely
- **Caregiver Support**: Parents can dose insulin for children
- **Emergencies**: Deliver insulin if user can't access their phone

!!! danger "Important Safety Note"
    Remote bolus is a powerful feature that delivers real insulin. Always:

    - Verify the bolus amount before sending
    - Check current blood glucose and IOB before sending
    - Ensure the user is aware a bolus is being sent
    - Have emergency glucagon available
    - Never use remote bolus as a prank or without authorization


### Temp Target

The Temp Target command allows you to set or cancel temporary glucose targets remotely via LoopFollow.

#### How to Set a Remote Temp Target

1. Open LoopFollow and tap the Remote Control button
2. Select "Temp Target" from the command options
3. Enter the temp target details:
    - **Target**: Desired glucose target in mg/dL (or mmol/L)
    - **Duration**: How long the target should be active (in minutes)
4. Tap "Send" to transmit the command

#### What Happens When Trio Receives a Temp Target Command

1. **Validation**: Trio checks that:
    - Target value is provided
    - Duration is provided

2. **Temp Target Creation**: Trio creates a temporary target with:
    - `targetTop` and `targetBottom` both set to the specified target
    - Duration in minutes
    - It replaces a temporary target that is already running

3. **Storage**: The temp target is saved to Trio's temp target storage

4. **Sync to Nightscout**: The temp target is uploaded to Nightscout

5. **UI Update**: Trio posts notifications to update the UI immediately

6. **Response Notification**: LoopFollow receives confirmation

#### How to Cancel a Remote Temp Target

1. Open LoopFollow and tap the Remote Control button
2. Select "Cancel Temp Target" from the options
3. Tap "Send" to transmit the command

#### What Happens When Canceling

If no temporary target is running, the command still answers with success, because nothing needs to be done.

1. **Fetch Active Targets**: Trio retrieves all currently active temp targets
2. **Create End Records**: For each active temp target, Trio creates a `TempTargetRunStored` record marking it as ended
3. **Disable All**: All active temp targets are marked as disabled
4. **Sync to Nightscout**: Changes are uploaded
5. **UI Update**: Trio interface updates to show no active temp targets

!!! note "Which target to use"
    Which temp target suits a situation (exercise, sleep, illness, before a meal) is different for each person. Agree the values you use with your care team. This page is not medical advice.

!!! tip "Temp Targets and Algorithm Behavior"
    Temporary targets affect how Trio delivers insulin:

    - **Higher targets** → Less aggressive insulin delivery, fewer/smaller SMBs
    - **Lower targets** → More aggressive insulin delivery, more/larger SMBs
    - Temp targets override your normal target glucose setting
    - Trio respects your safety limits (Max IOB, Max SMB) regardless of temp target

#### Use Cases

- **Exercise**: Set higher target before/during exercise to prevent lows
- **Sleep**: Set higher target at bedtime for peace of mind
- **Pre-meal**: Set lower target before eating to achieve tighter control
- **Illness**: Adjust targets when sick
- **Cancel**: Return to normal targets anytime


### Overrides

The Override command allows you to activate or cancel override presets remotely via LoopFollow. Overrides are powerful tools that simultaneously adjust multiple settings (insulin sensitivity, basal rates, carb ratios, and targets) based on predefined presets.

#### Prerequisites

Before using remote overrides, you must:

1. **Create Override Presets** in Trio:
    - Open the [Adjustments](../../../usage/interface.md#action-buttons) screen in Trio
    - Create and name your override presets (e.g., "Exercise", "Sick Day")
    - Configure each preset. See [Overrides](../../../usage/features/overrides.md)

2. **Configure LoopFollow** with the exact preset names

#### How to Start a Remote Override

1. Open LoopFollow and tap the Remote Control button
2. Select "Start Override" from the command options
3. Select the override preset from the dropdown (must match a preset name in Trio)
4. Tap "Send" to transmit the command

#### What Happens When Trio Receives a Start Override Command

1. **Validation**: Trio checks that:
    - Override name is provided and not empty
    - Override name matches an existing preset (exact match, case-sensitive; spaces at the start or end of the name are ignored)

2. **Fetch Presets**: Trio retrieves all override presets from storage

3. **Find Matching Preset**: Searches for a preset with the exact name specified

4. **Disable Other Overrides**: All currently active overrides are disabled first

5. **Enable Requested Override**: The matching override preset is:
    - Enabled
    - Timestamp set to current time
    - Marked as not yet uploaded to Nightscout

6. **Save to Core Data**: Changes are persisted

7. **UI Update**: Trio posts notifications to refresh the UI

8. **Upload to Nightscout**: The active override is logged

9. **Response Notification**: LoopFollow receives confirmation

#### How to Cancel a Remote Override

1. Open LoopFollow and tap the Remote Control button
2. Select "Cancel Override" from the options
3. Tap "Send" to transmit the command

#### What Happens When Canceling

If no override is running, the command still answers with success, because nothing needs to be done.

1. **Fetch Active Overrides**: Trio retrieves all currently active overrides
2. **Create End Records**: For each active override, Trio creates an `OverrideRunStored` record marking it as ended
3. **Disable All**: All active overrides are marked as disabled
4. **Sync to Nightscout**: Changes are uploaded
5. **UI Update**: Trio returns to normal settings

#### How Overrides Work

An override changes how much insulin Trio delivers for as long as it runs. What exactly changes depends on how the preset was set up in Trio on the Trio phone. A remote command can only start a preset as it is saved. It cannot change the preset's values.

Read [Overrides](../../../usage/features/overrides.md) to learn what an override changes, and set up and test each preset on the Trio phone before you use it remotely. Discuss the values of your presets with your care team.

#### Override Preset Name Matching

!!! warning "Exact Match Required"
    The override name sent from LoopFollow must **exactly match** a preset name in Trio:

    - Case-sensitive: "Exercise" ≠ "exercise"
    - Spacing matters: "Sick Day" ≠ "SickDay"
    - Spelling must be exact

    If no match is found, the command will fail with the message "Preset ... not found."

#### Use Cases

- **Exercise**: Activate exercise mode remotely before/during physical activity
- **Illness**: Switch to sick day settings when user is unwell
- **Travel**: Adjust settings for time zone changes or schedule disruptions
- **Stress**: Modify insulin delivery during stressful periods
- **Menstrual Cycle**: Adjust for hormonal changes
- **Cancel**: Return to normal settings anytime

#### Safety Considerations

- **Overrides are powerful**: They affect multiple settings simultaneously
- **Test first**: Test override presets locally before using remotely
- **Monitor closely**: Watch glucose trends closely when an override is active
- **Duration**: Consider setting automatic duration limits on override presets
- **Communication**: Ensure the user knows when an override is activated remotely

#### Troubleshooting

| Issue | Cause | Solution |
|-------|-------|----------|
| "Preset ... not found." | Name doesn't match any preset | Check spelling and capitalization in both Trio and LoopFollow |
| "Could not save the change." | Trio could not save the override | Check Trio on the Trio phone and try again |
| Override not taking effect | Override successfully activated but nothing seems to change | Check on the Trio phone how the preset is set up |


### Therapy Profiles

New in Trio v1.1.0: Trio accepts remote commands for [Therapy Profiles](../therapy/therapy-profiles.md). A Therapy Profile is a complete set of therapy settings that you can switch to. Trio accepts commands to:

- **activate** (switch to) a profile,
- **save** a new or changed profile,
- **delete** a profile,
- **save the scheduled switches** (the times at which Trio changes profile by itself).

!!! danger "Therapy Profiles change insulin delivery"
    A profile holds basal rates, carb ratios, insulin sensitivities and glucose targets. Changing or switching a profile remotely changes how much insulin Trio delivers from then on. Only do this with the agreement of the Trio user, and discuss changes to therapy settings with the care team.

Trio protects these commands in addition to the [checks made on every command](#checks-trio-makes-on-every-command):

- A command that switches, changes or deletes an existing profile, or saves the scheduled switches, must say which version of the profiles it was based on. If the profiles on the Trio phone were changed in the meantime, the command is rejected, so that a remote change cannot overwrite a newer change by mistake. Refresh *LoopFollow* and try again.
- A profile command that Trio has already received once is rejected.

Trio answers with the result, for example "Profile '...' activated", "Profile '...' saved" or "Scheduled switches saved".

Whether and how you can send these commands depends on your version of *LoopFollow*. See the [LoopFollowDocs](https://loopfollowdocs.org/remote/remote-control-trio/).

- - -

## Troubleshooting

This section covers known troubleshooting issues:

* *Nightscout* not displaying Trio data: [Configure for OpenAPS](#configure-for-openaps)
* Was able to select Trio Remote Control in *LoopFollow* but it is no longer working: [Stop *Nightscout* access from the *Loop* app](#stop-nightscout-access-from-the-loop-app)
* Cannot select Trio Remote Control in *LoopFollow*: [Update Profile](#update-profile)

### Configure for OpenAPS

The *Nightscout* version must be 15.0.2 (or newer) to properly display the OpenAPS pill with Trio 0.5.x (or newer). Check your revision: *Nightscout* URL, Menu, scroll to bottom and examine the About section.

If you transitioned from the *Loop* app, you must make some modifications to *Nightscout* before you will be successful viewing your Trio data in your *Nightscout* site.

In *Nightscout*, you need to modify these config vars:

| Config Var | `Loop` |    `Trio` |
|:--|:--|:--|
| `ENABLE` | `loop` | `openaps` |
| `SHOW_PLUGINS` | `loop` | `openaps` |
| `SHOW_FORECAST` | `loop` | `openaps` |

Remember to restart the *Nightscout* server (restart dynos) after updating these variables.

### Stop *Nightscout* access from the *Loop* app

If you were previously running the *Loop* app:

* Remove *Nightscout* from *Loop* Services
* Add *Nightscout* credentials to Trio
    * You need the URL and the API_SECRET.

In addition to this step, you may need to force the profile (from Trio) to upload to *Nightscout* and overwrite the one stored as the default profile in *Nightscout*.

### Update Profile

If you were previously running the *Loop* app, take the actions in the [previous section](#stop-nightscout-access-from-the-loop-app) and then force the profile to update.

To force a profile to update to *Nightscout*, go to the Trio app and toggle `Allow Uploading to Nightscout` off (disable) and then enable it again. In this section "profile" means the profile that Trio uploads to *Nightscout*. It also carries the information *LoopFollow* needs to reach the Trio phone.

Once the user has toggled "Allow Uploading to Nightscout", *LoopFollow* needs to be refreshed (pull down glucose value to refresh) or re-started in order to fetch the correct information. *LoopFollow* will refresh eventually, but most users are impatient.

If the Debug Info in *LoopFollow* is missing a Device Token or a Bundle ID, as shown on the left side of the graphic, you need to make sure the *Loop* app is no longer uploading to *Nightscout* and force the profile to update.

![LoopFollow debug info indicates a problem](img/lf-force-ns-profile.svg){width=600}
{align=center}

### Trio Remote Control Stops Working

Other signatures that you need to [force the update](#update-profile) are shown in the graphics below - for both these instances, Trio Remote Control (TRC) was working with *LoopFollow* and then stopped working:

| TRC Option Not Allowed | TRC Error |
|:-:|:-:|
| ![cannot select trio remote control ](img/lf-trc-not-shown.png){width="300"} | ![LoopFollow settings](img/lf-trc-error-wrong-profile.png){width="300"} |


- - -

## Build *LoopFollow*

The *LoopFollowDocs* have complete build instructions:

* [LoopFollowDocs: Build Options](https://loopfollowdocs.org/build/build-options/)
