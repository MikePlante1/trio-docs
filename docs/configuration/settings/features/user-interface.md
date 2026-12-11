# User Interface Settings Menu

![Trio 1.0 User Interface](img/light_vs_dark_mode.png){width="600"}
{align="center"}

The User Interface settings are found under **Settings > Features > User Interface**. Tap the question mark icon next to a setting in the app to read its built-in help text.

None of the settings on this page change how Trio doses insulin. They only change what you see.

- - -

## Appearance
**Default:** _System Default_

### Options
**System Default:**  
This option follows the phone's current color scheme.

**Light:**  
Always in Light Mode

**Dark:**  
Always in Dark Mode

- - -

## Glucose Color Scheme
**Default:** _Dynamic_  

This setting chooses the colors of glucose readings on the main glucose graph, in Live Activities and in the bolus calculator.

### Options
**Static:**  
This option uses red, green, and purple to indicate where the glucose reading falls in relation to your [Low and High Thresholds](#show-low-and-high-thresholds): red is below range, green is in range and purple is above range.  

!!! info inline "Threshold Graph Legend"
    
    ![High Threshold Static Icon](img/high_threshold_static.png){width="15" style="vertical-align: middle;"}  High Threshold   
    ![Low Threshold Static Icon](img/low_threshold_static.png){width="15" style="vertical-align: middle;"}  Low Threshold  
    <span style="color: #a35ce6;">:fontawesome-solid-circle:</span>  Above Range Glucose  
    <span style="color: #35c759;">:fontawesome-solid-circle:</span>  In Range Glucose  
    <span style="color: #ff3131;">:fontawesome-solid-circle:</span>  Below Range Glucose      
            
![Static Color Graph](img/static_color_graph.png){width="250"}
        {align="left"}

**Dynamic:**  
This option uses a gradient of colors to indicate where the glucose reading falls in relation to your target glucose. Readings at target are green. Readings gradually become more red as they fall below target and more purple as they rise above target.  
_*The colors of the threshold lines are also dynamic, so the exact coloring will depend on your settings_ 

!!! info inline "Threshold Graph Legend"
    
    ![High Threshold Dynamic Icon](img/high_threshold_dynamic.png){width="15" style="vertical-align: middle;"}  High Threshold (=180 mg/dL)  
    ![Low Threshold Dynamic Icon](img/low_threshold_dynamic.png){width="15" style="vertical-align: middle;"}  Low Threshold (=70 mg/dL)  
    ![Above Target Icon](img/above_target_glucose_icon.png){width="15" style="vertical-align: middle;"}  Above Target  
    ![At Target Icon](img/at_or_near_target.png){width="15" style="vertical-align: middle;"}  At or Near Target  
    ![Below Target Icon](img/below_target_glucose_icon.png){width="15" style="vertical-align: middle;"}  Below Target  
        
![Dynamic Color Graph](img/dynamic_color_graph.png){width="250"}
{align="left"}

- - -

## Home View Settings

The following settings change the glucose graph on the home screen.

## Axis Grid Lines  

### Show X-Axis Grid Lines
**Default:** _ON_  
Choose whether or not to display the X-Axis (horizontal) grid lines on the glucose graph.  

### Show Y-Axis Grid Lines
**Default:** _ON_  
Choose whether or not to display the Y-Axis (vertical) grid lines on the glucose graph.  

- - -

## Show Low and High Thresholds
**Default:** _ON_  
This setting displays the upper and lower values for your glucose target range on the glucose graph. When it is on, the **Low Threshold** and **High Threshold** settings appear below it.  

### Low Threshold
**Default:** _70 mg/dL (3.9 mmol/L)_  
**Range:** _40 to 100 mg/dL (2.2 to 5.6 mmol/L)_  
The lower value of your displayed glucose target range.  

### High Threshold
**Default:** _180 mg/dL (10 mmol/L)_  
**Range:** _100 to 400 mg/dL (5.6 to 22.2 mmol/L)_  
The upper value of your displayed glucose target range.  

The thresholds set the low and high glucose values used for colors on the main screen, the watch app, the Live Activity and the contact image. The defaults are based on the internationally accepted Time in Range values of 70-180 mg/dL (3.9-10 mmol/L).

!!! tip
    This range is for display purposes only and does not influence insulin dosing.

!!! note "Thresholds, statistics and alarms"
    - The [Statistics](../../../usage/features/statistics.md) screen and the statistics panel on the home screen do not use these thresholds. They always use 180 mg/dL (10 mmol/L) as the upper limit, and the [TIR Lower Threshold](#tir-lower-threshold) as the lower limit.
    - These thresholds do not decide when glucose alarms sound. Alarms are set up separately in the Glucose Alarms settings.

- - -

## Forecast Display Type
**Default:** _Cone_  
This setting allows you to choose between the Cone of Uncertainty (**Cone**) and OpenAPS Forecast Lines (**Lines**) for the glucose forecast display. Descriptions for each option found below.  

### Options
**Cone (of Uncertainty):**  
<!-- TODO: Add image -->
Combines all possible forecasts from the OpenAPS lines into a single range. This option has been shown to reduce confusion and stress around algorithm forecasts by providing a clearer, less overwhelming visual representation.

**Lines:**
<!-- TODO: Add image -->
Uses the IOB, COB, UAM, and ZT forecast lines from the OpenAPS (Oref) Algorithm used in Trio. This option provides a more detailed view of the algorithm's forecast and may be more or less helpful depending on the user's preference.

- - -

## Bolus Display Threshold
**Default:** _Show All_  
This setting controls which bolus amount labels are shown on Trio's main chart. Boluses appear as blue upside-down triangles, with a number showing the amount. Only boluses at or above the amount you choose show a label. For example, if you choose **0.5 U and over**, only boluses of 0.5 U or more show a label.

This is useful if many small automatic boluses (SMBs) make the chart hard to read. It only hides labels on the chart. It does not change insulin delivery, and all boluses still appear in History.

### Options
**Show All**, **0.1 U and over**, **0.5 U and over** or **1 U and over**

- - -

## Trio Statistics

The following settings change the [Statistics](../../../usage/features/statistics.md) screen and the statistics panel on the home screen.

## eA1c/GMI Display Unit
**Default:** _Percent_  
Choose which format you'd prefer the eA1c (estimated A1c) and GMI (Glucose Management Indicator) values to be displayed as. Choose between percentage (Ex: 6.5%) or mmol/mol (Ex: 48 mmol/mol).

### Options
**Percent** or **mmol/mol**

- - -

## TIR Lower Threshold
**Default:** _Standard (70 mg/dL or 3.9 mmol/L)_  
Choose the lower threshold for Time in Range statistics across all charts and displays. It applies to both Time in Range (TIR, upper threshold of 180 mg/dL or 10 mmol/L) and Time in Tight Range (TITR, upper threshold of 140 mg/dL or 7.8 mmol/L).

### Options
**Standard:**  
Uses the established lower threshold of 70 mg/dL (3.9 mmol/L).

**Extended:**  
Uses the newer Time in Normoglycemia (TING) lower threshold of 63 mg/dL (3.5 mmol/L).

In both options, readings below 54 mg/dL (3.0 mmol/L) are counted as very low. A reading of exactly 54 mg/dL counts as low, not very low.

!!! note
    Earlier Trio versions called this setting "Time in Range Type" with the options "TITR" and "TING". **Standard** replaces "TITR" and **Extended** replaces "TING".

!!! tip
    This setting only changes how statistics are counted and displayed. It does not influence insulin dosing or alarms.

- - -

## Home Statistics Panel
**Default:** _Time in Range_  
Choose what the statistics panel on the home screen displays. Tapping the panel always opens the full [Statistics](../../../usage/features/statistics.md) screen.

### Options
**Time in Range:**  
Your Time in Range percentage with a glucose distribution bar.

**Distribution Bar Only:**  
Just the glucose distribution bar, without the percentage.

**Averages:**  
Your average glucose and GMI (Glucose Management Indicator).

**Hide Statistics:**  
Shows no data at all, just a **View Statistics** shortcut.

The colors of the distribution bar are red (below 54 mg/dL or 3.0 mmol/L), orange (low), green (in range) and purple (above 180 mg/dL or 10 mmol/L).

- - -

## Home Statistics Range
**Default:** _Today_  
Choose how far back the statistics panel on the home screen looks. The full Statistics screen opens on the same time span. The panel's wording follows your choice, for example "Time in Range last 7 days".

### Options
**Today:**  
From midnight until now.

**Last 24 Hours:**  
The past 24 hours.

**Last 7 Days:**  
The past 7 days.

**Last Month:**  
The past month.

**Last 3 Months:**  
The past 3 months.

!!! note
    The Insulin and Meals tabs of the Statistics screen have no **Today** view. If you choose **Today**, they open on the one-day (**D**) view.

- - -

## Show Carbs Required Badge
**Default:** _ON_  
Turning this on will show the grams of carbs needed to prevent a low as a red notification badge on the Trio home screen, located above the main icon in the tab bar.  

### Carbs Required Threshold
**Default:** _10 g_  
**Range:** _0 to 100 g_  
If `Show Carbs Required Badge` is enabled, this setting will appear. Set this to the lowest number of carbs you'd like to be recommended. The badge only appears when the carbs required are above this number.  

!!! tip
    The carbs suggested with this feature are to be used as a recommendation, not as a requirement. Depending on the current accuracy of your sensor and the accuracy of your settings, the suggested carbs can vary widely from what is actually required. Ultimately, use your best judgment before ingesting the suggested quantity of carbs.

- - -

## Require Adjustments Confirmation
**Default:** _OFF_  
Turning this on will show a confirmation dialog when you activate an [Override](../../../usage/features/overrides.md) or [Temporary Target](../../../usage/features/temp-targets.md) preset. This is for users who would like to avoid activating a preset by mistake.

- - -
