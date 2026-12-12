
# App Diagnostics

**App Diagnostics** controls which technical information Trio sends to the Trio developers automatically. You find it in **`⚙️ Settings › Features › App Diagnostics`**.

Read the [Trio Privacy Policy](https://github.com/nightscout/Trio/blob/dev/PRIVACY_POLICY.md) for the full details. You can also open it with the **Privacy Policy** button at the top of the screen.

## Anonymized Data Sharing

**Default:** _Enable Full Sharing_

Choose one of three options. A change takes effect immediately.

| Option | Crash reports | Usage statistics |
|---|---|---|
| **Enable Full Sharing**: "Share anonymous crash reports + usage data." | Sent | Sent |
| **Crash Reports Only**: "Share only crash reports — no usage data." | Sent | Not sent (see [Active-User Count](#active-user-count)) |
| **Disable Sharing**: "Do not share any diagnostic data." | Not sent | Not sent (see [Active-User Count](#active-user-count)) |

Both kinds of sharing are turned on by default (you opt out, you do not opt in). If you do not want to share this information, open this screen and pick another option.

### Crash Reports

When Trio crashes, a crash report helps the developers find and fix the problem, which keeps the app stable and safe for everyone.

- **What is sent:** the time of the crash, the app's state when it crashed, your iPhone model and iOS version, general system information, a stack trace (technical information showing which part of the code failed), and a generated identifier that does not contain your name.
- **Where it goes:** to a **Google Firebase Crashlytics** project maintained by the Trio team. Crashlytics is a Google service, so Google's privacy policy applies to how it processes the data. Crash reports may be seen by the open-source contributors who maintain Trio.
- **How long it is kept:** according to the privacy policy, about 90 days.

When you choose **Disable Sharing**, crash reports that were waiting on your iPhone to be sent are discarded as well.

### Usage Statistics

Once every 24 hours while the app is running, and once after you install a new build, Trio sends a small usage report.

- **What is sent:**
    - App version, build date, branch, and commit, and the versions of built-in components
    - Whether the app was installed through TestFlight
    - An identifier Apple provides per app developer account (IDFV) and a random identifier created for this installation
    - iPhone hardware model, platform, and iOS version
    - Your pump model and your CGM type and model, when set up
    - Whether Nightscout, Tidepool, and Apple Health are set up (yes or no only)
    - A few settings: glucose units, whether closed loop is on, whether Live Activity is on, whether the calendar integration is on
    - How often the app was started in the last 7 days
    - Your iPhone's language and region setting (for example `en_US`) and time zone name (for example `America/New_York`)
- **Where it goes:** to a telemetry server run by the Trio team. No third-party analytics service is involved. Before sending, Trio uses Apple's App Attest service to show the server that the request comes from a genuine copy of the app.

Although no name or email address is sent, the identifiers, device details, and time zone could in principle be used to tell one installation from another. That is why you can turn this off.

### Active-User Count

Even when usage statistics are turned off (**Crash Reports Only** or **Disable Sharing**), Trio still sends a minimal request every 24 hours so the developers can count how many people use each version. According to the app and the privacy policy, it contains only:

- The app version
- A randomly generated installation identifier
- What triggered the request (for example app start or the daily timer)
- The type of any earlier error while sending

This minimal request cannot be turned off in the app.

### What Is Never Sent Automatically

Neither crash reports nor usage statistics include:

- Glucose readings, insulin doses, carb entries, or other therapy data
- Therapy setting values (basal rates, insulin sensitivities, carb ratios, glucose targets, maximum bolus, maximum basal)
- Your Nightscout address or API secret, your Tidepool sign-in details, or Remote Control secrets
- GPS or other precise location data
- App logs

Logs are only shared when you choose to share them yourself. See [Sharing Trio Logs](../../../help/share-logs.md).

## What's sent

Tap **What's sent** to see the exact usage report (shown as JSON, a structured text format) that Trio would send right now. Use **Copy JSON** to copy it. This lets you check the content before you decide which option to choose.

The same screen has a **Reset App Attest state** button. It is a troubleshooting tool for when sending is stuck. You normally never need it.

## Privacy details

Tap **Privacy details** for an in-app summary of what is sent, what stays on your device, how often data is sent, and how to opt out.

![App Diagnostics Settings](img/trio-app-diagnostics.png){width="500"}
{align="center"}
