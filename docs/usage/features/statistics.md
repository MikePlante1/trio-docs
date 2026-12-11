# Statistics

Trio's Statistics feature provides comprehensive data analysis and visualization of your diabetes management metrics. View detailed glucose patterns, insulin usage, loop performance, and meal data across multiple time periods, and export them as a PDF report.

![Trio Statistics Screen](../img/statistics.png){width="300"}
{align="center"}

- - -

## Accessing Statistics

<div class="grid cards" markdown>

-   To view statistics:
    1. Open Trio
    2. Tap the statistics panel at the bottom of the home screen. You can also open the **History** tab and tap **Statistics** in the top left corner.
    3. Select a category tab (**Glucose**, **Insulin**, **Looping**, or **Meals**)
    4. Choose a **Chart Type** and a time period
    5. Tap **Close** in the top left corner when you are done
    
-   ![Access Trio Statistics](../img/access_statistics.png){width="400"}
    {align="center"}
    
</div>

The statistics panel on the home screen shows a short summary, for example your Time in Range for today. You choose what it shows with [Home Statistics Panel](../../configuration/settings/features/user-interface.md#home-statistics-panel) and which time span it covers with [Home Statistics Range](../../configuration/settings/features/user-interface.md#home-statistics-range). The Statistics screen opens on the same time span. If the panel is hidden or temporarily replaced by another message, use the **Statistics** button in the **History** tab.

!!! info "Statistics look back, they do not treat"
    Everything on the Statistics screen is a summary of data that Trio has already stored. Statistics do not change how Trio delivers insulin, and they are not a treatment recommendation. Trio documentation is not medical advice. Review your statistics with your care team before changing therapy settings.

- - -

## Data Types

The Statistics screen is organized into four main categories, each accessible via tabs at the top:

![Trio Statistics Categories](../img/statistics_categories.png){width="400"}
{align="center"}

- **Glucose** - CGM (continuous glucose monitor) metrics, Time in Range, glucose distribution and the Glycemia Risk Index
- **Insulin** - Total daily dose and bolus distribution
- **Looping** - Loop cycle and CGM reading counts
- **Meals** - Carbs, and fat and protein if you log them

Each category has a **Chart Type** menu and a row of time period buttons. Some chart types in the menus show **Coming soon.** They are placeholders for charts that are not available yet: **CGM Connection Trace** and **Trio Up-Time** (Looping) and **Meal to Hypo/Hyper** (Meals).

## Glucose Statistics

### Chart Types

The **Chart Type** menu offers five glucose charts:

- **Percentile**
- **Distribution**
- **Glycemia Risk Index**
- **Percentile (by day)**
- **Distribution (by day)**

#### 1. Percentile (AGP - Ambulatory Glucose Profile)

![Ambulatory Glucose Profile](../img/agp.png){width="300"}
{align="center"}

The default view shows hourly glucose percentiles across 24 hours. A percentile tells you which share of your readings were at or below a value. For example, the 90th percentile is the value that 90% of your readings stayed under.

- **Dark band (25-75%)**: 25th-75th percentile (middle 50% of values)
- **Light band (10-90%)**: 10th-90th percentile (middle 80% of values)
- **Center line (Median)**: 50th percentile
- **Dashed reference lines**: the lower Time in Range threshold (70 mg/dL or 3.9 mmol/L by default), 140 mg/dL (7.8 mmol/L) and 180 mg/dL (10.0 mmol/L)

Tap and hold the chart to see the median and the 10%, 25%, 75% and 90% values for that hour.

This chart helps identify:

- Time-of-day patterns (dawn phenomenon, overnight lows, etc.)
- Glucose variability at specific times
- How tightly controlled your glucose is

#### 2. Distribution

Shows the percentage of time spent in each glucose range for every hour of the day:

![Glucose Distribution](../img/glucose_distribution.png){width="300"}
{align="center"}

**Ranges displayed** (with the default lower Time in Range threshold of 70 mg/dL or 3.9 mmol/L):

- Red: below 54 mg/dL (below 3.0 mmol/L)
- Orange: 54 to below 70 mg/dL (3.0 to below 3.9 mmol/L)
- Green: 70-140 mg/dL (3.9-7.8 mmol/L)
- Teal: above 140 up to 180 mg/dL (above 7.8 up to 10.0 mmol/L)
- Blue: above 180 up to 200 mg/dL (above 10.0 up to 11.1 mmol/L)
- Indigo: above 200 up to 220 mg/dL (above 11.1 up to 12.2 mmol/L)
- Purple: above 220 mg/dL (above 12.2 mmol/L)

If you set [TIR Lower Threshold](../../configuration/settings/features/user-interface.md#tir-lower-threshold) to **Extended**, the orange and green ranges meet at 63 mg/dL (3.5 mmol/L) instead of 70 mg/dL (3.9 mmol/L).

Use this to identify times when you're most likely to be out of range.

#### 3. Glycemia Risk Index

The Glycemia Risk Index (GRI) is a single score from 0 to 100 that combines how much time you spent low and how much time you spent high in the selected period. Lower scores indicate less glycemic risk. Low glucose counts more than high glucose, and very low or very high glucose counts more than mildly low or high glucose.

Trio shows:

- The **GRI** score out of 100 and its **Zone** (A to E). Tap this row to open a detail sheet.
- A risk grid. The horizontal axis is the **Hypoglycemia Component (%)** and the vertical axis is the **Hyperglycemia Component (%)**. The dot is your result for the selected period. The colored bands are the zones.
- An explanation card with both components and a **Score calculation** section that you can expand to see every step with your own numbers.

| Zone | GRI score |
|------|-----------|
| **A** | 0 to 20 |
| **B** | above 20 to 40 |
| **C** | above 40 to 60 |
| **D** | above 60 to 80 |
| **E** | above 80 to 100 |

**How Trio calculates it**

GRI always uses the same four fixed glucose ranges. They do not change with your target, your Low and High Thresholds or the TIR Lower Threshold setting. The thresholds are shown in your glucose unit, but the calculation is identical for mg/dL and mmol/L users.

| Range | Glucose |
|-------|---------|
| **Very low** | below 54 mg/dL (below 3.0 mmol/L) |
| **Low** | 54 to below 70 mg/dL (3.0 to below 3.9 mmol/L) |
| **High** | above 180 through 250 mg/dL (above 10.0 through 13.9 mmol/L) |
| **Very high** | above 250 mg/dL (above 13.9 mmol/L) |

Each range is the percentage of your readings in the selected period that fell into it.

| Step | Formula |
|------|---------|
| **Hypoglycemia component** | $Very\ low\ \% + (0.8 × Low\ \%)$ |
| **Hyperglycemia component** | $Very\ high\ \% + (0.5 × High\ \%)$ |
| **GRI** | $(3 × Hypoglycemia\ component) + (1.6 × Hyperglycemia\ component)$ |

The final score is capped at 100. Trio calculates with unrounded values, so adding up the rounded numbers on screen can differ slightly from the score shown.

!!! warning "GRI is a retrospective statistic"
    GRI describes glucose readings that are already in the past. It is not a treatment recommendation and Trio does not use it for insulin dosing. Short periods (such as **Today**) and gaps in sensor data can make the score less representative. Discuss what your score means for you with your care team.

#### 4. Percentile (by day)

Box plot showing daily glucose distribution:

![Percentile By Day](../img/percentile_by_day.png){width="300"}
{align="center"}

- Each day shows one bar
- The darkest part of the bar is the 25th-75th percentile
- The lighter parts extend to the 10th and 90th percentiles, and the lightest parts to the lowest and highest reading of the day
- The center line is the median
- Dashed lines mark the lower Time in Range threshold, 140 mg/dL (7.8 mmol/L) and 180 mg/dL (10.0 mmol/L)
- Below the chart you see **Min**, **10%**, **25%**, **Median**, **75%**, **90%** and **Max** for the visible days. Tap one of them to draw it as a line across the days. Tap and hold a bar to see the values for that day.
- Swipe the chart to scroll back in time

#### 5. Distribution (by day)

![Distribution By Day](../img/distribution_by_day.png){width="300"}
{align="center"}

Stacked bar chart showing the percentage of time in each range per day:

- See which days had optimal control
- Identify patterns across multiple days
- Useful for reviewing weekly trends
- Tap and hold a bar to see the numbers for that day. Swipe the chart to scroll back in time.

This chart uses six ranges (with the default lower Time in Range threshold):

- Red: below 54 mg/dL (below 3.0 mmol/L)
- Orange: 54 to below 70 mg/dL (3.0 to below 3.9 mmol/L)
- Green: 70-140 mg/dL (3.9-7.8 mmol/L)
- Teal: above 140 up to 180 mg/dL (above 7.8 up to 10.0 mmol/L)
- Blue: above 180 up to 250 mg/dL (above 10.0 up to 13.9 mmol/L)
- Purple: above 250 mg/dL (above 13.9 mmol/L)

Below the chart, Trio lists the share of readings in range, in tight range, above 180 mg/dL (10.0 mmol/L), below 70 mg/dL (3.9 mmol/L), above 220 mg/dL (12.2 mmol/L), below 63 mg/dL (3.5 mmol/L), above 250 mg/dL (13.9 mmol/L) and below 54 mg/dL (3.0 mmol/L), plus the average (**Avg**) and median (**Med**). These numbers cover the visible days, or the selected day when you tap and hold a bar.

### Time in Range Summary

For the **Percentile** and **Distribution** charts, a summary card sits below the chart. It shows:

- **Time in Range (TIR)**: the share of readings from the lower threshold up to and including 180 mg/dL (10.0 mmol/L)
- **Time in Tight Range (TITR)**: the share of readings from the lower threshold up to and including 140 mg/dL (7.8 mmol/L)
- The share of readings above 180 mg/dL (10.0 mmol/L) and below the lower threshold
- **Average** and **Median** glucose
- A ring chart with three parts: high (purple), in range (green) and low (red)

Tap and hold the ring to see more detail for one part:

| Part | Detail shown |
|------|--------------|
| **High Glucose** | **Very High**: above 250 mg/dL (13.9 mmol/L). **High**: above 180 up to 250 mg/dL (above 10.0 up to 13.9 mmol/L). |
| **In Range** | **TIR** and **TITR** as described above. |
| **Low Glucose** | **Low**: 54 mg/dL (3.0 mmol/L) up to, but not including, the lower threshold. **Very Low**: below 54 mg/dL (3.0 mmol/L). |

Each detail view also shows the average, median and SD of the readings in that part.

!!! info "A reading of exactly 54 mg/dL (3.0 mmol/L) counts as Low"
    In every Trio chart, **Very Low** means below 54 mg/dL (3.0 mmol/L). A reading of exactly 54 mg/dL is counted as **Low**, not **Very Low**. A reading of exactly 70 mg/dL (3.9 mmol/L) is in range, and a reading of exactly 180 mg/dL (10.0 mmol/L) is in range. Trio stores glucose in mg/dL and sorts readings into ranges using the mg/dL value, so the result is the same whichever unit you display.

### TIR Lower Threshold

The upper limits are fixed: 180 mg/dL (10.0 mmol/L) for Time in Range and 140 mg/dL (7.8 mmol/L) for Time in Tight Range. You choose the lower limit with the [TIR Lower Threshold](../../configuration/settings/features/user-interface.md#tir-lower-threshold) setting. It applies to all charts and to the statistics panel on the home screen.

#### Standard (default)

- **In Range**: 70-180 mg/dL (3.9-10.0 mmol/L)
- **Tight Range**: 70-140 mg/dL (3.9-7.8 mmol/L)
- **Low**: 54 to below 70 mg/dL (3.0 to below 3.9 mmol/L)
- **Very Low**: below 54 mg/dL (below 3.0 mmol/L)

#### Extended

This option uses the newer Time in Normoglycemia (TING) lower threshold.

- **In Range**: 63-180 mg/dL (3.5-10.0 mmol/L)
- **Tight Range**: 63-140 mg/dL (3.5-7.8 mmol/L)
- **Low**: 54 to below 63 mg/dL (3.0 to below 3.5 mmol/L)
- **Very Low**: below 54 mg/dL (below 3.0 mmol/L)

!!! note "Older names"
    Earlier Trio versions called this setting "Time in Range Type" with the options "TITR" and "TING". **Standard** replaces "TITR" and **Extended** replaces "TING". Your earlier choice is kept.

!!! tip "TIR Goals"
    The American Diabetes Association recommends:

    - **> 70%** time in range (70-180 mg/dL or 3.9-10 mmol/L)
    - **< 25%** time above range (>180 mg/dL or >10 mmol/L)
    - **< 4%** time below 70 mg/dL or 3.9 mmol/L
    - **< 1%** time below 54 mg/dL or 3 mmol/L

    These are general guidelines. Your care team may set different goals for you.

### Available Metrics

The Glucose section displays these metrics:

| Metric | Description | Formula |
|--------|-------------|---------|
| **eA1c** | Estimated A1c from CGM data | mg/dL: $\frac{Avg\ Glucose + 46.7}{28.7}$ |
| **GMI** | Glucose Management Indicator | $3.31 + (0.02392 × Avg\ Glucose)$ |
| **Average** | Mean of all glucose readings | $Sum / Count$ |
| **Median** | 50th percentile glucose value | Middle value when sorted |
| **SD** | Standard Deviation (glucose variability) | $√(\frac{Σ(x - mean)²}{(n-1)})$ |
| **CV** | Coefficient of Variation | $\frac{SD}{Mean} \times 100\%$ |
| **Days** | Time between the oldest and the newest reading in the selected period, in days with one decimal | $Newest - Oldest$ |

!!! info "Display Units"
    - **eA1c**: Available as % (NGSP) or mmol/mol (IFCC)
    - **GMI**: Available as % or mmol/mol
    - **Glucose values**: Displayed in mg/dL or mmol/L based on your settings

!!! info "How numbers are rounded"
    - Percentages are rounded to one decimal place, and exact halves are rounded up (for example 72.25% is shown as 72.3%). Time in Range percentages drop a trailing zero, so 72.0% is shown as 72%. eA1c, GMI and CV always show one decimal.
    - Because each percentage is rounded on its own, the percentages on a card can add up to slightly more or less than 100%.
    - Glucose values are shown as whole numbers in mg/dL and with one decimal in mmol/L.

### Time Periods

Select from five time period options:

- **Today**: From midnight to current time
- **D**: Last 24 hours
- **W**: Last 7 days
- **M**: Last month
- **3 M**: Last 3 months

The **Percentile (by day)** and **Distribution (by day)** charts need more than one day, so they only offer **W**, **M** and **3 M**. If you switch to one of them from **Today** or **D**, Trio selects **W**.

- - -

## Insulin Statistics

### Chart Types

#### Total Daily Dose

A bar chart of the total insulin Trio recorded, in units (U). Total Daily Dose (TDD) includes all insulin: boluses and basal.

The TDD chart displays:

- One bar per day. In the **D** view, one bar per hour.
- **Average**: the average daily total for the days visible in the chart. In the **D** view, Trio also shows **Total**, the sum of the hourly bars on screen.
- The date range that is currently visible
- A scrollable timeline to review historical data. Swipe the chart to scroll through time. Tap and hold a bar to see its value.

#### Bolus Distribution

Detailed breakdown of bolus insulin types, shown as stacked bars:

- **Manual** (teal): boluses you delivered yourself for meals or corrections
- **SMB** (blue): Super Micro Boluses delivered automatically by Trio
- **External** (purple): insulin you logged in Trio that was not delivered by the pump, such as an injection

Above the chart, Trio shows the amount for each type and the **Total** for the visible range. In the **W**, **M** and **3 M** views, the amounts per type are daily averages (marked with **ø**).

Use this to understand:

- How much insulin comes from automatic vs. manual delivery
- How much SMBs contribute to your bolus insulin
- Bolus patterns over time

### Time Periods

Choose from four time periods:

- **D**: One day, with an hourly breakdown
- **W**: 7 days
- **M**: 30 days
- **3 M**: 90 days

Trio keeps up to 3 months of history for these charts.

- - -

## Looping Statistics

### Looping Performance Chart

The **Looping Performance** chart has two horizontal bars:

- **Successful Loops** (blue): the number of loop cycles that completed successfully
- **Glucose Count** (green): the number of CGM readings Trio received

For **Today** and **D** the bars are labelled with the count (**Loops**, **Readings**). For **W**, **M** and **3 M** they are labelled with the daily average (**Loops per Day**, **Readings per Day**).

The length of each bar is a percentage of 288, which is the number of 5-minute intervals in a day. A CGM that sends a reading every 5 minutes, and a loop that runs on every reading, both reach about 100% over a full day.

!!! note "Today starts low"
    In the **Today** view the bars are still compared with a full day of 288. Early in the day they are short even when everything works well. Use **D** (last 24 hours) for a fair picture. CGMs that send a reading every minute can show a Glucose Count above 288.

### Loop Performance Metrics

Below the chart, Trio shows:

| Metric | Description |
|--------|-------------|
| **Loops** | Successful loops in the period (**Today**, **D**) or successful loops per day (**W**, **M**, **3 M**) |
| **Interval** | Median time from one loop to the next, in minutes |
| **Duration** | Median time one loop took to run, in seconds |
| **Success** | Successful loops per day as a percentage of 288 |
| **Days** | Number of days in the selected period |

!!! info "What Success means"
    **Success** is not the share of loop attempts that succeeded. It compares your successful loops per day with 288, the most a 5-minute CGM allows. Missing CGM readings lower it as much as failed loops do.

Use this to identify:

- CGM connection issues (low Glucose Count)
- Loops that fail or do not run even though readings arrive (Successful Loops well below Glucose Count)
- Overall system reliability

### Time Periods

- **Today**: From midnight to current time
- **D**: Last 24 hours
- **W**: Last 7 days
- **M**: Last 30 days
- **3 M**: Last 90 days

!!! info "Good Loop Performance"
    You should typically see:

    - Loop interval: about 5 minutes (Trio normally loops when a new CGM reading arrives)
    - Success: close to 100% over a full day with a 5-minute CGM
    - Low values usually indicate CGM or pump connectivity issues

---

## Meal Statistics

### Macronutrient Tracking

The **Total Meals** chart shows what you logged in Trio over time:

- **Carbs** (orange): grams per day, or per hour in the **D** view
- **Fat** (purple) and **Protein** (blue): shown only when fat and protein entry is turned on (see below)

The meal chart displays:

- Bar graph showing daily or hourly totals
- The amounts above the chart: daily averages for the days visible in the chart
- Scrollable timeline. Swipe the chart to scroll through time. Tap and hold a bar to see its values.
- Date range label

### FPU (Fat Protein Units) Support

Fat and protein appear in this chart only if **Enable Fat and Protein Entries** is turned on in [Meal Settings](../../configuration/settings/features/meal-settings.md). Otherwise the chart shows carbs only.

### Time Periods

Same as insulin statistics:

- **D**, **W**, **M**, **3 M**

!!! note
    Meal statistics only include carbs, fat, and protein that you've logged in Trio. Accurate logging is essential for useful meal statistics.

---

## Export Statistics to PDF

You can save your statistics as a PDF report, for example to bring to an appointment.

!!! warning "The PDF contains health data"
    The report contains your glucose, insulin and meal statistics, your devices, and your name if you enter it. If you include therapy settings, it also contains your basal rates, targets, carb ratios and insulin sensitivities. Share it only with people you trust, such as your care team. Once you send the file, Trio cannot take it back. The report is a summary of past data. It is not medical advice.

### Create a report

1. Open the Statistics screen
2. Tap the share icon (a square with an arrow pointing up) in the top right corner. The **Export PDF** screen opens.
3. Under **Range**, choose the period the report covers: **D** (last 24 hours), **W** (last 7 days), **M** (last month) or **3 M** (last 3 months). **M** is preselected. The report always ends at the moment you export it.
4. Under **Include**, tap a category to open it and turn on each chart you want. The number of selected charts is shown next to each category.
5. Tap **Export** in the top right corner. **Export** is greyed out until at least one chart is turned on.
6. Trio asks for a **Patient Name**. The name is printed in the report header. Leave the field blank if you do not want a name on the report. Tap **Export**.
7. The iOS share sheet opens. Choose where to save or send the PDF, for example **Save to Files**, **Print**, AirDrop or Mail.

Trio remembers the last name you typed and fills it in the next time. It is stored on your phone only.

### What a report can contain

Each chart you turn on becomes one page of the PDF. Pages follow the order of the list.

| Category | Charts |
|----------|--------|
| **Glucose** | Percentile, Distribution, Glycemia Risk Index, Percentile (by day), Distribution (by day) |
| **Carbs** | Total Meals |
| **Insulin** | Total Daily Dose, Bolus Distribution |
| **Looping** | Looping Performance |
| **Therapy Settings** | Basal Rates, Glucose Targets, Carb Ratios, Insulin Sensitivities |

Good to know:

- **Percentile (by day)** and **Distribution (by day)** cannot be used with the **D** range. They are greyed out until you choose a longer range.
- Charts marked **Coming soon** cannot be exported yet.
- **Therapy Settings** pages show the schedules that are saved in Trio at the moment you export. The range does not apply to them, so they do not show what your settings were earlier in the period.
- Every page has a header with the report title, the name (if entered), the chart and date range, and the time the report was generated. The header also lists **Hardware in use** (CGM, pump and iPhone model), **Software in use** (Trio version and build date) and **Important settings** (whether Dynamic ISF, SMB, UAM and Closed Loop are on or off at the time of export).
- The PDF uses A4 pages and a light background, whichever appearance your phone uses.
- Values use your glucose unit and your eA1c/GMI display unit.

### Presets

A preset saves a range and a selection of charts so that you can build the same report again with one tap.

- **Save a preset**: choose the range and charts, tap **Save as Preset…**, type a name and tap **Save**.
- **Use a preset**: tap its name under **Saved Reports** at the top of the **Export PDF** screen. Trio selects the saved range and charts. Then tap **Export**.
- **Delete a preset**: swipe it to the left, tap **Delete** and confirm.

Presets do not store the patient name.

---

## Customization Options

**TIR Lower Threshold**:

- Select **Standard** (70 mg/dL or 3.9 mmol/L) or **Extended** (63 mg/dL or 3.5 mmol/L)
- Changes the lower limit used for Time in Range and Time in Tight Range

*Found under [User Interface](../../configuration/settings/features/user-interface.md#tir-lower-threshold) in Features settings*

**eA1c/GMI Display Unit**:

- Percent (NGSP format)
- mmol/mol (IFCC format)

*Found under [User Interface](../../configuration/settings/features/user-interface.md#ea1cgmi-display-unit) in Features settings*

**Home Statistics Panel** and **Home Statistics Range**:

- Choose what the statistics panel on the home screen shows and which time span it covers
- The Statistics screen opens on the same time span

*Found under [User Interface](../../configuration/settings/features/user-interface.md#home-statistics-panel) in Features settings*

**Glucose Units**:

- mg/dL
- mmol/L

*Found under Units and Limits in Therapy Settings*

**Low and High Thresholds**:

- The **Low Threshold** and **High Threshold** in User Interface settings change the colors and lines on the home screen chart. They do not change the Statistics screen.
- On the Statistics screen the upper Time in Range limit is always 180 mg/dL (10.0 mmol/L), and the lower limit follows **TIR Lower Threshold**.

---

## Understanding Your Statistics

### Glucose Variability

**Standard Deviation (SD)**:

- **Low SD** (< 30 mg/dL): Stable, consistent glucose
- **Moderate SD** (30-50 mg/dL): Some variability
- **High SD** (> 50 mg/dL): Significant swings

**Coefficient of Variation (CV)**:

- **Target**: < 36%
- **CV < 36%** indicates well-controlled glucose variability
- **CV > 36%** suggests unpredictable glucose patterns

!!! tip "Improving CV and SD"
    High variability often indicates:

    - Inaccurate carb counting
    - Incorrect ISF or carb ratios
    - Inconsistent meal timing
    - Exercise without appropriate adjustments

### GMI vs. eA1c

Both provide estimates of your average glucose management:

- **eA1c**: Calculated from average glucose using the ADAG formula
- **GMI**: Similar calculation, recommended by international consensus

These are **estimates** based on CGM data, not laboratory A1c measurements. They correlate well but may differ from lab results.

### TDD Trends

Monitoring your Total Daily Dose helps you understand:

- **Increasing TDD**: May indicate insulin resistance, weight gain, or illness
- **Decreasing TDD**: May indicate increased sensitivity, weight loss, or more activity
- **Stable TDD**: Consistent insulin needs

Significant TDD changes are a good reason to review your basal rates, ISF, carb ratios, and Dynamic ISF Settings with your care team.

### Loop Reliability

A **Success** value close to 100% over a full day (with a CGM that sends a reading every 5 minutes) indicates:

- Good CGM connectivity
- Reliable pump communication
- Stable Trio operation

Low values or frequent loop failures warrant investigation:

- Check CGM sensor placement and transmitter battery
- Verify pump is in range and functioning
- Review phone battery and background app settings

---

## Data Availability

Statistics are calculated from data stored in Trio's database:

- **Glucose**: Requires CGM data
- **Insulin**: Requires pump event history
- **Looping**: Requires loop execution records
- **Meals**: Requires logged carb entries

If you've recently started using Trio or reset your data, some statistics may not be available until sufficient data accumulates.

**Minimum data for meaningful statistics**:

- **1 day**: Today and D views
- **7 days**: W view
- **About 30 days**: M view
- **About 90 days**: 3 M view

The Statistics screen looks back at most 3 months.

---

## Performance Notes

Statistics calculations can be intensive for large datasets. Trio uses several optimizations:

- **Caching**: Frequently accessed calculations are cached
- **Background processing**: Heavy calculations run in background threads
- **Pagination**: Charts load data in scrollable segments
- **Concurrent calculations**: Multiple statistics computed in parallel

You may notice a brief delay when first opening Statistics or switching time periods on older devices. This is normal and ensures the UI remains responsive.

---

## Troubleshooting

### "No Data" Messages

If a chart shows a message such as **No Glucose Data**, **No TDD Data**, **No Bolus Data**, **No Loop Data** or **No Meal Data**:

1. **Check data source**: Ensure you have CGM data (for glucose), logged carbs (for meals), etc.
2. **Verify time period**: Try a shorter time period if you recently started using Trio
3. **Restart Trio**: Sometimes refreshing the app resolves data loading issues

### Statistics Don't Match Other Apps

Small differences are normal due to:

- Different calculation methods (mean vs. median)
- Different time period boundaries
- Different range definitions
- Data filtering (Trio may exclude some invalid readings)

Large discrepancies should be investigated. Verify your data is syncing correctly.

### Slow Performance

If statistics load slowly:

- **Reduce time period**: Use Day or Week instead of 3 Months
- **Clear app cache**: Settings > Advanced (if available)
- **Update Trio**: Ensure you're running the latest version
- **Device storage**: Free up space on your iPhone

---

## Summary

Trio's Statistics feature provides powerful insights into your diabetes management:

- **Glucose Statistics**: Understand your time-in-range, variability, patterns, and Glycemia Risk Index
- **Insulin Statistics**: Monitor your TDD and bolus distribution
- **Loop Statistics**: Track system reliability and performance
- **Meal Statistics**: Review your macronutrient intake
- **PDF Export**: Save a report to share with your care team

Use these statistics to:

- Identify patterns and trends
- Make informed adjustments to therapy settings
- Share data with your healthcare team
- Track progress toward your diabetes management goals

Regularly reviewing your statistics helps ensure Trio is working optimally and your settings remain accurate as your insulin needs change.
