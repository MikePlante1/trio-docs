# Nightscout

!!! tip "Highlights"
    - *Nightscout* is optional but encouraged
    - *Nightscout* is a useful tool for data analysis and followers
    - Create a *Nightscout* server and input your URL and `API_SECRET` in *Trio*.  
      Test the connection and enable `Allow Uploading to Nightscout`.

## Nightscout Introduction

[Nightscout](http://nightscout.info) (NS) is an open-source project that allows real-time access to CGM data via a personal website, smartwatch viewers, or apps and widgets available for smartphones. Setting up a *Nightscout* web app is recommended to visualize your *Trio* closed loop. 

*Nightscout* allows a user to upload CGM data from various sources to an online database and cloud computing service. The information is then processed and displayed visually as a graph. Plugins also allow more information to be shown about *Trio*. 

Even if you don't choose to share your *Nightscout* site
with another person, it will be helpful for you to visualize what the loop is doing and what it's been doing, plus generate helpful reports for understanding your data.

[For help making a Nightscout account, please see the OpenAPS documentation.](https://openaps.readthedocs.io/en/latest/docs/While%20You%20Wait%20For%20Gear/nightscout-setup.html)

!!! warning "Your Nightscout site holds health data"

    Everything Trio uploads can be seen by anyone who can open your *Nightscout* site. Protect your site (for example by requiring a token to view it), keep your `API_SECRET` private, and never post your *Nightscout* URL or `API_SECRET` in public.

## Trio Setup

The *Nightscout* settings are in **`⚙️ Settings › Services › Nightscout`**. The screen has three sub-pages, **Connect**, **Upload**, and **Fetch**, and a **Backfill Glucose** button.

You can also connect *Nightscout* during onboarding. See [Nightscout During Onboarding](#nightscout-during-onboarding).

### Connect

1. Tap **`⚙️ Settings › Services › Nightscout › Connect`**.
2. In **URL**, enter your ***Nightscout* URL**, including the `https://`, for example `https://your-site.example.com`.
3. In **API secret**, enter your **`API_SECRET`**, for example `your-api-secret`.
4. Tap **Connect to Nightscout**. Trio tests the connection. When it works, the message **Connected!** appears and the **Connect** row on the *Nightscout* screen shows a green check mark.

!!! important "A Nightscout URL starts with httpS://"
    
     Your *Nightscout* URL must start with `https://`.  
     To set this up correctly, do not forget the letter `s` between `http` and `://`. Otherwise Trio shows **Invalid URL**.

Once connected, the page shows:

- **Open Nightscout**: opens your site in the browser.
- **Disconnect and Remove**: removes the URL and API secret from Trio. Data already uploaded stays on your *Nightscout* site.

Your URL and API secret are stored in the iPhone's keychain (the secure storage iOS provides for passwords).

!!! note

    Connecting alone does not upload or download anything. You choose that on the **Upload** and **Fetch** pages.

### Upload

**`⚙️ Settings › Services › Nightscout › Upload`**

| Setting | Default | What it does |
|---|---|---|
| **Allow Uploading to Nightscout** | OFF | Main switch for all uploads from Trio to *Nightscout*. Nothing is uploaded while this is off. |
| **Upload Glucose** | ON | Uploads CGM readings from Trio to *Nightscout*. Only has an effect when **Allow Uploading to Nightscout** is on. Turn it off if another app (for example your CGM app or xDrip4iOS) already uploads glucose to the same site, to avoid duplicate readings. |
| **Upload CGM Sensor States** | OFF | When your CGM reports a state in which it cannot give a usable reading, such as a sensor error or warmup, Trio uploads that state to *Nightscout* as a note. Each state is noted once, and noted again if it returns after usable readings resumed. Requires **Allow Uploading to Nightscout**. Supported for Dexcom G6 and G7. |

!!! note "Upload Glucose default"

    The in-app help text for **Upload Glucose** says "Default: OFF", but on a new installation the setting is on. Check the switch yourself.

One more *Nightscout* upload setting lives elsewhere:

| Setting | Where | Default | What it does |
|---|---|---|---|
| **Watch Battery to Nightscout** | `⚙️ Settings › Devices › Smart Watch › Apple Watch` | OFF | Adds the Apple Watch battery level and charging state to the device status Trio uploads. Anyone who can see your *Nightscout* sees it too. |

#### What Trio Uploads

When **Allow Uploading to Nightscout** is on, Trio uploads:

- **Carbs** (and fat and protein entries, if you use them)
- **Insulin**: boluses, automatic boluses (SMB), temporary basal rates, pump suspend and resume, and insulin you logged as given outside the pump. A bolus that was started on the pump itself rather than in Trio is marked as such.
- **Temp Targets** and **Overrides**
- **Device Status**, uploaded as Trio runs its loop cycles:
    - the algorithm's latest suggestion and what was actually enacted, including the reason text and glucose forecasts
    - insulin on board (IOB), and a forecast of how IOB is expected to decline
    - the current dosing mode and a recommended bolus figure used by follower apps
    - pump status: battery, reservoir, whether the pump is bolusing, and whether insulin delivery is **suspended**
    - iPhone battery level and whether it is charging
    - Apple Watch battery, only if **Watch Battery to Nightscout** is on
- **Therapy profiles**: see below
- **Glucose**, only if **Upload Glucose** is on
- **CGM sensor state notes**, only if **Upload CGM Sensor States** is on

Uploads need an internet connection. Trio keeps track of entries that have not been uploaded yet and tries again later.

#### Therapy Profile Upload

Trio uploads your therapy settings to the *Nightscout* profile store when you turn on **Allow Uploading to Nightscout** and again whenever they change.

- **All** of your [Therapy Profiles](../therapy/therapy-profiles.md) are uploaded, each with its basal rates, carb ratios, insulin sensitivities, and glucose targets. The profile that is active in Trio is marked as the default profile in *Nightscout*.
- Your scheduled profile switches are uploaded with the profiles.
- Each time the active profile changes in Trio, a **Profile Switch** entry is uploaded, so the change shows on the *Nightscout* timeline and in reports.
- The upload also contains your glucose units, duration of insulin action, time zone, override presets, and the app's expiration date.
- For [Remote Control](../features/remote-control.md) and follower apps, the upload also includes technical details of your Trio installation: the app identifier, your Apple developer Team ID, and the push notification token of your iPhone.

!!! warning "Uploading does not change how Trio doses"

    *Nightscout* shows a copy of your settings. Editing a profile on the *Nightscout* website does not change the settings Trio uses. Change therapy settings in Trio, and discuss changes with your care team.

### Fetch

**`⚙️ Settings › Services › Nightscout › Fetch`**

| Setting | Default | What it does |
|---|---|---|
| **Allow Fetching from Nightscout** | OFF | Lets Trio download **carbs** and **temp targets** that were entered in the *Nightscout* Careportal or uploaded by another app or device. |

!!! warning "Fetched carbs affect insulin dosing"

    Carbs that Trio fetches from *Nightscout* are treated like carbs entered in Trio, and Trio may deliver insulin for them. Anyone who can write to your *Nightscout* site can add them. Only turn this on if you understand who and what can add entries to your site, and keep your `API_SECRET` private.

Fetching does not download glucose. To use *Nightscout* as your glucose source, see [Nightscout as CGM](../devices/cgm.md#nightscout-as-cgm). Sending commands to Trio from another phone is a separate feature, see [Remote Control](../features/remote-control.md).

### Backfill Glucose

Tap **Backfill Glucose** on the *Nightscout* screen to download the last 24 hours of glucose readings from your connected *Nightscout* site into Trio. This is useful to fill gaps in the glucose graph, for example after reinstalling Trio. If it fails, Trio shows **Backfill Failed** with the reason.

## Nightscout During Onboarding

The onboarding wizard that runs when you first set up Trio offers to connect *Nightscout* (it is optional there too). In the wizard you can:

- enter your URL and API secret and connect,
- choose to **import your existing therapy settings** from *Nightscout* (Glucose Targets, Basal Rates, Carb Ratios, Insulin Sensitivities) or start from scratch,
- choose whether to turn on **Allow Uploading to Nightscout**, **Upload CGM Sensor States**, and **Upload Glucose**.

If your *Nightscout* site holds several profiles, Trio imports them as [Therapy Profiles](../therapy/therapy-profiles.md). Profiles that Trio cannot use are skipped, and Trio tells you which ones and why. You can create those later in **`⚙️ Settings › Therapy › Therapy Profiles`**.

!!! warning "Review imported settings"

    Imported settings are only as good as what is stored in *Nightscout*, which may be out of date. Trio walks you through each therapy setting after the import. Check every value carefully, ideally with your care team, before you rely on it.

Importing therapy settings from *Nightscout* is only offered during onboarding. There is no import button on the *Nightscout* settings screen.

!!! note

    This page is not medical advice. Talk to your care team before changing therapy settings.
