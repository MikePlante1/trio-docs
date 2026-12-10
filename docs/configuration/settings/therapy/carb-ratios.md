# Carb Ratio (CR)

!!! tip "Highlights"
    
	 - CR can be transferred from your pump
	 - Adjust your CR by performing a test meal experiment

CR refers to the amount of carbohydrates one unit of insulin is able to neutralize.  

??? question "Bill has a CR of 10g/U. If Bill eats a meal containing 50g of carbs, how much insulin does Bill need for the entire meal?"

    ??? info "Here is the formula you will need:"
    
        $$
        \frac{grams\ of\ carb\ eaten}{C R}
        $$

    ??? note "Calculate Bill's Insulin Dose:"
    
        $$
        \frac{50}{10}=
        $$
        
        $$
        5\ units
        $$
        
    ??? success "Answer"
        Bill needs 5 units of insulin for his meal.

CR is not changed like basal rates or ISF. Your CR must be as accurate as possible for proper Trio function.

It is safe to transfer your CR from your pump settings. However, your settings may not be accurate if you are experiencing high peaks with meals or lows three hours afterward. If you have SMB/UAM on and are experiencing sharp drops, you may also need to optimize your ISF.

- - -

## Testing/Adjusting Your Carb Ratio (CR)

### Baseline Calculation

If your current carb ratio is close, but needs some testing and adjustment, skip to the [next section](#cr-testing).

If your current carb ratio is inaccurate or you are unsure where to even start, the adjustments in Trio are based on formulas developed by Walsh, et.al. and may help you find a starting point to then test or adjust your carb ratio.

!!! warning
    This calculation is to be used as a starting point for testing and is not considered definitive or exact.

<!-- TODO: Add description and formulas from Walsh-->
<!-- TODO: Add Bill Example Question to calculate -->

### CR Testing

<!-- TODO: Add description -->

### CR Adjustment

<!-- TODO: Update description -->
The standard way to adjust your CR is a test meal experiment, which can be done while not looping. Have a meal with a known amount of carbohydrates and bolus according to your current CR. Monitor your blood sugar at the three-hour mark; did you go high, low, or end up where you started prior to the meal? If you end up high, you can make your CR more aggressive by _DECREASING_ the value. If you were low, make your CR less aggressive by _INCREASING_ the value. You may also look to increase or decrease your adjustment factor if you have dynamic CR on.

- - -

## How To Enter Your Carb Ratios (CR) Into Trio

### Step 1

Go to **Settings > Therapy > Carb Ratios**.

![CR Profile Menu](img/carb_menu.png){ width="600px"  }
{align=center}

!!! info "Which profile am I editing?"
    This screen edits the **active** [Therapy Profile](therapy-profiles.md). If you have more than one profile, a banner at the top shows the profile's name and "Active". To edit the carb ratios of a profile that is not active, go to **Settings > Therapy > Therapy Profiles**, open the profile and tap **Edit** under Carb Ratios.

### Step 2

The screen shows a 24 hour chart of your schedule, followed by the list of **Entries**. Tap **Add** (the plus symbol at the top right of the Entries list) until you have the number of CRs you require. Then, tap an entry to open the pickers for its value and its start time.

![Add Edit CR](img/cr_profile.png){ width="300px"  }
{align=center}

### Step 3

Adjust the carb ratio (in g/U) with the picker on the left.

The picker offers 1 g/U to 50 g/U in steps of 0.1 g/U.

![Edit CR Rate](img/set_carb_ratio.png){ width="600px"  }
{align=center}

### Step 4

Adjust the start time with the picker on the right. Each entry applies from its start time until the next entry starts.

- The first entry always starts at midnight. Its time cannot be changed.
- Start times are on the hour or half hour.
- Two entries cannot start at the same time.
- A schedule can have at most 48 entries.

![Edit CR Time](img/set_carb_time.png){ width="600px"  }
{align=center}

### Step 5

Repeat Steps [2](#step-2), [3](#step-3), and [4](#step-4) until all CRs are set

### Delete a CR Entry

Should you need to delete an entry, just swipe left on the entry you need to remove. The last remaining entry cannot be deleted.

![Delete CR](img/5_delete_cr_profile.png){ width="300px"  }
{align=center}

### Step 6 **IMPORTANT**

Save your changes! Tap **Save** at the bottom of the screen. The button can only be tapped when there is a change to save. If you leave the screen without saving, your changes are lost.

![Save CR Changes](img/save_cr_profile.png){ width="300px"  }
{align=center}

### Step 7

Proceed to [Insulin Sensitivities](isf.md) or return to [New User Setup](../../new-user-setup.md)
