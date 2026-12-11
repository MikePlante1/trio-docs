### Build the App

After you run Identifiers and Prepare the App, you are ready to Build.

1. Click on the `Actions` tab of your Trio repository
1. On the left side, click on <code>4. Build Trio</code>
1. On the right side, click `Run Workflow` to show a dropdown menu
    * You will see your default branch (typically this is `main`)
1. Tap the green button that says `Run workflow`.

> ![build app using github actions](../img/action-04-build-trio.svg){width="700"}
{align="center"}

#### Refresh, Do Not Repeat

!!! tip "Hit Refresh"
    After you tap the green Run workflow button, *GitHub* can be slow to update.

    * Refresh the browser if you are unsure if the action started
    * Do not start a new action until the first one completes

- - -

## Disable the DO NOT RUN Actions

You may notice some *GitHub* actions whose names start with `zzz [DO NOT RUN]`. Those are special actions that are used by the developers. They are skipped in your `Fork`, but you may see logs for them that indicate they were skipped or failed.

In *Trio* version 1.1.0, all of these developer actions are started by one action named `zzz [DO NOT RUN] Upstream automation`. The other `zzz [DO NOT RUN]` actions only run when that one calls them. To stop them all, click on `zzz [DO NOT RUN] Upstream automation`, click on the three dots at the upper right, and then select `Disable workflow`. If it already has the notation `disabled` beside it, there is nothing to do. Then you will avoid the annoyance of seeing logs that say the action was automatically run and then skipped.

Do not disable the numbered actions (`1. Validate Secrets`, `2. Add Identifiers`, `3. Create Certificates`, `4. Build Trio`). You need those to build.

> ![disable developer actions](../img/trio-disable-do-not-run.png){width="500"}


---

**Navigation:** [← Back: Prepare App](prepare-app.md) | [Next: Install from TestFlight →](../install-from-testflight.md)