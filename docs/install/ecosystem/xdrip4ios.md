# xDrip4iOS

xDrip4iOS (also known as "xDrip for iOS" or "xdripswift") is an open-source application to display real time blood glucose data.

If you prefer to use xDrip4iOS as a CGM source with *Trio* you must do several things:

* Build xDrip4iOS with the same Apple Developer ID as you use to build Trio
* In xDrip4iOS select use as a heartbeat for Trio (otherwise, your app will not loop properly).


## What Trio shows from xDrip4iOS

When xDrip4iOS is your CGM source, Trio shows the information xDrip4iOS shares with it. In Trio, open `Settings` > `Devices` > `Continuous Glucose Monitor` and tap "xDrip4iOS".

* **Data Source:** the sensor or service xDrip4iOS reads from, and whether xDrip4iOS runs as "Master" or "Follower".
* **Heartbeat:** "Enabled" or "Not used". If it shows "Not used", Trio is not using a heartbeat from xDrip4iOS and may not loop while the phone is locked or Trio is in the background.
* **Sensor:** sensor state, type, start and expiry dates, time remaining, transmitter ID, and battery, when xDrip4iOS provides them.
* **Readings:** the latest reading and a "History" list of recent readings.

Sensor status from xDrip4iOS, such as warm-up, expiry, a stopped or failed sensor, and calibration or quality warnings, also appears on Trio's home screen.

This information needs xDrip4iOS version 7.0.0 or newer. With an older version, Trio still receives glucose readings but shows less detail.

See [CGM settings](../../configuration/settings/devices/cgm.md#xdrip4ios) for more.

For more information, please refer to the [xDrip4iOS Documentation](https://xdrip4ios.readthedocs.io/en/latest/).
