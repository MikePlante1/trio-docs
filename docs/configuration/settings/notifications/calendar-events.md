# Calendar Events

## Create Events in Calendar
**Default:** _OFF_

When enabled, Trio will create a customizable calendar event to keep you notified of your current glucose reading with every successful loop cycle.  

After this setting is turned on, the available customizations will appear. You can customize with the [calendar](#choose-calendar) of your choosing, use of [emoji labels](#display-emojis-as-labels), and the inclusion of [IOB and COB data](#display-iob-and-cob).

Each event is 10 minutes long and starts at the time it is created. Its title shows your current glucose reading, trend arrow and delta (the change since the previous reading).

You find these settings in **Settings > Notifications > Calendar Events**.

!!! info
    Once a new calendar event is created, the previous event will be automatically deleted

!!! note "Calendar permission"
    The first time you turn this on, iOS asks whether Trio may access your calendars. Trio needs **Full Access**. If no calendars are offered, tap **Open Settings** on this screen, or go to iOS Settings > Trio > Calendars, and change the permission to "Full Access".

!!! note
    This is useful if you use CarPlay or a variety of other external services that limit the view of most apps, but allow the calendar app.

- - - 

### Choose Calendar
**Default:** _The first calendar on your iPhone_

Here you see all the available calendars as a drop down menu that you can use for Calendar Events. Until you choose one, Trio uses the first calendar it finds on your iPhone, so check this setting as soon as you turn the feature on.

It is recommended that you start a specific calendar to be used only for Trio Calendar Events.

**To create a Trio calendar:**  
_Step 1_: Open the Calendar app on your iPhone. At the bottom, tap "Calendars" and then "Add Calendar" also at the bottom. Follow the prompts to create a calendar labeled "Trio". And tap "Done" to create a Trio calendar.

![Trio Calendar](img/trio-calendar.png){ width="300px" }
{ align=center }

_Step 2_: Once you've created a Trio calendar, you can return to this setting in the Trio app and select the Trio calendar from the drop down menu.

!!! warning "Use a calendar that is only for Trio"
    Every time Trio creates a new event, it first **deletes all events from the last 24 hours in the selected calendar**, not only the ones Trio created. If you select a calendar that you use for other things, your own recent and current events in that calendar will be deleted, and invitations can be auto-declined. Always use a separate calendar that is only for Trio Calendar Events.

- - - 

### Display Emojis as Labels
**Default:** _OFF_

When enabled, the calendar event created will indicate where the current glucose reading is in relation to your [statistical target range](../features/user-interface.md#show-low-and-high-thresholds).


🟠 = Above Range Glucose  
🟢 = In Range Glucose  
🔴 = Below Range Glucose  
🚫 = The last loop cycle was more than 15 minutes ago, so the data may be out of date  

If [Display IOB and COB](#display-iob-and-cob) is also enabled, the words "IOB" and "COB" will be replaced with emojis.

💉 = IOB  
🥨 = COB

- - -

### Display IOB and COB
**Default:** _OFF_

When enabled, Trio will include the current IOB (insulin on board) and COB (carbs on board) values with each calendar event created. They are stored in the event's location field, so the Calendar app shows them below the glucose reading.

- - -
