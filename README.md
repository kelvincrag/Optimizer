![Banner](https://telegra.ph/file/038f8df9ac34a005f1f31.jpg)
Fix your android battery drain by optimization.

# About Optimizer
When you updated or flashed your device, you probably used up a lot of battery power in the first three or four days. The Android system is the first in the list of systems consumed and has 30–40% of the use! This guide will help to eliminate this problem. Starting with Android version 6 and below, you should have seen a message from the system saying "Optimizing app xx from xx" when you flashed or installed new apps.

You can often watch how the Android system consumes energy more than other applications. This is the result of not allowing the system to optimize.
Because optimization was forced in Android 6 and earlier, and it became optional starting with Android 7 and higher, a new option was added to skip this step and optimise applications on the fly (JIT, Just-In-Time) while using applications.
At the same time, the initial optimization has not been deleted and only starts if the following conditions are met:

> the phone is connected to the charger,

> fully charged,

> turned on (the phone itself, not the screen),

> is not used,

> inactive (like after at least 30 minutes).

So if you dirty flash a lot, you might randomly experience longer app launch times after flashing a ROM, and the only apparent way to fix it was to do a clean flash.
I experienced this a few times and decided to investigate and saw that it had something to do with how dex2oat works after you dirty flash (it refuses to optimise properly).
What I found fixed the issue was to manually run dex2oat on everything after it booted into the system, and after it finished the process (which could take a super long time depending on how many apps you have), everything went back to its speedy state.
And it seems to improve idle drain (high battery usage by the system) because we're forcing tasks that can only run if certain conditions are met, but also sometimes happen unexpectedly while the phone is idle, causing huge idle drain usage. 

### How to:

## If you have root/magisk:

1. Open a terminal (e.g. Termux or another terminal app) and grant root access:

- **Android 7–13:**
  `su -c "cmd package bg-dexopt-job"`
- **Android 14+:**
  `su -c "pm art dexopt-packages -r bg-dexopt"`
- **Fallback / forced `speed-profile` compilation (if the command above returns `Failure` or finishes instantly):**
  `su -c "cmd package compile -m speed-profile -f -a"`

2. Wait until it completes by itself (on Android 10+ it displays `"Success"`, on Nougat–Pie it returns to a new prompt line).
![Screenshot](https://telegra.ph/file/7e75e1c0165d99efa87eb.jpg)

## If you don't have root:

> Prepping your phone - 
1. Navigate to settings
2. Go to **System > About Phone > Build number**
3. Tap on **Build Number** 7 times or until you see the *You are now a developer* toast message.
4. Now, Go back to **System > Advanced > Developer options > Enable USB Debugging**
5. Once enabled, Go to your PC

> Running command without script -
1. On your computer, enter the appropriate command in a console/terminal window (if using an on-device wireless ADB shell such as LADB, omit the `adb shell` prefix):

- **Android 7–13:**
  `adb shell cmd package bg-dexopt-job`
- **Android 14+:**
  `adb shell pm art dexopt-packages -r bg-dexopt`
- **Fallback / forced `speed-profile` compilation (if `bg-dexopt-job` returns `Failure` or finishes instantly):**
  `adb shell cmd package compile -m speed-profile -f -a`

If you don't have adb installed, either use the **[WebUSB browser runner](https://kelvincrag.github.io/Optimizer/webusb.html)** (no download needed), let `optimizer_script.bat` auto-download ADB, or grab Platform-Tools [here](https://developer.android.com/studio/releases/platform-tools).

### [Run in Browser (WebUSB)](https://kelvincrag.github.io/Optimizer/webusb.html)

## [Download Script](https://github.com/KelvinCrag/Optimizer/releases) [![Github All Releases](https://img.shields.io/github/downloads/kelvincrag/optimizer/total.svg)](https://github.com/KelvinCrag/Optimizer/releases)


## F.A.Q
1. **How do I install and use the script (or WebUSB)?**
> - **Browser (Any OS, no download):** Open [Optimizer WebUSB](https://kelvincrag.github.io/Optimizer/webusb.html) in Chrome or Edge, connect via USB, and click **Connect Android Device**.
> - **Windows:** Download `optimizer_script.bat` from [releases](https://github.com/KelvinCrag/Optimizer/releases) and double-click to run it from any folder. It finds `adb` automatically (or offers to download official Android SDK Platform-Tools on first run), detects your Android version, falls back on `Failure`, and avoids command typos.
> - **Linux / macOS:** Run the terminal commands listed above directly (or use WebUSB)—no script needed.

2. **Can I interrupt the process, and is the `Update_Device_Stats` error safe?**
> Yes. Disconnecting your phone safely aborts the process with no data loss. On non-rooted devices, an error mentioning `Android.permission.Update_Device_Stats` is harmless and safe to ignore (re-running usually clears it).

3. **What if `cmd package bg-dexopt-job` prints `Failure` or finishes instantly?**
> Some OEM updates (such as Samsung One UI patches) or thermal/battery limits cause `bg-dexopt-job` to return `Failure`, while Android 14+ uses ART Service (`pm art dexopt-packages -r bg-dexopt`) instead of the legacy path. In either case, run `adb shell cmd package compile -m speed-profile -f -a` (option `[2]` in `optimizer_script`). Samsung users can also use **Good Guardians → Galaxy App Booster**.

4. **How do I undo, remove, or disable this?**
> Nothing persistent is installed—it only triggers Android's built-in ART optimizer once. To clear compiled code and profiles back to system defaults, run `adb shell cmd package compile --reset -a` (and `adb shell pm art cleanup` on Android 14+, or use option `[3]` / `--reset` in `optimizer_script`), then reboot.

5. **Why is manual optimization useful, and what can I expect?**
> Compiling apps into device-specific machine code improves app launch speed, smoothness, and idle battery drain—especially after ROM updates, dirty flashes, or restoring apps.


Note: You can also do this optimization; after clean flash, after complete restore app from titanium backup/migrate or from Google (Play Store).


### Curious what the code does? See here: [https://android.googlesource.com/platform/frameworks/base.git/+/f7edab63d9358b9a4e0dbec3243f6db9f50a2bbe](https://android.googlesource.com/platform/frameworks/base.git/+/f7edab63d9358b9a4e0dbec3243f6db9f50a2bbe)

credit : 
- Android communities
- Mobiosolutions for banner inspiration 

