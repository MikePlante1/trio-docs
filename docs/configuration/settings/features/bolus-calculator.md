# Bolus Calculator

<!-- TODO: Add a screenshot of the bolus calculator screen -->

These settings are found in **Settings > Features > Treatments > Bolus Calculator**. They change what the bolus calculator (the Treatments screen) shows and how it works out its recommendation. See [how the bolus calculator is used](../../../usage/features/bolus-calculator.md) for a walkthrough of the screen itself.

!!! warning "Not medical advice"
    The bolus calculator gives a recommendation. You decide what to deliver. The settings on this page change the size of that recommendation, so discuss changes with your care team if you are unsure.

## Display Meal Presets
**Default:** _ON_  

Enabling this feature allows you to create and save preset meals. When it is on, a **Presets** button is shown at the top right of the bolus calculator. See [Meal Presets](../../../usage/features/bolus-calculator.md#meal-presets).

- - -

## Recommended Bolus Percentage
**Default:** _80%_  
**Setting Limits:** _5%-150%, in steps of 5%_  

Recommended Bolus Percentage is a safety feature built into Trio. Trio first calculates the insulin required for your meal. That dosage is then multiplied by your Recommended Bolus Percentage. The adjusted dosage is shown in the bolus calculator as your `Recommendation`.

The percentage is only applied when the full calculation is above zero. Other limits, such as Max Bolus and Max IOB, are applied afterwards. See [Limits and Warnings](../../../usage/features/bolus-calculator.md#limits-and-warnings).

$$
Bolus\ Required \times \frac{Recommended\ Bolus\ Percentage}{100}
$$

Because Trio utilizes SMBs and UAMs to help you reach your target glucose and other AID systems do not bolus for COB the same way, this is initially set below the full calculated amount at 80%. 

!!! tip
    - When SMBs and UAMs are enabled, you may find your current CR results in lows and needs to be increased before you increase this setting
    - **_New Trio Users_:** It is not advised to set this to 100% until you have verified that your core settings (basal rates, ISF, and CR) do not need adjusting

- - -

## Reduced Bolus and Super Bolus Options

<!-- TODO: Add a screenshot of the Reduced Bolus and Super Bolus Option in the bolus calculator -->

!!! warning
    Do not enable these features until you have verified and optimized your carb ratio (CR) setting

### Enable Reduced Bolus Option
**Default:** _OFF_  

Enabling this setting adds a "Reduced Bolus" option to the bolus calculator. Once this feature is enabled, a [Reduced Bolus Percentage](#reduced-bolus-percentage) setting will appear for you to select. The default for this setting is 70%.

### Reduced Bolus Percentage
**Default:** _70%_  
**Setting Limits:** _5%-100%, in steps of 5%_  

When entering a meal into the bolus calculator, select the Reduced Bolus option to reduce the recommendation further. Reduced Bolus and Super Bolus cannot be selected at the same time. This calculation is used in conjunction with your Recommended Bolus Percentage using the formula below:

$$
Bolus\ Required \times \frac{Recommended\ Bolus\ Percentage}{100} \times \frac{Reduced\ Bolus\ Percentage}{100}
$$

This setting is useful for meals that require less insulin up front and more later, like pizza.

??? question "Bill has a Recommended Bolus Percentage of 80% and sets his Reduced Bolus Percentage to 50%. Trio has calculated that his insulin required for this meal is 1.5 U. What will his insulin dose be when he uses the Reduced Bolus Option in the bolus calculator?"

    ??? info "Here is the formula:"
    
        $$
        Bolus\ Required \times \frac{Recommended\ Bolus\ Percentage}{100} \times \frac{Reduced\ Bolus\ Percentage}{100}
        $$
    
    ??? note "Enter Bill's numbers to calculate the actual percentage used:"
    
        $$
        1.5 \times \frac{80}{100} \times \frac{50}{100} =
        $$
        
        $$
        1.5 \times 0.8 \times 0.5 =
        $$
        
        $$
        1.5 \times 0.4 =
        $$

        $$
        0.6\ units
        $$
        
    ??? success "Answer"
        Bill will receive a reduced bolus recommendation of 0.6 units, or **40%** of the full bolus calculation.

- - -

### Enable Super Bolus Option
**Default:** _OFF_  

Enabling this setting adds a "Super Bolus" Option to the bolus calculator. Once this feature is enabled, a [Super Bolus Percentage](#super-bolus-percentage) setting will appear for you to set.

This option adds the set percentage of one hour of your current scheduled basal rate to the recommended bolus in the bolus calculator. With a Super Bolus Percentage of 100%, an amount equal to one hour of your current basal rate is added.

!!! warning
    A Super Bolus adds insulin on top of the calculated bolus. Trio does **not** set a zero temp basal because you selected this option. The loop simply continues and adjusts your basal as usual based on the higher insulin on board.

### Super Bolus Percentage
**Default:** _100%_  
**Setting Limits:** _5%-200%, in steps of 5%_  

When entering a meal into the bolus calculator, select the Super Bolus option to add this extra amount to the recommendation. The basal rate used is the scheduled basal rate for the current time of day from your therapy settings. This calculation is used in conjunction with your Recommended Bolus Percentage and current basal rate using the formula below:

$$
(Bolus\ Required \times \frac{Recommended\ Bolus\ Percentage}{100}) + (Current\ Basal\ Rate \times \frac{Super\ Bolus\ Percentage}{100})
$$

This setting is useful for meals that require more insulin up front, for example, Cinnamon Toast Crunch or candy.

??? question "Bill has a Recommended Bolus Percentage of 80% and sets his Super Bolus Percentage to 200%. His current basal rate is 0.8 U/hr. Trio has calculated that his insulin required for this meal is 1.5 U. What will his insulin dose be when he uses the Super Bolus Option in the bolus calculator?"

    ??? info "Here is the formula:"
    
        $$
        (Bolus\ Required \times \frac{Recommended\ Bolus\ Percentage}{100}) + (Current\ Basal\ Rate \times \frac{Super\ Bolus\ Percentage}{100})
        $$
    
    ??? note "Enter Bill's numbers to calculate the insulin dose:"
    
        $$
        (1.5 \times \frac{80}{100}) + (0.8 \times \frac{200}{100}) =
        $$
        
        $$
        (1.5 \times 0.8) + (0.8 \times 2) =
        $$
        
        $$
        1.2 + 1.6 =
        $$

        $$
        2.8\ units
        $$
        
    ??? success "Answer"
        Bill will receive a super bolus recommendation of 2.8 units.

- - -

## Very Low Glucose Warning
**Default:** _OFF_

This setting triggers a confirmation dialog if you attempt to bolus when glucose is <54 mg/dL (3 mmol/L). It is also triggered when the lowest forecasted glucose (minPredBG) is <54 mg/dL (3 mmol/L). To deliver the bolus anyway you must tap **Ignore Warning and Enact Bolus**.

Whether this setting is on or off:

- The bolus calculator shows "Glucose is very low." or "Glucose forecast is very low." above the button when you have entered a bolus in these situations.
- The **Recommendation** is 0 U in these situations.

The confirmation is not shown for [External Insulin](../../../usage/features/bolus-calculator.md#external-insulin) entries.

!!! note
    The forecast used for this warning does not include carbs or insulin that have been logged but are not yet effective.
    
- - -

## Meal-Time Reminder

### Enable Meal-Time Reminder Option
**Default:** _OFF_

Enabling this option adds a **Remind Me to Eat** row to the bolus calculator. With it you can set a lead time between bolusing and eating (a "pre-bolus" time) for a meal. Trio then starts a countdown and alerts you when it is time to eat.

The reminder is off for every new meal. You switch it on in the bolus calculator each time you want it. See [Remind Me to Eat](../../../usage/features/bolus-calculator.md#remind-me-to-eat) for how it works and its limits.

### Presets
**Default:** _15 min and 30 min_  
**Setting Limits:** _1-60 min per preset, up to 3 presets_

When the option above is enabled, a list of presets appears. These are the quick buttons for the lead time shown in the bolus calculator.

- Tap a preset to change its number of minutes.
- Tap **Add Preset** to add another one. You can have up to three.
- Swipe left on a preset to delete it. At least one preset always remains.

Presets are sorted and duplicates are removed when they are saved.

!!! warning
    How long to wait between a bolus and a meal is individual and depends on your glucose level and trend at the time. Trio does not choose the lead time for you. Discuss pre-bolus timing with your care team.

- - -
