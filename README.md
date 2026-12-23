# AutoStudio for Android Auto

**AutoStudio** (`com.lite.autostudio`) is a car-ready dashboard, web browser, YouTube player, and analogue speedometer cluster built for **Android Auto** screens.

> **Latest Release:** Download `AutoStudio.apk` from the [**Releases**](https://github.com/workinghub40344/AutoStudio/releases/latest) page.

---

## Features
- **Car-Ready Web & YouTube Player:** Smooth playback on your car head unit with improved YouTube quality popup scrolling.
- **Dedicated Analogue Speedometer Cluster:** Real car-style `0–240 km/h` analogue dial with animated needle, redline zone, and live trip telemetry (`MAX SPEED`, `TRIP DIST`, `BATTERY`, `NETWORK`, `GPS SIGNAL`, `TIME`).
- **Floating Bottom Navigation Bar:** Easy-to-tap Home, Back, and `🏎 Speed` switcher centered for car touchscreens.

---

## Important: Why Normal APK Install Doesn't Show in Android Auto
Unlike media-only apps (like music players), **AutoStudio** uses Android Auto's **`CarAppService` (`template`)** to render a full custom screen on your car display.  
On **Android 14, 15, and 16**, Android Auto **hides any `CarAppService` app** unless its installer package is **`com.android.vending` (Google Play Store)** — even if *Unknown Sources* is enabled in Android Auto.

- Installing directly from your File Manager or WhatsApp will **NOT** show AutoStudio in Android Auto.
- Standard KingInstaller **without Shizuku/Root** also fails on Android 14–16.

Follow **Method 1 (No PC)** or **Method 2 (With PC)** below so Android Auto recognizes AutoStudio properly.

---

## Step-by-Step Installation Guide

### Step 1: Download the APK
1. Open the [**Releases**](https://github.com/workinghub40344/AutoStudio/releases/latest) page.
2. Download **`AutoStudio.apk`** to your phone (or PC).

---

### Step 2: Install with Play Store (`com.android.vending`) Installer Tag

#### Method 1: Without PC (Using Shizuku + Install with Options) — *Recommended*
1. Install **Shizuku** from Google Play Store (or GitHub) and **Install with Options** (by Zacharee) from GitHub.
2. Enable **Developer Options** on your phone (`Settings > About phone > Tap Build number 7 times`).
3. Enable **Wireless debugging** inside `Settings > Developer options`.
4. Open **Shizuku** -> tap **Pairing** -> enter the 6-digit Wireless Debugging pairing code -> tap **Start** so Shizuku shows *"Shizuku is running"*.
5. Open **Install with Options** and grant it permission when Shizuku asks.
6. In **Install with Options**:
   - Tap **Choose Files** and select **`AutoStudio.apk`**.
   - Scroll to **Installer Package** / **Set Installer** and set it to:
     ```text
     com.android.vending
     ```
   - Enable **Replace Existing** (if updating) and **Allow Downgrade** (optional).
   - Tap **Install**.

*(Alternative: If you use **KingInstaller v2.5+**, switch its install mode to **Shizuku** or **Root** before installing `AutoStudio.apk`.)*

---

#### Method 2: With PC / Laptop (Using ADB)
1. Enable **USB Debugging** on your phone (`Settings > Developer options > USB debugging`) and connect it to your PC via USB.
2. Run this command in Terminal / PowerShell:
   ```bash
   adb install -r -d -i com.android.vending AutoStudio.apk
   ```
3. You should see `Success`.

---

### Step 3: Enable Unknown Sources in Android Auto
1. On your phone, open **Settings** -> search for **Android Auto** (or open the Android Auto app).
2. Scroll down to **Version** (Version and permission info) and **tap it 10 times** until it asks *"Allow development settings?"* -> tap **OK**.
3. Tap the **3-dot menu (⋮)** in the top-right corner -> **Developer settings**.
4. Scroll down and **check ✅ `Unknown sources`**.
5. *(Optional)* Set **Application mode** to **Developer**.

---

### Step 4: Verify Before Connecting to Your Car
1. Open the **AutoStudio** app on your phone once and grant requested permissions (**Location** for live GPS speedometer, **Notifications**, etc.).
2. Check **Settings > Android Auto > Customize launcher** on your phone — **AutoStudio** should now appear in the app list!
3. Connect your phone to your car via USB or Wireless Android Auto and launch **AutoStudio** from the car screen.

---

## How to Use AutoStudio in the Car
- **Home / Dashboard:** Open websites, YouTube, or bookmarks directly on your car display.
- **Analogue Speedometer Cluster:** Tap the **`🏎 Speed`** button on the bottom navigation bar (or `🏎 Speed Cluster` on the dashboard) to switch to the clean full-screen speedometer + mobile telemetry view.
- **YouTube Quality:** Tap the settings gear in YouTube and scroll inside the quality popup to pick your preferred resolution.

---

## Troubleshooting
- **AutoStudio not showing in Android Auto launcher?**
  - Verify it was installed with `com.android.vending` as installer (re-run **Method 1** or **Method 2** — normal File Manager installs will be hidden by Android Auto).
  - Verify **Unknown sources** is checked inside **Android Auto > Developer settings**.
  - Force stop **Android Auto** on your phone (`Settings > Apps > Android Auto > Force stop`) and reconnect.
- **Speedometer shows `0 km/h`?**
  - Ensure **Location (GPS)** permission is granted to AutoStudio and phone Location/GPS is turned ON.
