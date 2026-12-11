# Bolus Calculator

<!-- Include the following
- How doses are calculated in bolus calc
- Interface walkthrough
- ??? Bill examples
- highlight confirmation feature
-->

## Bolus Calculator Interface

You can access the bolus calculator by tapping the <span style="color: #7d8cf2;">:fontawesome-solid-circle-plus:</span> icon on the main screen. The screen that opens is titled **Treatments**.

!!! warning "Not medical advice"
    The bolus calculator gives a recommendation based on your settings and current data. It does not replace your own judgement. You decide what to deliver. Talk to your care team about your settings and about how you bolus for meals.

There are 4 main sections of the Bolus Calculator Interface

![Bolus Calculation Sections](../img/calculator-sections.png){width="500"}
{align="center"}

### Dynamic Glucose Forecast

As you enter your carbs and insulin, this dynamic graph at the top of the bolus calculator will adjust the forecast lines or cone to account for your future data.  
Watch the video below to see this in action.

<div class="video-center">
  <video controls  preload="metadata" height="664" width="334">
    <source src="/usage/img/bolus-entry-dynamic-graph.mp4" type="video/mp4">
    Your browser doesn’t support the HTML5 video tag.
  </video>
</div>

Above the graph there are three small labels:

- **Insulin on board (IOB)**, shown in blue with a syringe icon. This is the insulin that is still active in your body.
- **Carbs on board (COB)**, shown in orange with a fork and knife icon. This is the amount of carbs Trio estimates are still being absorbed.
- **Eventual glucose**, shown with an arrow icon. This is where Trio forecasts your glucose will end up. It updates as you type carbs or a bolus.

In earlier versions of Trio the first two labels showed the carbs and insulin you were typing. They now show your COB and IOB.

### Meal Entry

