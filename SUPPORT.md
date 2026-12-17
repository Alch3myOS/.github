# Getting help with Alch3myOS

1. **Read your phone's install page** on [alch3myos.github.io](https://alch3myos.github.io): most
   problems after flashing come from a skipped step there.
2. **Ask in the Telegram group**: [t.me/Alch3myDiscussion](https://t.me/Alch3myDiscussion). Say your
   phone, your build and what you tried.
3. **Found a bug?** Open an issue with the **Bug report** form on the repo it belongs to (not sure
   which? use [Alch3myOS/android](https://github.com/Alch3myOS/android/issues)) and attach a log.

## Taking a log

With USB debugging on (Settings → System → Developer options) and `adb` on your computer:

```sh
adb logcat -b all -d > logcat.txt      # right after the bug happens
adb bugreport bugreport.zip            # for crashes, reboots and battery problems
```

Attach the file to your issue. A bug report holds personal data (accounts, apps, Wi-Fi names), so
send it privately to the maintainer of your phone if you'd rather not post it publicly.

## Before you report

- Update to the newest build for your phone: it may already be fixed.
- Try it without root modules, custom kernels or other mods.
- Updates come from **Settings → System → System update**.
