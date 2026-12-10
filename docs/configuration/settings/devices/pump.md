# Insulin Pump
This section allows you to choose your insulin pump. Most options are self-explanatory.  For more information on compatible insulin pumps, please see the following [link](../../../install/build/requirements/devices/pump.md/#compatible-pumps)

## Step 1: Add Pump

The first step in setting up your insulin pump on Trio is to open Settings, tap "Devices", then "Insulin Pump", and tap the "Add Pump" button

![Pump Selection](img/Pump_selection.png)
{align=center}

## Step 2: Select Your Pump
The "Add Pump" list groups the pumps by manufacturer. Select your pump from the in-app list and from the options below for step-by-step instructions. The links below will guide you through the connection instructions for your specific pump.

| Section in the app | Entry in the app | Instructions |
|---------|---------|---------|
| Insulet | Omnipod (Classic, DASH, 5) | [Omnipod](#omnipod) |
| Medtronic | MiniMed (x15, x22, x23, x54) | [Medtronic](#medtronic) |
| Medtrum | Medtrum Nano (200U, 300U) | [Medtrum Nano](#medtrum-nano) |
| SOOIL | Dana (DanaRS, Dana-i) | [Dana](#dana) |
| Tandem | Tandem Mobi (Beta) | [Tandem Mobi (Beta)](#tandem-mobi-beta) |
| Simulator | Pump Simulator | [Pump Simulator](#pump-simulator) |

!!! info "Removing or Changing a Pump"
    To switch to a different pump, first remove the current one. Tap your pump in the "Insulin Pump" screen to open its settings and use the delete option there. Each pump has its own steps. For example, an Omnipod Pod must be deactivated first.

- - -

### Omnipod
Select "Omnipod" for all Omnipod Pod types. The first steps are the same for every Pod type. You choose the Pod type in Step 7.

**Step 3**
Begin the process of configuring your Pod by tapping the "Continue" button at the bottom of the "Pod Setup" screen

![Pod Setup Screen](img/1_eros_dash_pod_setup.png){ width="300px"  }
{align=center}

**Step 4**
Choose the expiration reminder that you prefer and tap "Next"

![Expiration Reminder Screen](img/2_eros_dash_pod_expiration.png){ width="300px"  }
{align=center}

**Step 5**
Choose the low reservoir reminder that you prefer and tap "Next"

![Low Reservoir Screen](img/3_eros_dash_pod_low_res.png){ width="300px"  }
{align=center}

**Step 6**
Choose your insulin type and tap "Continue"

![Insulin Type Screen](img/4_eros_dash_pod_insulin_type.png){ width="300px"  }
{align=center}

**Step 7**
Select which Omnipod Pod type you will use with Trio and tap "Confirm Pod Type". Be sure to select the correct Pod type, or Trio will not be able to communicate with the Pod.

- "Omnipod Classic" (also known as Eros): clear needle tab, 6-character LOT number starting with "L". Continue with [Omnipod Classic (Eros)](#omnipod-classic-eros).
- "Omnipod DASH": blue needle tab, 12-character LOT number typically starting with "PD1". Continue with [Omnipod DASH](#omnipod-dash).
- "Omnipod 5": clear needle tab, 12-character LOT number typically starting with "PH1" or "PR1". Continue with [Omnipod 5](#omnipod-5).

![Pod Type Screen](img/select_omnipod_type.png){ width="300px"  }
{align=center}

#### Omnipod Classic (Eros)

**Step 8**
Connect your RileyLink, OrangeLink, or EmaLink and tap "Continue"

![Eros Screen ](img/5_eros_pod_link_setup.png){ width="300px"  }
{align=center}

**Step 9**
Follow the on-screen instructions to fill and pair your Pod, attach it, and insert the cannula. Tap "Finish Setup" on the "Setup Complete" screen.

**Step 10**
Continue to [Connect CGM](cgm.md) _OR_ return to [New User Setup](../../new-user-setup.md)

- - -

#### Omnipod DASH

**Step 8**
Follow the on-screen instructions to fill and pair your Pod, attach it, and insert the cannula. Tap "Finish Setup" on the "Setup Complete" screen.

**Step 9**
Continue to [Connect CGM](cgm.md) _OR_ return to [New User Setup](../../new-user-setup.md)

- - -

#### Omnipod 5

!!! info "SmartAdjust Is Not Used"
    When an Omnipod 5 Pod is paired with Trio, the Pod's own "SmartAdjust" technology is not used. Trio's algorithm controls insulin delivery instead.

**Step 8**
Omnipod 5 requires a certificate to be downloaded from the Internet and stored on your phone. On the "Omnipod 5 Setup" screen, tap "Continue" to download it. This is a one-time action that requires Internet access. Future Pods will not need this step or an Internet connection.

![O5 Screen 5](img/5_o5_get_cert.png){ width="600px"  }
{align=center}

**Step 9**
Follow the on-screen instructions to pair your Omnipod 5 Pod

![O5 Screen 6](img/6_pair_o5_pod.png){ width="450px"  }
{align=center}

**Step 10**
Proceed through the steps to insert the cannula

![O5 Screen 7](img/7_o5_insert_cannula.png){ width="600px"  }
{align=center}

**Step 11**
Setup complete! Tap "Finish Setup".

![O5 Screen 8](img/o5_setup_complete.png){ width="300px"  }
{align=center}

**Step 12**
Continue to [Connect CGM](cgm.md) _OR_ return to [New User Setup](../../new-user-setup.md)

If you later need to check or replace the stored certificate, open the Omnipod settings in Trio and tap "Omnipod 5 Support".

- - -

### Dana
**Step 3**
Select your Dana pump model from the list ("Dana-i/i2" or "DanaRS-v3") and tap "Continue"

![Dana Screen 1](img/1_dana_pump_selection.png){ width="300px"  }
{align=center}

**Step 4**
Read the in-app information and tap "Continue" when ready to proceed

![Dana Screen 2](img/2_dana_pump_setup.png){ width="300px"  }
{align=center}

**Step 5**
Choose your insulin type and tap "Continue"

![Dana Screen 3](img/3_dana_insulin_type.png){ width="300px"  }
{align=center}

**Step 6**
Choose your insulin delivery speed and tap "Continue"

![Dana Screen 4](img/4_dana_delivery_speed.png){ width="300px"  }
{align=center}

**Step 7**
Select your pump from the list of found pumps

![Dana Screen 5](img/5_dana_scan_connect.png){ width="300px"  }
{align=center}

If your pump is a Dana-i2, Trio then asks whether the pump should lock its buttons automatically. Choose "On" or "Off".

**Step 8**
Continue to [Connect CGM](cgm.md) _OR_ return to [New User Setup](../../new-user-setup.md)

- - -

### Medtrum Nano

Both the 200U and 300U versions of the Medtrum Nano are set up the same way. You need the pump base (the reusable part) and a new reservoir patch.

**Step 3**
Read the "Welcome" screen and tap "Continue"

**Step 4**
Choose your insulin type and continue

**Step 5**
On the "Patch Settings" screen, review the patch options and tap "Continue". The options are:

- "Max hourly insulin" and "Max daily insulin": limits on insulin delivery that are saved to the pump. Discuss suitable values with your care team.
- "Alarm Setting": how the pump signals alarms (light, vibrate, beep, or a combination).
- "Patch Lifetime": normal lifetime (3 days 8 hours) or extended lifetime. The patch is intended to be used for only 3 days and 8 hours. If you choose extended lifetime, the app warns "Use at your own risk!", because the patch may become unreliable after that time. Extended lifetime is not recommended.
- "Notification for low reservoir"

**Step 6**
On the "Pump base settings" screen, enter the serial number of your pump base, or scan it with the camera. You can find it on the back of the pump base or on the product box. Tap "Save and continue".

**Step 7**
On the "Patch Priming" screen, follow the on-screen instructions to fill the patch with insulin and attach it to the pump base, then tap "Start priming"

**Step 8**
On the "Patch Activation" screen, follow the on-screen instructions to attach the patch to your body, then tap "Activate Patch"

**Step 9**
Continue to [Connect CGM](cgm.md) _OR_ return to [New User Setup](../../new-user-setup.md)

- - -

### Medtronic

**Step 3** Choose your insulin type and tap "Continue"

![Medtronic Screen 1](img/1_medtronic_insulin_type.png){ width="300px"  }
{align=center}

**Step 4**
Connect your RileyLink, OrangeLink, or EmaLink and tap "Continue"

![Medtronic Screen 2](img/2_medtronic_link_setup.png){ width="300px"  }
{align=center}

**Step 5a**
Enter your pump region and color

**Step 5b**
Enter your 6-digit pump ID

Then, tap the "Connect" button when it turns blue at the bottom.

![Medtronic Screen 3](img/3_medtronic_pump_setup.png){ width="300px"  }
{align=center}

**Step 6**
Continue to [Connect CGM](cgm.md) _OR_ return to [New User Setup](../../new-user-setup.md)

- - -

### Tandem Mobi (Beta)

!!! warning "Beta"
    The Tandem Mobi pump driver is still a beta, and the app lists it as "Tandem Mobi (Beta)". It delivers insulin and has had less real-world use than the other pump drivers. Please read the [Tandem Mobi requirements, cautions, and known limitations](../../../install/build/requirements/devices/pump.md#tandem-mobi) before you start. The use of Tandem pumps with Trio is not supported by Tandem. This guide is not medical advice. Talk to your care team if you are unsure whether this is right for you.

!!! info "Before You Start"
    - Have the Mobi **charging pad** plugged in and within reach. Pairing only works while the pump is on the pad.
    - Find the pump's **6-digit pairing code**. It is printed on the inside of the cartridge area, labeled "PIN".
    - Unpair the pump from any other app and remove it from your iPhone's saved Bluetooth devices (iOS Settings, Bluetooth, tap the pump, choose "Forget").
    - If Control-IQ (Tandem's own automated insulin delivery algorithm) is on, Trio will turn it off during setup.
    - Check that the basal rates and the maximum basal and bolus limits in Trio are the ones you want to use. Trio saves them to the pump at the end of setup.

**Step 3**
Read the "Tandem Mobi Setup" screen and tap "Continue"

**Step 4**
Choose your insulin type and tap "Continue"

**Step 5**
On the "Sound Settings" screen, choose "Beep" or "Vibrate" for each kind of pump event (General (Temp Basal and Bolus), Quick Bolus, Reminders, Alarms, and Alerts), then tap "Continue"

!!! info "The pump cannot be silent"
    The pump beeps or vibrates for every temp basal and bolus command that Trio sends. There is no silent option for these commands at this time. With automated dosing this happens about every 5 minutes.

**Step 6**
Place your Mobi on the center of the charging pad and wait for Trio to find it

If the pump is not found, tap "Pump not detected?" for tips. If the charging pad and pump do not light up, try a different USB cord or charger. Do not use a USB-C to USB-C cable or a high-wattage charger. If the pump is off or out of battery, hold down the button on the pump for 30 seconds while it is on the pad to wake it up.

**Step 7**
When Trio asks you to, pick up your pump, wait a second, then double-press the button on the pump. You should hear two beeps.

**Step 8**
Enter the pump's 6-digit pairing code and tap "Pair". Authenticating with the pump can take up to 60 seconds.

**Step 9**
If Trio shows the "Load Pump History" screen, it lists what the pump reports: its insulin on board (IOB, the insulin still working in the body), the last bolus, and the current basal rate. Choose one:

- "Load Pump History into Trio": Trio reads the past 6 hours of the pump's insulin delivery history, so that insulin is included in Trio's IOB.
- "Do Not Load": Trio will not count insulin this pump delivered before you connected it.

!!! warning "Insulin Already Delivered"
    If the pump delivered insulin in the last few hours and you choose "Do Not Load", Trio's IOB will be lower than the insulin that is really active, and Trio may recommend or deliver more insulin than it otherwise would. If you load the history, check what was imported on Trio's insulin treatments page afterwards.

**Step 10**
Keep the pump near your phone while Trio finishes setup. If Control-IQ is on, Trio shows a "Control-IQ Is On" message and turns Control-IQ off when you continue. Setup cannot finish while Control-IQ is still on. Trio then saves your basal rates, delivery limits, and the time to the pump.

!!! warning "If Settings Are Not Saved"
    If Trio shows "Pump Settings Not Saved", tap "Try Again" with the pump close to your phone. Until your basal rates are saved to the pump, the pump keeps using its own settings, it may not deliver what Trio shows, and Trio will not set temporary basal rates.

**Step 11**
When you see "Your Tandem pump is connected!", tap "Finish". Keep your pump nearby and within Bluetooth range.

**Step 12**
Continue to [Connect CGM](cgm.md) _OR_ return to [New User Setup](../../new-user-setup.md)

#### Tandem Mobi Pump Settings

After setup, tap your pump in the "Insulin Pump" screen to open the Tandem Mobi settings. From there you can:

- See and dismiss "Pump notifications" (the pump's own alerts and alarms).
- Suspend and resume insulin delivery.
- Set or stop a temp basal by hand ("Set temp basal").
- Change the "Insulin type", "Sound settings", and "Alert Settings", and view "Pump Information".
- Use "Change Cartridge", "Fill Tubing", and "Fill Cannula" when you change your cartridge or infusion site.
- Check the pump's clock and use "Manually sync Pump time".
- Open "Troubleshoot connection" if the pump is disconnected.
- "Delete Pump" to remove the pump from Trio.

!!! warning "Control-IQ Settings"
    The Tandem Mobi settings also include "Control-IQ Settings" and "Mobi CGM settings". These belong to the pump's own Control-IQ algorithm. Switching the pump to Control-IQ turns off Trio's closed loop, and the screen shows "Control-IQ pump algorithm enabled". Trio does not dose automatically while Control-IQ is on. Discuss any change of algorithm with your care team first.

!!! warning "Deleting the Pump"
    If you delete the pump from Trio, you need the charging pad to pair it again. Do not delete the pump unless you have the charging pad available.

If Trio cannot reach the pump (for example it is out of range or Bluetooth is off), the pump keeps delivering insulin from its own saved settings and Trio cannot change delivery until it reconnects.

- - -
  
### Pump Simulator

!!! warning
    If using a pump simulator, it is important to understand:
     
    - You will only experience the user interface of Trio.
    - Using a pump simulator does not indicate how the app will perform, nor will it give accurate guidance or suggestions for insulin dosing.
    - Trio may not run consistently in the background when using a pump simulator.
    - If you use a pump simulator and switch to a live pump, you must delete all insulin dosing history by uninstalling the Trio app and reinstalling it.
    - **Only use a pump simulator if you understand the conditions above.**
    
**Step 3**
Choose from the variety of simulator pump options and tap "Done" in the upper right corner to activate the pump simulator

![Pump Simulator](img/pump_simulator.png){ width="300px"  }
{align=center}

**Step 4**
Continue to [Connect CGM](cgm.md) _OR_ return to [New User Setup](../../new-user-setup.md)

- - -
