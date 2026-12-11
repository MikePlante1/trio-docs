# Shortcuts

![Trio Shortcuts](img/trio_shortcuts.png){width="400"}
{align="center"}

Trio adds actions to the iOS Shortcuts app. You can run them by hand, with Siri, or from an automation. This page lists every action in Trio v1.1.0.

You find the setting below in Trio under `Settings > Features > Shortcuts`. The **Open iOS Shortcuts** button on that screen opens the Shortcuts app.

!!! warning "Shortcuts can change insulin delivery"
    Some actions deliver insulin, log carbs, or change your glucose target. An automation runs them without you looking at Trio first. Keep **Confirm Before applying** switched on unless you fully understand what the shortcut does and when it runs. If you are unsure whether an automation is right for you, talk to your care team. This page is not medical advice.

## Allow Bolusing with Shortcuts
**Default:** _OFF_  

Enabling this setting allows the iOS Shortcuts App to send bolus commands to Trio.

While this setting is off, the [Enact Bolus](#bolus) action delivers nothing and answers "Bolusing via Shortcuts is disabled in Trio settings."

!!! tip
    Disabling this setting will still allow other Shortcut commands, like Temp Targets, Add Carbs, and Start/End Overrides. Logging **External Insulin** with the Enact Bolus action also still works, because it only records insulin and does not deliver any.

- - -

## Available Shortcut actions: 

The names below are the names you see in the Shortcuts app. The short names in brackets are the ones shown on the Trio tiles in the Shortcuts app.

- [Enact Bolus](#bolus) (Bolus), delivers insulin if [enabled](#allow-bolusing-with-shortcuts)
- [List last state available with Trio](#list-state) (List State)
- [Add carbs](#add-carbs) (Add Carbs)
- [Activate an override](#activate-override) (Activate Override)
- [Cancel override](#cancel-override) (Cancel Override)
- [Apply a Temporary Target](#temporary-target) (Temporary Target)
- [Cancel a Temporary Target](#cancel-temporary-target) (Cancel Temp Target)
- [Restart Live Activity](#restart-live-activity)
- [Open Treatments](#open-treatments)

Only **Enact Bolus** can deliver insulin. **Add carbs**, the override actions and the temporary target actions do not deliver a bolus themselves, but they change what Trio's algorithm does next.

- - -

### Bolus

Name in the Shortcuts app: **Enact Bolus**

If [Allow Bolusing with Shortcuts](#allow-bolusing-with-shortcuts) is enabled, you will be able to use shortcuts to deliver a bolus.

| Option | Default | What it does |
|---|---|---|
| **Amount** | none | Bolus amount in units (U) of insulin. |
| **External Insulin** | OFF | When on, the insulin is only recorded and added to IOB (insulin on board). The pump delivers nothing. Use it for insulin taken by pen or syringe. |
| **Confirm Before applying** | ON | When on, the shortcut asks "Are you sure to bolus ... U of insulin?" before it does anything. |

Trio checks every bolus requested by a shortcut before it sends it to the pump. The bolus is refused, and nothing is delivered, when:

- the amount is larger than your `Max Bolus` setting,
- the amount plus your current IOB would be higher than your `Max IOB` setting,
- Trio does not know your current IOB,
- or a significant bolus was delivered in the last 6 minutes. "Significant" means the insulin bolused in the last 6 minutes adds up to 20% or more of the amount you are asking for. This guards against the same bolus being sent twice.

The shortcut tells you why a bolus was refused. If the bolus is accepted, the shortcut answers "A bolus command of ... U of insulin was sent." This means the command went to the pump. Check Trio to confirm that the bolus was delivered.

With **External Insulin** on, the amount cannot be larger than 3 times your `Max Bolus` setting. The other checks above are not applied, because no insulin is delivered.

!!! warning
    If you switch off **Confirm Before applying**, the shortcut boluses as soon as it runs, with no question asked. Be very careful with this in automations.

- - -

### List State

Name in the Shortcuts app: **List last state available with Trio**

Shows the last glucose reading, glucose trend arrow, time since last reading, and glucose delta. It also shows current IOB and COB.

This action has no options. Other shortcut steps can use its result.

- - -

### Add Carbs

Name in the Shortcuts app: **Add carbs**

Adds a carb entry into Trio.  

| Option | Default | What it does |
|---|---|---|
| **Quantity Carbs** | none | Carbs in grams. |
| **Quantity Fat** | 0 | Fat in grams. |
| **Quantity Protein** | 0 | Protein in grams. |
| **Date** | now | When you ate. Leave it empty to use the current time. |
| **Notes** | "Via Shortcut" | An emoji or a short text saved with the entry. |
| **Confirm Before Logging** | ON | When on, the shortcut asks you to confirm before it saves the entry. |

The entry is refused if the carbs, fat or protein are above your `Max Carbs`, `Max Fat` or `Max Protein` settings.

!!! tip
    You can also add fat or protein as part of the same entry.

- - -

### Activate Override

Name in the Shortcuts app: **Activate an override**

Activates a chosen preset override.  

Options: **Override** (the preset to start) and **Confirm Before applying** (default ON).

!!! tip
    You must first save the Preset Override on the [Adjustments](../../../usage/interface.md#action-buttons) screen before you can activate an override using Shortcuts.

- - -

### Cancel Override

Name in the Shortcuts app: **Cancel override**

Cancels an already set override. This action has no options and does not ask for confirmation.

- - -

### Temporary Target

Name in the Shortcuts app: **Apply a Temporary Target**

Activates a chosen preset temp target.  

Options: **Preset** (the preset to start) and **Confirm Before applying** (default ON).

!!! tip
    You must first save the Preset Temp Target on the [Adjustments](../../../usage/interface.md#action-buttons) screen before you can activate a temp target using Shortcuts.

- - -

### Cancel Temporary Target

Name in the Shortcuts app: **Cancel a Temporary Target**

Cancels an already active temp target. This action has no options and does not ask for confirmation.

- - -

### Restart Live Activity

Restarts Trio's live activity.

- - -

### Open Treatments

Opens Trio and shows the Treatments screen, where you enter carbs and boluses. This action has no options. It does not enter or deliver anything by itself.

!!! tip
    You can put this shortcut on the iPhone Action Button, the Lock Screen or the Home Screen to get to the Treatments screen faster.

- - -

<!--TODO: Add a How to use Shortcuts & Automations page and reference it here-->
