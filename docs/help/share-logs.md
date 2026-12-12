
# Sharing Trio Logs

Trio keeps a log of what the app, the algorithm, your pump, your CGM, and the Apple Watch app have been doing. When something goes wrong, these logs help volunteers and developers find the cause.

Since Trio 1.1.0 there are two ways to share logs, both under **`⚙️ Settings › Report a Problem`**:

- **Send to the Trio Team**: a private report that goes directly to the Trio team.
- **Share Trio Logs**: creates one file that you save or send yourself, for example to someone helping you on Discord or Facebook.

!!! tip "Check existing solutions"
    
    When you run into an issue and want to share your logs, please take a moment to check if it’s already been solved by browsing through [Facebook](https://facebook.triodocs.org/) or [Discord](https://discord.triodocs.org/) first.

!!! warning "Logs contain health data"

    Trio log files include glucose readings, insulin doses, carb entries, algorithm decisions, and your Trio settings. Trio removes some personal details before sharing (see [What Is Removed](#what-is-removed)), but it cannot remove everything that could identify you.

    - Only share logs with people you trust to help you.
    - Review the file before you post it anywhere public. Anyone can read a public Discord channel, Facebook group, or GitHub issue.
    - Never post logs in a public GitHub issue unless a developer asks you to and you are comfortable with it.

## The Report a Problem Screen

From within the **Trio** app, tap **`⚙️ Settings`**, scroll to the **Support & Community** section, and tap **`Report a Problem`**.

The screen offers:

| Option | What it does |
|---|---|
| **Send to the Trio Team** | Opens a form to send a private report (description, optional screenshots, optional logs) to the Trio team's server. |
| **Share Trio Logs** | Creates a log file and opens the iOS share sheet so you can save or send it yourself. |
| **Sent Reports** | Only shown after you have sent a report. Lists your report IDs and lets you delete a report. |
| **Open a GitHub Issue** | Opens the public Trio issue tracker in your browser. Only for bugs you can describe without personal or health data. |

The **Support & Community** section in Settings also has **Ask on Discord** and **Ask on Facebook** links.

!!! note "Send to the Trio Team may be missing"

    **Send to the Trio Team** is only shown when your iPhone supports Apple's App Attest service, which Trio uses to confirm to the server that the report comes from a genuine copy of the app. If the option is not shown, use **Share Trio Logs** instead.

## Share Trio Logs

Use this when a volunteer on Discord or Facebook asks for your logs, or when you want to keep a copy.

1. Tap **`⚙️ Settings › Report a Problem › Share Trio Logs`**.
2. A **Share Logs** sheet asks which logs you want. Choose one:
    - **All Logs**: everything listed under [What the Log File Contains](#what-the-log-file-contains).
    - **Pump Logs**: only the pump's device log. Shown only when a pump is set up.
    - **CGM Logs**: only the CGM's device log. Shown only when a CGM that Trio connects to directly is set up.

    If no pump or CGM is set up, Trio skips this question and uses **All Logs**.
3. A **How far back?** sheet asks for the time period. Choose **Last 24 Hours**, **Last 3 Days**, or **Last 7 Days**. Pick the shortest period that includes the problem.
4. Wait while Trio prepares the file. This can take a little while. If it fails, Trio shows "Could not prepare logs"; try again.
5. The standard **iOS share sheet** opens. Save the file to the Files app or send it with Mail, a messaging app, or any other destination in the share sheet.

The result is a single compressed file named like `Trio Logs 2026-01-31 0930.zip` (or `Trio Pump Logs ...` / `Trio CGM Logs ...`). It contains one text file that you can open with any text editor to review it.

!!! tip "Pump and CGM shortcuts"

    You can also create the device-only files from the device screens: **`⚙️ Settings › Devices › Insulin Pump › Share Pump Logs`** and **`⚙️ Settings › Devices › Continuous Glucose Monitor › Share CGM Logs`**. These rows appear only when the device is set up.

Trio keeps logs on your iPhone for about 8 days. Older entries are deleted automatically, so export soon after a problem happens.

### What the Log File Contains

An **All Logs** file starts with a summary and is followed by a time-ordered list of log lines.

Summary at the top:

- **App**: Trio version, build, branch, and commit, plus the versions of the built-in components.
- **Phone**: iOS version, iPhone model identifier, Low Power Mode on or off, and free storage.
- **Pump** and **CGM**: the device name and its technical status description.
- **Settings**: your Trio settings, algorithm preferences, and pump limits (such as maximum basal rate, maximum bolus, and duration of insulin action).
- **Alerts**: alerts issued by Trio and your devices in the chosen period (up to 200), and whether they were acknowledged.

Log lines, each marked with its source:

- **Trio**: the app's own log messages.
- **Algorithm**: each dosing decision, with glucose, insulin on board (IOB), carbs on board (COB), temporary basal rate, automatic bolus (SMB), predicted glucose, and the algorithm's reason text.
- **Pump** and **CGM**: communication with your devices.
- **Watch**: log messages from the Trio Apple Watch app, when one is paired.

**Pump Logs** and **CGM Logs** files contain the App and Phone summary, that one device's summary, and that one device's log lines. They do not include the Settings, Alerts, Trio, Algorithm, or Watch parts.

### What Is Removed

Before the file is created, Trio replaces the following values with placeholders such as `<nightscout-url>` or `<pump-serial-1>`:

- Your Nightscout address (URL and host name) and API secret
- Your Tidepool account email, account ID, and sign-in tokens
- Pump and CGM serial numbers, transmitter and sensor IDs, and Bluetooth device identifiers
- Device pairing codes, keys, and passwords
- Account names and passwords stored for CGM services, including a Dexcom Share account name that was used and later signed out during the chosen period
- Trio Remote Control shared secret, the names of people who sent remote commands, the push notification token, and the anonymous install ID used for [App Diagnostics](../configuration/settings/features/app-diagnostics.md)

!!! warning "What is not removed"

    - Glucose, insulin, carbs, algorithm decisions, and settings are **not** removed. They are the reason the log is useful.
    - Trio removes the values it knows about by looking for an exact match. It does not understand the text. Anything else you typed into Trio, for example the names you gave to presets or profiles, or notes, can still be in the file.
    - Dates and times, your iPhone model, and your pump and CGM type are included.

    Treat every log file as personal health data.

## Send to the Trio Team

Use this to report a problem privately to the Trio team. The report is not posted publicly.

1. Tap **`⚙️ Settings › Report a Problem › Send to the Trio Team`**.
2. Optionally enter a **Title**.
3. Describe what happened and what you expected. A description is required (up to 20,000 characters). Do not include more personal information than needed.
4. **Screenshots** (optional): tap **Add Screenshots** to attach up to 8 screenshots or photos. Trio redraws each image before sending, which strips location and camera information from the file. Whatever is visible in the picture is still sent, so check your screenshots for names or other details first.
5. **Your Logs**: **Attach My Logs** is **ON** by default. When on, Trio attaches an **All Logs** file covering the last 3 days, with the same content and the same removals as described above. The app states: "Includes glucose, insulin, carbs and your settings. Passwords and serial numbers are removed." Turn it off if you do not want to send logs.
6. **Contact**: **Stay Anonymous** is **ON** by default, and the report then does not include your name or contact details. Turn it off if you want the team to be able to follow up with you, then fill in any of **Name**, **Email**, **Discord Name**, **GitHub Username**.
7. Review the **Also Sent** section. These details are always sent with a report: **App Version**, **Build** (branch and commit), **iPhone Model**, **iOS Version**, **Pump**, and **CGM** (device type names).
8. Tap **Submit**.

When the report has been sent, Trio shows **Report Sent** with a report ID. Tap **Copy ID** if you plan to ask about the report on Discord or Facebook, so the team can find it.

!!! info "Where the report goes and how long it is kept"

    - Reports are sent over the internet to a server run by the Trio team (`support.triodocs.org`). Before sending, Trio uses Apple's App Attest service to show the server that the report comes from a genuine copy of the app.
    - The app states: "Reports go only to the Trio team and are deleted after 90 days. You can delete a report yourself at any time."
    - The Trio team is a group of volunteer open-source contributors. If you attach logs, they can see the health data in them.
    - Nothing is sent until you tap **Submit**. Your unsent draft is saved on your iPhone so you can finish it later.

!!! warning "This is not a medical or emergency service"

    A report is not monitored in real time and you may not get a reply, especially if you stay anonymous. The Trio team cannot give medical advice. For urgent problems with your diabetes management, use your backup plan and contact your care team.

### Delete a Sent Report

1. Tap **`⚙️ Settings › Report a Problem`**.
2. Under **Sent Reports**, tap the **⋯** button next to the report.
3. Tap **Delete Report** and confirm.

This removes the report and its files from the Trio team's server. Reports older than 90 days no longer appear in the list because the server has already deleted them. The list is stored on your iPhone, so it is lost if you delete and reinstall Trio.

### If Sending Fails

| Message | What to do |
|---|---|
| "The report is too large. Try fewer or smaller screenshots." | Remove some screenshots. |
| "Your logs are too large to send..." | Turn off **Attach My Logs** and use [Share Trio Logs](#share-trio-logs) instead. |
| "You've sent several reports today. Please try again tomorrow." | Wait until the next day. |
| "This build of Trio can't send reports..." | Use [Share Trio Logs](#share-trio-logs) instead. |
| "Trio couldn't confirm with Apple that this copy of the app is genuine..." | Check your internet connection and tap **Try Again** later. |

## Where to Share a Log File

- **Community troubleshooting**:  
    Post the file to the Trio [`#bug-reports`](https://discord.com/channels/1020905149037813862/1239982832026255521) channel on **Discord** or relevant **Facebook** groups when volunteers ask for it to help diagnose an issue. Remember that these places are public or semi-public. If you prefer, ask whether you can send the file in a private message, or use [Send to the Trio Team](#send-to-the-trio-team).

- **Developer bug reports**: A [**GitHub issue**](https://github.com/nightscout/Trio/issues/new/choose) is public and permanent. Describe the bug there without personal or health data, and send the logs privately with [Send to the Trio Team](#send-to-the-trio-team). Mention your report ID in the issue.

## Trio 1.0.x and Older

!!! note "Only for older versions"

    This section applies to Trio 1.0.x and older. We recommend updating to the latest release.

In older versions, the "*Share Logs*" feature exports the app’s logs from today and yesterday as two files, `log.txt` and `log_prev.txt`. These older log files are **not** cleaned of personal details, so review them before sharing.

- From within the **Trio** app,  
  tap **`⚙️ Settings › Support & Community › Share Logs`**
- Use the standard **iOS share sheet** to send these files via Mail, cloud-storage apps, or any other destination available in the share sheet.

!!! tip "Overcoming file size limits: Compress Logs"
    
    If Discord or Facebook complains about the file size when you upload the logs, **[compress them](#compressing-logs-trio-10x-and-older)** into an archive before sending. This is not needed from Trio 1.1.0 on, because the log file is already compressed.

## Compressing Logs (Trio 1.0.x and Older)

*Discord* and *Facebook* will **reject** your **file upload** if it is **larger than 25 MB**.  
In this case, you first need to compress the log files into an archive before sending.

The following sections describe how to do that on [Windows](#compress-logs-on-windows) and [macOS](#compress-logs-on-macos).

### Compress Logs on Windows

To compress the log files on *Windows*, you can use either a [graphical application](#compress-logs-on-windows-with-a-graphical-application) or the [terminal](#compress-logs-on-windows-in-the-terminal).

#### Compress Logs on Windows with a Graphical Application

1. Launch the Windows **File Explorer** 
2. **Select Log Files**  
    - Navigate to the folder containing the log files.
    - Hold ++control++ and **click** `log.txt`.
    - Hold ++control++ and **click** `log_prev.txt`.
3. **Compression**  
    - Right-click one selected file
    - Select `Send to`  in the contextual menu.
	    - Select `Compressed (zipped) folder`.
4. **Name Archive**  
    - Type `triologs.zip` and press **++enter++**.
    

#### Compress Logs on Windows in the Terminal

If you are not comfortable using the  **command line in a terminal** on *Windows*, consider using a [graphical application](#compress-logs-on-windows-with-a-graphical-application) instead; otherwise, keep reading.

Choose your favorite Windows Shell below **PowerShell** or "**Command Prompt (CMD)**", then follow the instructions.

<div class="grid" markdown>


=== "PowerShell"

    1. **Open PowerShell**:  
        - Right-click the `Start menu`
	    - Select `Windows PowerShell`.
    2. **Navigate to Log Folder**:  
         ```powershell
         cd $HOME\Downloads
         ```
        Replace `$HOME/Downloads` with the folder where you downloaded the log files.
    3. **Run Compression Command**:  
        ```powershell
        Compress-Archive -Path log.txt, log_prev.txt -DestinationPath triologs.zip
        ```
        where:
        - `-Path` is followed by the files to compress.
        - `-DestinationPath` is followed by the name of the ZIP archive file.
    4. **Verify Archive**:  
        A new `triologs.zip` archive file appears in the same folder.


=== "Command Prompt (CMD)"
    
    1. **Open Command Prompt**:  
        - Click the `Start menu`
	    - Type `cmd`.
	    - Press ++enter++.
    2. **Navigate to Log Folder**:  
         ```bat
         cd %USERPROFILE%\Downloads
         ```
               Replace `%USERPROFILE%\Downloads` with the folder where you downloaded the log files.
    3. **Run Compression Command**:   
         ```bat
         tar -a -c -f triologs.zip log.txt log_prev.txt
         ```
         where:
         - `tar` is the archiving utility.
         - `-a` selects the archive format based on the file extension (`.zip` in this case).
         - `-c` creates a new archive.
         - `-f` is followed by the name of the archive file.
         - `log.txt log_prev.txt` are the files to include in the archive.
    4. **Verify the Archive**:  
        A new `triologs.zip` archive file appears in the same folder.

    
</div>


### Compress Logs on macOS

To compress the log files on a *Mac*, you can use either a [graphical application](#compress-logs-on-macos-with-a-graphical-application) or the [terminal](#compress-logs-on-macos-in-the-terminal).

#### Compress Logs on macOS with a Graphical Application

1. Launch the **`Finder`**  application
2. **Select Log Files**:
      - Hold ++command++ and **click** `log.txt` 
	- Hold ++command++ and **click** `log_prev.txt`.  
3. **Compression**  :
    - Right-click the blue highlighted lines.
    - Select **`Compress`** in the contextual menu.
4. **Name Archive**:  
    - An `Archive.zip` file appears.
    - Rename it to `triologs.zip`.

#### Compress Logs on macOS in the Terminal

If you are not comfortable using the  **command line in a terminal** on your Mac, consider using a [graphical application](#compress-logs-on-macos-with-a-graphical-application) instead; otherwise, keep reading:

1. **Launch Terminal**:
    - Press ++command+space++
    - Type **`Terminal`** 
    - Press ++enter++
2. **Navigate to Downloads Folder**:  
    ```shell
    cd ~/Downloads
    ```
    Replace `~/Downloads` with the folder where you downloaded the log files.
3. **Create Archive**:
   To create the archive, you can use `zip` or `tar`.
    ```shell
    zip triologs.zip log.txt log_prev.txt
    ```
    If this method does not work because `zip` is not installed, you can install it like so:
    ```shell
    xcode-select --install
    ```
    You can also use the *tar gzip* **alternative** method to compress the log files:
    ```shell
    tar -czf triologs.tar.gz log.txt log_prev.txt
    ```
