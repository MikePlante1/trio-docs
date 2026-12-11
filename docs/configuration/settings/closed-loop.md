# Closing The Loop
Trio starts in **Open Loop**. This means Trio cannot make adjustments autonomously. Until you choose another Dosing Mode, the system relies on you for any and all insulin dosing.

!!! warning "Not medical advice"
    This page explains how the Dosing Mode setting works. It is not medical advice. Talk to your care team before you let Trio dose insulin automatically, and when you are unsure which mode is right for you.

## How to Close the Loop

1. Add your CGM and your pump in Trio. Until both are added, the **Dosing Mode** picker is greyed out and Trio shows "Add a CGM and pump to enable automated insulin delivery".
2. Open the Trio **Settings** screen.
3. Find the section called **Automated Insulin Delivery**, near the top.
4. Tap **Dosing Mode** and choose **Closed Loop**.

Tap the question mark next to the picker to read a description of every mode in the app.

![Dosing Mode picker](../img/closeLoop.png){ width="400px" }
{align=center}

Every mode still needs an active CGM sensor session and a connected pump.

## Dosing Modes

The Dosing Mode decides how much of Trio's insulin dosing decision is actually sent to your pump. In older versions of Trio this was a single Closed Loop switch. If you update from one of those versions, Trio keeps your choice: switch on becomes **Closed Loop**, switch off becomes **Open Loop**.

| Dosing Mode | What Trio does |
| --- | --- |
| **Closed Loop** | Trio adjusts your insulin automatically. |
| **Open Loop** | Trio only shows what it would do. It never changes your insulin. This is the starting mode. |
| **Low Glucose Suspend** | Trio may only lower or stop basal insulin. It will not correct highs. |
| **Basal Testing** | Trio steps in only if your glucose goes low. |

### Low Glucose Suspend

Low Glucose Suspend (LGS) lets Trio lower or stop your basal insulin when it forecasts that you are heading low. It will never give extra insulin to bring a high glucose down.

- Trio does not wait for one fixed glucose number. It watches your forecast and lowers basal early.
- While this mode is on, Trio acts as if your [Max IOB](therapy/units-limits.md#max-iob) is 0. Your saved Max IOB setting does not change, and it is used again when you leave this mode.
- If your Insulin on Board (IOB) is negative because LGS lowered your basal, Trio may give additional insulin until IOB is back at 0.

### Basal Testing

Basal Testing is meant for short, planned times when you want to check whether your basal rates hold your glucose steady.

- Trio makes no changes unless your glucose goes low. Then it stops your basal until you come back up.
- The glucose level at which Trio steps in is your [Minimum Safety Threshold](therapy/units-limits.md#minimum-safety-threshold), but never lower than 72 mg/dL (4.0 mmol/L) in this mode.
- Trio stops adjusting for sensitivity, so you see your own settings at work. The Sensitivity Ratio is held at 100%, and [Autosens](algorithm/autosens.md) and [Dynamic ISF](algorithm/dynamic-settings.md) are ignored. Your saved settings do not change.
- Like Low Glucose Suspend, Trio acts as if your Max IOB is 0.
- Turning this mode on cancels any temporary basal rate that Trio had set. A temporary basal rate that you set yourself is left alone.

!!! warning
    In Low Glucose Suspend and Basal Testing, Trio will not treat high glucose for you. In Open Loop, Trio will neither stop a low nor fix a high for you. You are responsible for watching your glucose and dosing in these modes.

## What is Closed Loop?
"Closed Loop" means Trio will use the settings and parameters you have inputted into the system to make automated insulin dosing decisions for you every 5 minutes. You need a working CGM and a connected pump.

!!! tip
    Trio works best as a closed loop system. If you need to test your settings, it's best to close the loop and follow the configuration [here](#want-to-stay-in-open-loop).

## What is Open Loop?
"Open Loop" means Trio cannot make any adjustments automatically. In open loop, the system relies solely on you to make any adjustments.  

You can control your pump and bolus with the Trio app, but nothing can be done without your approval. This is often referred to as running in open loop. Trio still shows what it would do, but your pump keeps running the basal rates you set, and every dose is your choice. You will get no Trio-initiated protection from lows or highs while in open loop. Trio essentially becomes a fancy non-AID PDM with a bolus calculator.

## Want to stay in Open Loop?
Many users feel the need to stay in open loop initially for a variety of reasons, such as testing settings or weariness about a new algorithm. It is not advised to keep the loop open with Trio due to the significant loss in functionality.

Instead, consider one of the limited [Dosing Modes](#dosing-modes). **Low Glucose Suspend** lets Trio lower basal to help prevent lows without treating highs. **Basal Testing** also holds the Sensitivity Ratio at 100%. Neither mode changes your saved settings.

You can get a similar result by hand in **Closed Loop** mode by configuring the following settings as such:

<div class="grid cards" markdown>
    
-   - Set [Max IOB](therapy/units-limits.md#max-iob) to **0**
    - Set [Autosens Max](algorithm/autosens.md#autosens-max) to **100%**
    - Set [Autosens Min](algorithm/autosens.md#autosens-min) to **100%**
    - All other [Algorithm Settings](algorithm/index.md) should remain at their defaults if you are a new user

-   !!! tip "Existing Users"
    If you are an existing user making these adjustments for testing your settings, Algorithm Settings can remain as you had them previously configured. Keep in mind: you may need to adjust them after your settings test is completed if there are significant changes made to your Core Trio Settings (basal, ISF, CR).

</div>

This will allow Trio to continue communications with your pump and CGM uninterrupted. Setting Max IOB this way will allow Trio to prevent lows by reducing basal, but will not allow Trio to treat highs automatically. Setting Autosens Max and Min this way will stop all algorithm sensitivity adjustments, and Trio will only utilize your profile settings as you entered them. This will significantly hinder the algorithm, turning it into a non-dynamic system with only low-prevention. This is much safer than attempting to run in open loop.

!!! caution "Former Loop Users"
    Loop and Trio function differently in open loop due to the differences in the underlying algorithms. It is rarely advised to stay in open loop with Trio, as most of the functionality of the algorithm depends on a closed loop system.


<!--## Settings
**I've been using Loop. Can I copy my settings?**

**_No._** Users coming from Loop usually adjust their ISF and CR settings to compensate for fluctuations in insulin needs throughout the day. When using those settings for Trio, the algorithm also adjusts to compensate for the fluctuations, which may result in over- or under-dosing. Please review the steps of monitoring Trio predictions and change your settings accordingly. It would help if you also read the section on [Coming from Other AID Systems](transition-qa.md).
-->
!!! tip
    
    Remember that everyone's diabetes is different, and there is no one-size-fits-all, so take the time to optimize your settings for the Oref algorithm.
