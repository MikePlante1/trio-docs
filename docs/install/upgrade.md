# Upgrade

Regardless of Build Method, you can only upgrade (build a newer version or different feature branch) or update (build the same version) if you have a valid Apple Developer account.

* Sign your developer agreements promptly

Other tasks required to upgrade to the latest version, or to rebuild to keep *Trio* working on your phone, depend on your build method.

* [Browser Build Update](build/browser/browser-update.md){: target="_blank" }
* [Mac Build Update](build/mac/update.md){: target="_blank" }

## Updating from Version 1.0.x to 1.1.0

Read this section before you install *Trio* 1.1.0 over an existing 1.0.x app. Build over your existing app. Do not delete the old app first, because deleting it removes your settings and history.

!!! warning "Check these items right after you update"

    Version 1.1.0 changes how alarms and some Dexcom sensors are handled. After the first start of the new version, check each item below before you rely on *Trio* as usual.

    * **Glucose alarms start at default values.** The low and high glucose notification settings from 1.0.x are replaced by the new Glucose Alarms. Your old limits are not carried over. The new alarms start with default thresholds, for example Low at 72 mg/dL (4.0 mmol/L) and High at 270 mg/dL (15.0 mmol/L). Open the alarm settings and set them the way you need them. See [Trio Notifications](../configuration/settings/notifications/trio-notifications.md).
    * **Alarm permission on iOS 26 and newer.** On the first start after the update, *Trio* asks for permission to use Alarms. *Trio* uses this permission to ring alarms that have **Override Silence & Focus Mode** turned on, even when the phone is silenced, a Focus is on, or iOS has paused *Trio* in the background. If you do not allow it, *Trio* falls back to playing the alarm sound itself, which is less reliable when the app is in the background. See [Trio Notifications](../configuration/settings/notifications/trio-notifications.md).
    * **Dexcom G6 and Dexcom ONE.** Your existing setup is moved to a new Dexcom G6 / ONE integration. It starts in Passive Mode, which means *Trio* listens to the Dexcom app on the same phone. The Dexcom app must stay installed and must be running the sensor session. Open the CGM settings and confirm that readings arrive. See [Dexcom G6 / ONE](../configuration/settings/devices/cgm.md#dexcom-g6-one).
    * **Dexcom G5 is no longer supported.** Version 1.1.0 does not include a Dexcom G5 connection. If you used a G5 with 1.0.x, plan for a different CGM before you update.
    * **Therapy settings.** Your existing basal rates, carb ratios, insulin sensitivities and glucose targets are kept and become the therapy profile named "Default". See [Therapy Profiles](../configuration/settings/therapy/therapy-profiles.md).

    If *Trio* has no glucose readings, it cannot automate insulin delivery. Keep your usual backup plan available until you have seen fresh readings and successful loops in the new version.

### Device Requirements

* iPhone: iOS 17.6 or newer. This is the same as version 1.0.x.
* Apple Watch: watchOS 10.6 or newer. Version 1.0.x worked with watchOS 10.0. Update your watch first if it is on an older version.
* See [Compatible Phones](build/requirements/devices/iphone.md) for details.

### Build Requirements

* No new Identifiers are needed for version 1.1.0. You do not need to run `Add Identifiers` again if you already built 1.0.x with a browser.
* Browser Build: the `Trio Watch App` and `Trio Watch Complication` Identifiers must have the `Trio App Group` assigned. This was already part of the setup instructions, but version 1.1.0 is the first version where the build fails without it. See [Browser Build Update](build/browser/browser-update.md#updating-from-version-10x-to-110).
* Mac Build: use the most recent released versions of *Xcode* and macOS. See [Mac Build Update](build/mac/update.md).

### Going Back to 1.0.x

Going back to an older version after you have run 1.1.0 is a downgrade. It has not been confirmed to work, and settings that 1.1.0 changed (for example the Dexcom G6 / ONE setup and the alarms) are not converted back. Read [Check the Version Numbers](return-to-main.md#check-the-version-numbers) and ask in the community before you try it.

!!! note "This is not medical advice"

    Updating changes the software that automates your insulin delivery. If you are unsure about alarm limits or other settings after updating, discuss them with your diabetes care team.
