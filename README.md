# AutoStudio for Android Auto

**AutoStudio** (`com.lite.autostudio`) is a car-ready OEM-style instrument cluster, app launcher, web browser, and YouTube player built for **Android Auto** screens.

> **Latest Release (`v2.0.0`):** Download `AutoStudio.apk` from the [**Releases**](https://github.com/workinghub40344/AutoStudio/releases/latest) page.

---

## Screenshots

### Android Auto (Car Screen)
| OEM Instrument Cluster & MID | Car App Launcher (Real Icons) |
| :---: | :---: |
| ![AutoStudio Instrument Cluster](screenshots/car_cluster.jpg) | ![AutoStudio Car Apps Launcher](screenshots/car_apps.jpg) |

### Phone Companion App
| Drive | Library | Settings |
| :---: | :---: | :---: |
| <img src="screenshots/phone_drive.png" width="240" alt="Drive Tab" /> | <img src="screenshots/phone_library.png" width="240" alt="Library Tab" /> | <img src="screenshots/phone_settings.png" width="240" alt="Settings Tab" /> |

---

## What's New in v2.0.0
- **Full Android Auto / OEM Redesign:** Clean OLED obsidian palette across both Car and Phone companion UI (`Drive`, `Library`, `Settings`).
- **Real Full-Color App Icons:** Crisp vector brand icons on the 3-column Car launcher (**YouTube**, **Google**, **JioSaavn**, **Windy**, **Wikipedia**, **Lofi Beats**, **Radio Mirchi**, **Browser**, **Cluster**) plus automatic favicon loading for custom bookmarks.
- **OEM Analog Speedometer & Unified MID Cluster:** Matte dark `0–240 km/h` dial with classic red-orange needle (zero overlap with dial digits), redline zone, digital clock, live signal bars, charging battery indicator, `Max speed`, `Trip distance`, and `GPS status`.
- **Smooth YouTube Quality Popup Scrolling:** Fixed scrolling inside YouTube mobile & desktop quality/settings bottom sheets (including fullscreen playback) with proper `overflow-y` CSS, Shadow DOM traversal, accumulated scroll deltas, and momentum fling.
- **Overlap-Free Car Dock & Corner Clearance:** Floating center dock pill (`Cluster`, `Apps`, `Back`, Keyboard, Reload) and proper clearance around Android Auto's floating app-grid corner button.

---

## Features
- **Car-Ready Web & YouTube Player:** Smooth browsing and YouTube playback on your head unit with built-in ad & tracker blocking and scrollable quality popups.
- **Dedicated Analogue Speedometer Cluster:** Real car-style `0–240 km/h` analogue dial with animated needle, redline zone, and unified trip computer MID.
- **3-Column Car App Launcher:** Instant access to YouTube, Google, JioSaavn, Windy, Wikipedia, live radio streams, and custom bookmarks with real icons.
- **Phone Companion App:** Send URLs or YouTube searches straight to the car screen, manage bookmarks/radio streams, customize screen scale/DPI, User-Agent, and accent color.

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
4. Scroll down and **check `Unknown sources`**.
5. *(Optional)* Set **Application mode** to **Developer**.

---

### Step 4: Verify Before Connecting to Your Car
1. Open the **AutoStudio** app on your phone once and grant requested permissions (**Location** for live GPS speedometer, **Notifications**, etc.).
2. Check **Settings > Android Auto > Customize launcher** on your phone — **AutoStudio** should now appear in the app list!
3. Connect your phone to your car via USB or Wireless Android Auto and launch **AutoStudio** from the car screen.

---

## How to Use AutoStudio in the Car
- **Apps Launcher:** Tap **YouTube**, **Google**, **JioSaavn**, **Windy**, **Wikipedia**, **Lofi Beats**, **Radio Mirchi**, or any custom bookmark from the car icon grid.
- **Analogue Speedometer Cluster:** Tap **Cluster** on the top bar or floating dock pill to switch to the full-screen `0–240 km/h` speedometer + unified MID trip computer.
- **Browser & YouTube:** Tap **Browser** to browse full-screen; tap **Settings → Quality** in YouTube and scroll smoothly inside the popup to choose your resolution.

---

## Troubleshooting
- **AutoStudio not showing in Android Auto launcher?**
  - Verify it was installed with `com.android.vending` as installer (re-run **Method 1** or **Method 2** — normal File Manager installs will be hidden by Android Auto).
  - Verify **Unknown sources** is checked inside **Android Auto > Developer settings**.
  - Force stop **Android Auto** on your phone (`Settings > Apps > Android Auto > Force stop`) and reconnect.
- **Speedometer shows `0 km/h`?**
  - Ensure **Location (GPS)** permission is granted to AutoStudio and phone Location/GPS is turned ON.
