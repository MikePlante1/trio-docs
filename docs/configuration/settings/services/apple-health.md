# Apple Health

!!! info
    Apple Health is optional

Enabling Apple Health allows Trio to write your blood glucose readings, insulin, and carbohydrates to the Apple Health app on your iPhone. This is useful for those who like to analyze their data with other apps that read from Apple Health.

## Connect to Apple Health

**Default:** _OFF_

1. Tap **`⚙️ Settings › Services › Apple Health`**.
2. Turn on **Connect to Apple Health**.
3. iOS shows a Health permission sheet for Trio. Turn on the data types you want Trio to write, or tap the option to turn on all of them, then confirm.

If Trio does not have permission to write glucose, the screen shows the reminder **Give Apple Health Write Permissions**. To fix it:

1. Open the **Settings** app on your iPhone.
2. Scroll down or search for **Health** and select the **Health** app.
3. Tap **Data Access & Devices**.
4. Select **Trio** from the list of apps.
5. Turn on the data types you want Trio to write.

## What Trio Writes

Trio asks for permission to write these data types:

| Apple Health data type | What Trio writes |
|---|---|
| Blood Glucose | CGM readings and manual glucose entries stored in Trio |
| Carbohydrates | Carb entries |
| Total Fat and Protein | Fat and protein entries, if you use them |
| Insulin Delivery | Boluses and basal insulin delivered by the pump, and insulin you logged as given outside the pump |

When you delete a glucose, carb, or insulin entry in Trio, Trio also removes the matching entry it wrote to Apple Health.

## What Trio Reads

Trio does not ask for permission to read any data from Apple Health. The in-app description says "read from and write to", but in Trio 1.1.0 only writing is requested. Trio's dosing decisions use the data stored in Trio itself, not data other apps have written to Apple Health.

!!! warning "Avoid duplicate entries"

    If another app (for example your CGM manufacturer's app) also writes glucose to Apple Health, you will see every reading twice in the Health app. To avoid this, turn off the Blood Glucose write permission for one of the apps in **Settings › Health › Data Access & Devices**.

!!! note

    Data in Apple Health stays on your iPhone and in your iCloud account according to your Apple settings. Other apps can read it only if you give them permission in the Health app.
