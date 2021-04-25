If you're experiencing sync issues, Foreground provides general log output that can help narrow down the cause. Sometimes these may not be enough, however, and you'll need to capture more detailed logs. Here's how you can get the full sync logs from Foreground:

1. Install `adb` (https://developer.android.com/studio/command-line/adb)
2. Enable USB debugging on your device (https://developer.android.com/studio/debug/dev-options#enable)
3. Connect your device to your computer
4. Run the following in a terminal: `adb logcat sync:V *:S`

That command should output what's coming back from the taskserver on sync. If you're sending these logs, be sure to remove personal data in the logs (names, etc); you can replace them with something else.