In the Meal Entry section, you will enter your carbs. If you have [FPU](../../configuration/settings/features/meal-settings.md#enable-fat-and-protein-entries)'s enabled, you can also enter your fat and protein. The Fat field is on the left and the Protein field is on the right. This order changed in an earlier update, so Trio shows a one-time banner, "The order of Fat and Protein inputs has changed.", until you dismiss it.

Below this, there is a place to enter the time for future or past carbs. Tap **Now** to show the time picker. The minus and plus buttons move the time 15 minutes earlier or later.

!!! note "Backdated and future carbs"
    If you change the time, the carbs you typed are not added a second time in the calculation. Instead, Trio runs a forecast that includes the entry at the chosen time and uses the resulting COB. The calculation details then show "Backdated carbs (… g) included in COB calculation".

You can also add a note for this meal (up to 25 characters).

Each entry is limited by the [Max Carbs, Max Fat and Max Protein](../../configuration/settings/features/meal-settings.md#limits-per-entry) settings.

### Dosing Calculation

In the Dosing Calculation section, it starts with the [Reduced Bolus and Super Bolus options](../../configuration/settings/features/bolus-calculator.md#reduced-bolus-and-super-bolus-options) at the top, if you have those enabled. You can select one of them, or neither, but not both.

Below that is the **Recommendation**, the bolus amount that Trio has calculated. Tap the "i" icon for more details and [read the section below](#how-does-the-bolus-calculator-determine-dosage) for more details on the information shared when you tap on this icon.

The recommendation is **not** filled in for you. Tap the recommended amount to copy it into the **Bolus** field, or type your own amount into the **Bolus** field. Nothing is delivered until you tap the button at the bottom and confirm with Face ID, Touch ID or your passcode.

#### Remind Me to Eat

If you have turned on [Enable Meal-Time Reminder Option](../../configuration/settings/features/bolus-calculator.md#meal-time-reminder), a **Remind Me to Eat** row is shown below the Bolus field. It lets you set a lead time between bolusing and eating, and alerts you when that time is over.

1. Tick the **Remind Me to Eat** box. It is unticked every time the bolus calculator opens.
2. Choose the lead time. Tap one of your preset buttons, or use the wheel to pick any value from 1 to 60 minutes. Ticking the box selects your first preset.
3. Tap the button at the bottom of the screen as usual.

What happens next:

- **With a bolus from the pump:** the countdown starts once the bolus has been enacted successfully. If the bolus fails, no reminder is started.
- **With External Insulin:** the countdown starts when the insulin is logged.
- **Without a bolus:** the countdown starts right away. If you have not entered a meal either, the button reads **Start Meal-Time Reminder** and only the timer is started.
- While the countdown runs, the main screen shows a **Meal-Time Reminder** banner with the remaining time and a stop button. Tap the stop button to cancel the reminder.
- If you logged a meal, the lead time is added to the start of the meal note, for example "Meal-time reminder: 15 min". This is visible in History and in Nightscout. The note is added even if the bolus then fails.
- Starting a new reminder replaces one that is already running.

How you are alerted:

- **iOS 26 and newer:** Trio uses the iOS alarm system (AlarmKit). iOS asks for permission to set alarms the first time you tick the box. A countdown is shown by iOS on the Lock Screen and in the Dynamic Island, and a "Time to eat" alarm sounds at the end. If the permission is denied, Trio falls back to the method below.
- **Older iOS versions:** Trio shows a "Meal-Time Reminder" alert in the app if it is open, or sends a time-sensitive notification if it is not, for example "Time to eat! You bolused 4 U for 45 g of carbs."

!!! warning "Limits of the reminder"
    - The reminder is a timer. It does not look at your glucose. Check your glucose and trend before you rely on a lead time, and treat a low according to your care team's advice instead of waiting for the reminder.
    - Because you set the reminder on purpose, it still alerts you while [Snooze All Alarms](../../configuration/settings/notifications/trio-notifications.md#snooze-all-alarms) is active.
    - On older iOS versions, the reminder cannot reach you if notifications for Trio are turned off.
    - On iOS 26 and newer, swiping the iOS countdown away only hides it. The alarm still sounds. Use the stop button on the Trio main screen to cancel it.
    - If Trio is force-closed before the bolus has been enacted, the reminder is not started.
    - The lead time can be at most 60 minutes.

#### External Insulin

If you check the "External Insulin" box, the bolus will be added to your IOB, but it will not be delivered by Trio. Use this for insulin taken another way, for example with a pen or syringe.

An external insulin entry can be at most three times your [Max Bolus](../../configuration/settings/therapy/units-limits.md#max-bolus) setting.

### Enact Button

This button will show one of the following messages:

- **Continue Without Treatment**: This means no COB or IOB will be added
- **Start Meal-Time Reminder**: Nothing is logged, but a [meal-time reminder](#remind-me-to-eat) is started
- **Log Carbs**: Carbs will be logged, but no insulin will be delivered
- **Log FPU**: FPUs will be logged, but no insulin will be delivered
- **Log Meal**: Both carbs and FPUs will be logged, but no insulin will be delivered
- **Enact Bolus**: Insulin will be delivered, nothing else is logged
- **Log Meal/FPU/Carbs and Enact Bolus**: Carbs and/or FPUs will be logged and insulin will be delivered
- **Log External Insulin**: Insulin will be added to IOB, but it will **not** be delivered
- **Log Meal/FPU/Carbs and External Insulin**: Carbs and/or FPUs will be logged and insulin will be added to IOB, but it will **not** be delivered

While a bolus from this screen is being delivered, the button is replaced by a progress bar with a cancel button.

### Limits and Warnings

The button turns red and cannot be tapped when an entry is above one of your limits. It then shows which limit was exceeded:

- **Max Bolus of … U Exceeded**: the bolus is above your Max Bolus setting
- **Max External Bolus of … U Exceeded**: the external insulin amount is above three times your Max Bolus setting
- **Max Carbs / Max Fat / Max Protein of … g Exceeded**: the entry is above the matching [meal limit](../../configuration/settings/features/meal-settings.md#limits-per-entry)

The **Recommendation** is also limited. The reason is shown above the Recommended Bolus in the calculation details:

| Message | What it means |
| --- | --- |
| Last loop was > 15 m ago. | Trio has not completed a loop cycle for more than 15 minutes. The recommendation is 0 U because the data may be out of date. |
| Glucose is very low. | Your current glucose is below 54 mg/dL (3.0 mmol/L). The recommendation is 0 U. |
| Glucose forecast is very low. | The lowest forecasted glucose is below 54 mg/dL (3.0 mmol/L). The recommendation is 0 U. |
| Max Bolus = … U | The calculation was above your Max Bolus, so the recommendation is limited to Max Bolus. |
| Limited by Max IOB. | Delivering the calculated amount would take your IOB above your [Max IOB](../../configuration/settings/therapy/units-limits.md#max-iob) setting. The recommendation is limited to Max IOB minus your current IOB. |
| Current IOB (… U) > Max IOB (… U) | Your IOB is already above Max IOB. The recommendation is 0 U. |

A recommendation is never negative. If the calculation is below zero, the recommendation is 0 U.

When you have typed a bolus and your glucose or forecast is very low, "Glucose is very low." or "Glucose forecast is very low." is also shown above the button. If [Very Low Glucose Warning](../../configuration/settings/features/bolus-calculator.md#very-low-glucose-warning) is on, you must then confirm with **Ignore Warning and Enact Bolus** before the bolus is delivered.

!!! warning
    You can still type and deliver a bolus when the recommendation is 0 U. Trio warns you, but it does not stop you. Take these warnings seriously.

If the screen shows "Error while processing Treatment" after you tap the button, read the message. For example "Glucose data is stale" means Trio could not update its forecast because there is no recent glucose reading. Check the History screen to see what was logged or delivered before you try again.

## Meal Presets

If [Display Meal Presets](../../configuration/settings/features/bolus-calculator.md#display-meal-presets) is on, a **Presets** button is shown at the top right of the bolus calculator. It opens the **Meal Presets** screen.

- Tap **New Preset** to save a dish with its name and carbs. Fat and protein can be saved too.
- Choose a saved dish from the **Saved Food** picker to add it to the summary. Use the plus and minus buttons to add or remove servings. You can combine several dishes.
- Tap **Add to Treatments** to copy the totals into the bolus calculator. Nothing is logged until you tap the button in the bolus calculator.
- Tap **Delete Preset** to remove the selected dish from your saved presets.

## Quick-Pick Treatments

Quick-Pick Treatments is an optional shortcut for amounts you enter often. It is off by default. Turn it on in **Settings > Features > Treatments > Quick-Pick Treatments** with **Enable Quick-Pick Treatments**.

When it is on, press and hold the <span style="color: #7d8cf2;">:fontawesome-solid-circle-plus:</span> button on the main screen to open the **Quick-Pick Treatments** sheet.

- Trio suggests up to three bolus amounts and, if you have carb history, up to three carb amounts.
- The suggestions come from your own manual boluses and carb entries of the past 90 days. Entries from a similar time of day count more, weekdays and weekends are treated separately, and older entries count less.
- Tap a bolus amount, a carb amount, or both. Then slide the slider to confirm. Face ID or Touch ID is always required before a bolus is enacted.
- Amounts above your current Max Bolus or Max Carbs settings are not suggested.

!!! warning "Quick-Pick is not a calculator"
    Quick-Pick suggestions are your most used amounts. They are **not** calculated from your current glucose, IOB, COB or forecast, and none of the bolus calculator warnings described above are shown. Use the normal bolus calculator when you want a recommendation. If the carbs are logged but the bolus fails, or the other way around, Trio tells you which part was not saved.

## Editing or Deleting an Entry

Carb, fat and protein entries can be edited or deleted afterwards in the **Meals** tab of the [History screen](../interface.md#action-buttons). When you save an edited meal, Trio replaces the old entry, recreates its FPU entries and updates COB. Boluses cannot be edited. An incorrect bolus or external insulin entry can be deleted in the **Treatments** tab of the History screen.

!!! warning
    Only delete an insulin entry if the insulin was really not delivered. Deleting insulin that was delivered makes Trio believe you have less insulin on board than you do.

## How Does the Bolus Calculator Determine Dosage?

There are multiple calculations that are used to determine the bolus recommendation in Trio. Tap the "i" icon next to **Recommendation** to open **Bolus Calculator Details**, which shows each step with your current numbers.

The ISF, carb ratio (CR), target, IOB and COB used in the calculation come from Trio's most recent loop cycle. This means they already include adjustments such as Dynamic ISF, autosens, an active override or a temp target. If there is no loop result from the last 30 minutes, Trio uses the scheduled values from your therapy settings instead, with IOB and COB taken as zero.

A positive calculation will be shown in green and a negative calculation will be shown in red.

![Bolus Calculation Steps](../img/bolus-calculation.png){width="500"}
{align="center"}

### Glucose Calculation

The bolus calculator in Trio starts with your basic dosage needed to address your current glucose reading. If your glucose is below your target, it will be a negative number. If your glucose is above your target, it will be a positive number.

Let's walk through Bill's current bolus calculation, starting with the first step, **Glucose Calculation**.  

??? question "**Glucose Above Target**: Bill's current glucose reading is 122 mg/dL. His target glucose is 83 mg/dL. Trio is currently using a calculated ISF of 59 mg/dL/U. How much insulin does Bill need to reach his target glucose?"
    
    ??? info "Here is the formula you will need:"
    
        $$
        \frac{(Current\ Glucose - Target\ Glucose)}{\mathit{IS}\mathit{F}}
        $$
        
    ??? note "Calculate Bill's Glucose Calculation:"
    
        $$
        \frac{(122-83)}{59} =
        $$
        
        $$
        \frac{39}{59} =
        $$
        
        $$
        0.66\ units
        $$
    
    ??? success "Answer"
        Bill needs **0.66 units** to reach his glucose target without accounting for any other factors.
    
    
??? question "**Glucose Below Target**: Bill's current glucose reading is 70 mg/dL. His target glucose is 83 mg/dL. Trio is currently using a calculated ISF of 90 mg/dL/U. How much insulin does Bill need to reach his target glucose?"
    
    ??? info "Here is the formula you will need:"
    
        $$
        \frac{(Current\ Glucose - Target\ Glucose)}{\mathit{IS}\mathit{F}}
        $$
        
    ??? note "Calculate Bill's Glucose Calculation:"
    
        $$
        \frac{(70-83)}{90} =
        $$
        
        $$
        \frac{-13}{90} =
        $$
        
        $$
        -0.14\ units
        $$
    
    ??? success "Answer"
        Because Bill was below target, the bolus calculator estimates he has the equivalent of 0.14 units already present based on his current ISF. Therefore, Trio will **subtract 0.14 units** from his insulin needed in the bolus calculator.
    
Trio takes many additional factors into account. Next, it will adjust for the amount of insulin already in his system.
        
### Insulin on Board Adjustment

The next step in the bolus calculation is the adjustment for current insulin on board (IOB). To prevent the calculator from giving you insulin already given, it subtracts your current IOB.  

This will also replace any missing insulin that may have occurred after basal reduction or suspension. If you are trending low before a meal, this will add any negative IOB to return you to baseline basal in preparation for addressing your insulin needed for the incoming carbs.

Let's look at how Trio addresses both positive and negative IOB:

??? question "**Postive IOB**: Bill currently has 1.0 units of insulin on board (IOB) from previous SMBs, manual boluses, and/or increased temp basal rates. How will the bolus calculator adjust for this IOB?"

    ??? info "Here is the formula you will need:"
    
        $$
        -(\mathit{IO}\mathit{B})
        $$
    
    ??? note "Calculate Bill's Insulin on Board Adjustment:"
    
        $$
        -(1.0) =
        $$
        
        $$
        -1.0\ units
        $$
        
    ??? success "Answer"
        The bolus calculator will **subtract 1.0 units** from the bolus recommendation.
        
??? question "**Negative IOB**: Bill currently has -1.0 units of insulin on board (IOB) from previous reduced or suspended basal rates. How will the bolus calculator adjust for this IOB?"

    ??? info "Here is the formula you will need:"
    
        $$
        -(\mathit{IO}\mathit{B})
        $$
    
    ??? note "Calculate Bill's Insulin on Board Adjustment:"
    
        $$
        -(-1.0) =
        $$
        
        $$
        +1.0\ units
        $$
        
    ??? success "Answer"
        The bolus calculator will **add 1.0 units** from the bolus recommendation.
        
There are still more factors for Trio to take into account, so we aren't done yet! Next, let's see how your current COB and the new carbs entered will influence the bolus recommendation.

### Carbs on Board Adjustment

!!! note "Max COB"
    The total of COB plus the carbs you entered is limited to your [Max COB](../../configuration/settings/therapy/units-limits.md#max-cob) setting for this calculation. If the total is higher, the details show a second line starting with "Max COB" and only that amount is used.

The previous step took into account the insulin you already have in your system. This next step will add the insulin needed for both the carbs already on board and the new carbs you just entered, which serves to negate any IOB that was due to previous meals (COB).

Let's look at how Trio addresses times when there are carbs on board and times when there are no carbs on board:

??? question "**Without COB**: Bill currently has no carbs on board (COB), but he is entering 50g into the bolus calculator. His current carb ratio (CR) is 10 g/U. How much insulin does he need to counter both the existing and new carbs in his system?"
    
    ??? info "Here is the formula you will need:"
    
        $$
        \frac{(\mathit{CO}\mathit{B} + Carbs\ Entered)}{\mathit{C}\mathit{R}}
        $$
        
    ??? note "Calculate Bill's Glucose Calculation:"
    
        $$
        \frac{(0+50)}{10} =
        $$
        
        $$
        \frac{50}{10} =
        $$
        
        $$
        5.00\ units
        $$
    
    ??? success "Answer"
        Based on his current core settings, Bill needs **5.00 units** to counter the carbs he's entered.

??? question "**With COB**: Bill currently has 20g carbs on board (COB), but he is entering 50g into the bolus calculator. His current carb ratio (CR) is 10 g/U. How much insulin does he need to counter both the existing and new carbs in his system?"
    
    ??? info "Here is the formula you will need:"
    
        $$
        \frac{(\mathit{CO}\mathit{B} + Carbs\ Entered)}{\mathit{C}\mathit{R}}
        $$
        
    ??? note "Calculate Bill's Glucose Calculation:"
    
        $$
        \frac{(20+50)}{10} =
        $$
        
        $$
        \frac{70}{10} =
        $$
        
        $$
        7.00\ units
        $$
    
    ??? success "Answer"
        Based on his current core settings, Bill needs **7.00 units** to counter the carbs he's entered and his current COB.

We aren't done yet! Aren't you glad Trio is doing all of this for you and you only need to follow along to understand the reasoning behind it? Next, it will look at how our glucose is trending to ensure it's not over or under treating you.

### Glucose Trend Adjustment

Your glucose trend (Delta) takes into account how much your glucose readings have changed over roughly the last 15 minutes. The app labels this step "Glucose Trend (15 min)". Trio takes the newest reading minus the oldest reading from the last 20 minutes, which is normally a 15 minute difference with a CGM that reports every 5 minutes. If there are fewer than two readings in that time, the Delta is zero. If you are experiencing a steep rise or steep fall, this helps Trio counter that activity and prevent an over- or under-dose.

Let's look at how Trio accounts for an increasing trend and a decreasing trend in glucose:

??? question "**Increasing Trend**: Bill's last 3 glucose readings were steadily increasing for a combined change of +29 mg/dL. His current ISF is 59 mg/dL/U How will Trio treat this trend in glucose?"
    
    ??? info "Here is the formula you will need:"
    
        $$
        \frac{Delta}{\mathit{IS}\mathit{F}}
        $$
        
    ??? note "Calculate Bill's Glucose Trend Calculation:"
    
        $$
        \frac{29}{59} =
        $$
        
        $$
        0.49\ units
        $$
    
    ??? success "Answer"
        Based on his current ISF, Bill needs **0.49 units** to counter the current trend in his glucose readings.

??? question "**Decreasing Trend**: Bill's last 3 glucose readings were steadily decreasing for a combined change of -15 mg/dL. His current ISF is 100 mg/dL/U How will Trio treat this trend in glucose?"
    
    ??? info "Here is the formula you will need:"
    
        $$
        \frac{Delta}{\mathit{IS}\mathit{F}}
        $$
        
    ??? note "Calculate Bill's Glucose Trend Calculation:"
    
        $$
        \frac{-15}{100} =
        $$
        
        $$
        -0.15\ units
        $$
    
    ??? success "Answer"
        Based on his current ISF, Trio will **subtract 0.15 units** to counter the current trend in his glucose readings.

Next, Trio combines all of the dosage components that it has calculated into one full bolus recommendation.

### Full Bolus Calculation

Trio starts your bolus recommendation at the full bolus amount, then adjusts it in the next step. Before it can adjust, it needs to know what the full bolus needed is. To do this, it takes all the previous calculations and combines them.

Let's look at the combination used in the image to see what the full bolus recommendation is:

??? question "In the [image](#how-does-the-bolus-calculator-determine-dosage) above, you can find the steps of each calculation. Let's combine them to see what Bill's full bolus calculation will be."
    
    ??? info "Here is the formula you will need:"
    
        $$
        \mathit{Glucose\ Calc} + \mathit{IO}\mathit{B\ Calc} + \mathit{CO}\mathit{B\ Calc} + \mathit{Delta\ Calc}
        $$
        
    ??? note "Calculate Bill's Full Bolus Calculation:"
    
        $$
        0.66 + (-1.00) + 5.00 + 0.00 =
        $$
        
        $$
        0.66 - 1.00 + 5.00 + 0.00 =
        $$
        
        $$
        4.66\ units
        $$
    
    ??? success "Answer"
        Based on all the important factors that make up his bolus calculation, Trio determines Bill needs 4.66 units for this bolus.

Now that Trio has the full bolus determined, Trio reduces this based on the settings you've put in place.

### Limiting Factors Adjustment

Trio will reduce your bolus amount by the [Recommended Bolus Percentage](../../configuration/settings/features/bolus-calculator.md#recommended-bolus-percentage) you've set. The default is 80%. This step is shown as "Applied Factors" in the app.

- The percentage is only applied when the full bolus is above zero.
- If you selected **Reduced Bolus**, the result is also multiplied by your [Reduced Bolus Percentage](../../configuration/settings/features/bolus-calculator.md#reduced-bolus-percentage).
- If you selected **Super Bolus**, your current scheduled basal rate multiplied by your [Super Bolus Percentage](../../configuration/settings/features/bolus-calculator.md#super-bolus-percentage) is added after the percentage has been applied.

Let's look at how Trio will adjust Bill's bolus with a setting of 50%:

??? question "Bill has his Recommended Bolus Percentage set to 50%. In the previous step, we calculated he needed 4.66 units. How will Trio adjust his bolus recommendation based on this setting?"
    
    ??? info "Here is the formula you will need:"
    
        $$
        Full\ Bolus \times Recommended\ Bolus\ Percentage
        $$
        
    ??? note "Calculate Bill's Limiting Factors Adjustment:"
    
        $$
        4.66 \times 50\% =
        $$
        
        $$
        2.33\ units
        $$
    
    ??? success "Answer"
        Trio determines Bill needs 2.33 units for this bolus.

But, wait! Trio can't administer 2.33 units because he's using an Omnipod pump. Trio addresses this in the final step.

### Final Bolus Calculation

Now that Trio has the final recommended bolus determined, it must ensure it provides the pump with a bolus command that it can execute. Meaning, a bolus amount that the pump can give.

Before rounding, Trio applies the safety limits described in [Limits and Warnings](#limits-and-warnings): the recommendation cannot be negative, cannot be above Max Bolus, and cannot take your IOB above Max IOB.

The rounding itself is simple. Trio rounds the amount **down** to the nearest amount your pump can deliver. When this happens, the details show "Rounded for pump" under Recommended Bolus.

??? question "Trio has determined Bill needs 2.33 units. Bill is using an Omnipod pump, so boluses can only be delivered in increments of 0.05 units. How will Trio adjust Bill's final bolus recommendation?"
    
    
    ??? success "Answer"
        Bill's pump cannot deliver 2.33 units, so the recommendation is **rounded down to 2.30 units**.

Congratulations! You've completed the full bolus calculation. We realize this is an extensive and lengthy process, so we encourage you to ensure your [core settings](../../configuration/settings/therapy/index.md) are tested and accurate for the Trio algorithm and your [algorithm settings](../../configuration/settings/algorithm/index.md) are set appropriately so that you do not need to constantly second guess these determinations.

!!! tip
    - While it is **always** wise to use your best judgement rather than trusting the bolus recommendation blindly, accurate settings will prevent the need for you to manually intervene and override the bolus recommendation.
    - If your glucose updates in the middle of your meal entry, Trio will update your calculation in real time.
    - When the algorithm's latest loop cycle calculated that more insulin is needed, the details also show a line "Trio would give" next to your current dosing mode (for example Closed Loop or Open Loop). The amount is the algorithm's own insulin requirement multiplied by your Recommended Bolus Percentage and limited to Max Bolus. It is shown for information only and can differ from the Recommended Bolus.
