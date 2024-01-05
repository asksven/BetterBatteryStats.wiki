Commands used to grant permissions (for easier copy & paste into console):

```
adb -d shell pm grant com.asksven.betterbatterystats android.permission.BATTERY_STATS
adb -d shell pm grant com.asksven.betterbatterystats android.permission.DUMP
adb -d shell pm grant com.asksven.betterbatterystats android.permission.PACKAGE_USAGE_STATS
```

```
adb -d shell settings put global hidden_api_policy 1
```