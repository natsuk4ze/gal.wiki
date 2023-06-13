# Permissions

## Android

In `Android <23`, Write permissions to the gallery app are allowed by default.

In `Android >=23 && <29`, Writing to the gallery app requires the explicit statement `<uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE" />` in the _AndroidManifest.xml_.

In `Android >=29`, Write permissions to the gallery app are allowed by default.

## iOS

TODO