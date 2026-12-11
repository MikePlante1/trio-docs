# Meal Settings

## Limits per Entry

These limits apply to each single entry you make in the bolus calculator (the Treatments screen). If you type a value above a limit, the button at the bottom of the bolus calculator turns red, shows a message such as "Max Carbs of 250 g Exceeded", and cannot be tapped until you lower the value.

### Max Carbs
**Default:** _250 g_  
**Setting Limits:** _0-300 g, in steps of 5 g_  

The maximum value of carbs in grams allowed per meal entry in the bolus calculator.  

### Max Fat
**Default:** _250 g_  
**Setting Limits:** _0-300 g, in steps of 5 g_  

The maximum value of fat in grams allowed per meal entry in the bolus calculator.  

!!! tip
    This will only be visible if [Enable Fat and Protein Entries](#enable-fat-and-protein-entries) is turned on.

### Max Protein
**Default:** _250 g_  
**Setting Limits:** _0-300 g, in steps of 5 g_  

The maximum value of protein in grams allowed per meal entry in the bolus calculator.  

!!! tip
    This will only be visible if [Enable Fat and Protein Entries](#enable-fat-and-protein-entries) is turned on.

- - -

## Max Meal Absorption Time
**Default:** _6 hours_  
**Setting Limits:** _4-10 hours_  

Carb entries will be fully decayed by the number of hours specified as Max Meal Absorption Time. Meals that are high in fat and/or protein can have long lasting effects on BG levels. To allow such late meal effects to be considered by the carb decay model, a longer Max Meal Absorption Time than the default 6 hours can be set.  

If carb entries decay too slowly, it is possible to set a lower than default setting. But this should typically be adressed by tuning ISF and CR settings instead, which in combination determines the rate of carb decay.  

!!! tip "Gastroparesis"
    If you have gastroparesis, increasing this setting may help keep carbs around for delayed digestion. Please also adjust [Recommended Bolus Percentage](bolus-calculator.md#recommended-bolus-percentage) to a lower percent to avoid lows due to delayed digestion.

- - -

## Enable Fat and Protein Entries
**Default:** _OFF_  

Enabling this setting allows you to log fat and protein, which are then converted into future carb equivalents (FPUs) using the Warsaw Method.

### Warsaw Method

The Warsaw Method helps account for the delayed glucose spikes caused by fat and protein in meals. It uses Fat-Protein Units (FPU) to calculate the carb effect from fat and protein. The system spreads insulin delivery over several hours to mimic natural insulin release, helping to manage post-meal glucose spikes.

For more information, click to see the [Omnicalculator](https://www.omnicalculator.com/health/warsaw-method#what-is-warsaw-method-and-how-does-it-work).


<center><big>**Fat Conversion**</big></center>

$$
F = fat(g) \times 90\%
$$

<center><big>**Protein conversion**</big></center>

$$
P = protein(g) \times 40\%
$$

<center><big>**FPU Conversion**</big></center>

$$
F + P = FPU(g)
$$

<center>or</center>

$$
(fat(g) \times 90\%) + (protein(g) \times 40\%) = FPU(g)
$$

You can personalize the conversion calculation by adjusting the following settings that will appear when this option is enabled:

- [Fat and Protein Delay](#fat-and-protein-delay)
- [Spread Interval](#spread-interval)
- [Fat and Protein Percentage](#fat-and-protein-percentage)

When this setting is on, **Fat** and **Protein** fields appear next to the Carbs field in the bolus calculator, and the [Max Fat](#max-fat) and [Max Protein](#max-protein) limits appear on this screen.

!!! warning "FPUs are treated as carbs"
    The carb equivalents created from fat and protein are future carb entries. Trio counts them as carbs when they become due, so they can lead to more insulin being delivered in the hours after the meal. Test this feature carefully, and talk to your care team if you are unsure whether it suits you. This page is not medical advice.

- - -

## Fat and Protein Delay
**Default:** _60 min_  
**Setting Limits:** _15-120 min, in steps of 5 min_  

This setting defines the time between when you log fat & protein and when the system starts delivering insulin for the Fat-Protein Unit Carb Equivalents (FPUs).

This delay accounts for the slower absorption of fat and protein, as calculated by the Warsaw Method, ensuring insulin delivery is properly timed to manage glucose spikes caused by high-fat, high-protein meals.  

***Increasing*** this setting results in FPU entries that begin later.

***Decreasing*** this setting results in FPU entries that begin earlier.

- - -

## Spread Interval
**Default:** _30 min_  
**Setting Limits:** _30-60 min, in steps of 5 min_  

This determines how many minutes will be between individual Fat-Protein Unit Carb Equivalent (FPU) entries from a single Fat and/or Protein bolus calculator entry.

The number and size of the FPU entries do not depend on this setting. It only changes how far apart they are placed.

***Increasing*** this setting spreads the FPU entries over a longer time.

***Decreasing*** this setting places the FPU entries closer together.

- - -

## Fat and Protein Percentage
**Default:** _50%_  
**Setting Limits:** _10-120%, in steps of 5%_  

This setting changes how much effect the fat and protein entry has on the FPU calculations.  

At the default setting of 50%, this reduces the converted amount by half.  

Use the grid below to see how adjusting this percentage changes the fat and protein conversion rates:

<div class="grid" markdown>

=== "10%"
    <center><big>**Minimum Adjustment**</big>  
    This is the smallest allowed FPU conversion in Trio</center>
    
    $$
    (F \times 10\%) + (P \times 10\%) =
    $$
    
    $$
    (fat(g) \times 90\% \times 10\%) + (protein(g) \times 40\% \times 10\%) =
    $$
    
    <center>***10% Adjusted FPU Calculation:***</center>
    
    $$
    (fat(g) \times 9\%) + (protein(g) \times 4\%) = FPU(g)
    $$

=== "30%"
    <center><big>**Reduced Adjustment**</big></center>
    
    $$
    (F \times 30\%) + (P \times 30\%) =
    $$
    
    $$
    (fat(g) \times 90\% \times 30\%) + (protein(g) \times 40\% \times 30\%) =
    $$
    
    <center>***30% Adjusted FPU Calculation:***</center>
    
    $$
    (fat(g) \times 27\%) + (protein(g) \times 12\%) = FPU(g)
    $$

=== "50%"
    <center><big>**Default**</big></center>
    
    $$
    (F \times 50\%) + (P \times 50\%) =
    $$
    
    $$
    (fat(g) \times 90\% \times 50\%) + (protein(g) \times 40\% \times 50\%) =
    $$
    
    <center>***50% Adjusted FPU Calculation:***</center>
    
    $$
    (fat(g) \times 45\%) + (protein(g) \times 20\%) = FPU(g)
    $$

=== "80%"
    <center><big>**Increased Adjustment**</big></center>
    
    $$
    (F \times 80\%) + (P \times 80\%) =
    $$
    
    $$
    (fat(g) \times 90\% \times 80\%) + (protein(g) \times 40\% \times 80\%) =
    $$
    
    <center>***80% Adjusted FPU Calculation:***</center>
    
    $$
    (fat(g) \times 72\%) + (protein(g) \times 32\%) = FPU(g)
    $$

=== "100%"
    <center><big>**Full Warsaw Dosage**</big>  
    Use _100%_ Fat and Protein Percentage to use the full Warsaw formula conversion</center>
    
    $$
    (F \times 100\%) + (P \times 100\%) =
    $$
    
    $$
    (fat(g) \times 90\% \times 100\%) + (protein(g) \times 40\% \times 100\%) =
    $$
    
    <center>***100% Adjusted FPU Calculation:***</center>
    
    $$
    (fat(g) \times 90\%) + (protein(g) \times 40\%) = FPU(g)
    $$
    
=== "120%"
    <center><big>**Maximum Adjustment**  
    This is the highest allowed FPU conversion in Trio</big></center>
    
    $$
    (F \times 120\%) + (P \times 120\%) =
    $$
    
    $$
    (fat(g) \times 90\% \times 120\%) + (protein(g) \times 40\% \times 120\%) =
    $$
    
    <center>***120% Adjusted FPU Calculation:***</center>
    
    $$
    (fat(g) \times 108\%) + (protein(g) \times 48\%) = FPU(g)
    $$
    
</div>

!!! tip
    You may find your normal carb ratio needs to increase to a larger number (weaker) when you begin adding fat and protein entries. For this reason, it is best to start with a factor of 50% and adjust as you find the right balance between carb ratio and FPU conversion.

- - -

## How Fat and Protein Entry Settings Work Together

When you log fat and/or protein in the bolus calculator, Trio creates the carb equivalent (FPU) entries like this:

1. It converts fat and protein to carb equivalents with the formula above, including your [Fat and Protein Percentage](#fat-and-protein-percentage), and rounds the result **down** to a whole gram.
2. If the result is **less than 10 g**, no FPU entries are created. The fat and protein amounts are still saved with the meal.
3. The total is **capped at 99 g** per meal entry.
4. Trio uses as few entries as possible, **up to three**, so that no entry is larger than **33 g**. The total is split as evenly as possible between them. For example, up to 33 g gives one entry, 34-66 g gives two entries, and 67-99 g gives three entries.
5. The first entry is placed at the meal time plus your [Fat and Protein Delay](#fat-and-protein-delay). Each following entry is placed one [Spread Interval](#spread-interval) later.

With the default settings (delay 60 minutes, interval 30 minutes), a meal logged at 12:00 can create FPU entries at 13:00, 13:30 and 14:00.

??? question "Bill logs a meal with 60 g fat and 40 g protein at 12:00. His Fat and Protein Percentage is the default 50%. Which FPU entries does Trio create?"

    $$
    (60 \times 45\%) + (40 \times 20\%) = 27 + 8 = 35
    $$

    35 g is more than 33 g, so Trio splits it into two entries: **18 g at 13:00** and **17 g at 13:30**.

FPU entries are shown on the main chart and in the Meals tab of the History screen. If you edit or delete the meal in History, its FPU entries are updated or removed with it.

- - -
