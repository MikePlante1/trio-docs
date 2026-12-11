## Update Trio with Browser Build

With the automatic updates, this mostly requires you keep your Apple Developer account valid.

* Sign your developer agreements promptly
* Make sure you configured your Browser Build for automatic updates

### Automatic Schedule

Unless you changed the defaults, the `4. Build Trio` action in your `fork` runs by itself every Sunday.

* Each Sunday it checks whether the *Trio* branch you build from has new changes. If it does, your `fork` is updated and a new build is made
* On the second Sunday of each month it builds even when there are no changes. This keeps your *TestFlight* build from expiring
* If a scheduled run finds nothing to build, the run is cancelled and shows as cancelled (grey) in the Actions list. This is expected. A green check mark always means a new build was made and uploaded to *TestFlight*

When version 1.1.0 is released to the `main` branch, a `fork` with automatic updates enabled picks it up on the next Sunday run. You can also update sooner by hand, see [Update Manually](#update-manually).

!!! important "TestFlight may install the new version by itself"
    If automatic updates are enabled for *Trio* in the *TestFlight* app on your phone, a new build is installed as soon as it is available. Read [Updating from Version 1.0.x to 1.1.0](#updating-from-version-10x-to-110) before that happens, or turn off automatic updates in *TestFlight* until you are ready. See [Install from TestFlight](install-from-testflight.md).

### Update Manually

1. Open your `fork` of *Trio* on *GitHub*. If the message says the branch is "behind", tap `Sync fork` and then `Update branch`
1. Run the [`4. Build Trio`](actions/build-app.md) action
1. Wait for the build to appear in *TestFlight* and install it on your phone

### Updating from Version 1.0.x to 1.1.0

You do **not** need to run `2. Add Identifiers` again. Version 1.1.0 uses the same four Identifiers as version 1.0.x.

Before the first 1.1.0 build, check one thing in your *Apple Developer* account:

1. Open the [App IDs Identifier page](https://developer.apple.com/account/resources/identifiers/list)
1. Open the `Trio Watch App` Identifier and confirm that the `Trio App Group` is assigned under App Groups. If it is not, assign it and save
1. Do the same for the `Trio Watch Complication` Identifier
1. Open the `Trio` Identifier and confirm that it has the `Trio App Group` assigned and that Time Sensitive Notifications is enabled

These steps are described in detail at [Add Trio App Group to Identifiers](actions/prepare-app.md#add-trio-app-group-to-identifiers). In version 1.0.x the build still succeeded when the two watch Identifiers had no App Group. Starting with version 1.1.0, the build fails if it is missing.

Then run the actions in this order:

1. `4. Build Trio`. This is the only action you need. It includes the Create Certificates step, which renews your provisioning profiles after you change an Identifier
1. Only if the build fails with a message that a provisioning profile "doesn't include" an entitlement: fix the Identifier as described above, then run `3. Create Certificates`, and then run `4. Build Trio` again

After you install the new build, read [Updating from Version 1.0.x to 1.1.0](../../upgrade.md#updating-from-version-10x-to-110) for the things to check in the app, such as alarms and your CGM.
