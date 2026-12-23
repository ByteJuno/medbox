# MedBox · 药盒

[简体中文](README.md) | **English**

A minimalist **medication tracking + scheduled reminder** Android app with **home-screen widgets** (tested for Xiaomi HyperOS / MIUI and OPPO ColorOS launchers).
Purely local storage — no network access, no cloud upload, no account; your data stays strictly on your device.

Built as a lightweight tool for yourself or elderly family members: add your daily medications, get an alarm when it's time, and tap **Take** directly from the notification shade or home-screen widget to log a dose.

## Download & Install

Download the latest `medbox-v*.apk` from [**Releases**](https://github.com/ByteJuno/medbox/releases/latest), transfer it to your phone, and tap to install (enable **Install unknown apps** when prompted).

Requirements: Android 8.0 (API 26) or higher. End-to-end verified on Pixel 8 / Android 16 (including adding widgets, logging doses, and dark mode).

## Screenshots

| Home-Screen Widgets (Light) | Home-Screen Widgets (Dark) |
|---|---|
| ![Widgets Light](screenshots/3-widgets.png) | ![Widgets Dark](screenshots/4-widgets-dark.png) |

| Empty State | Scheduled Reminder |
|---|---|
| ![Today Empty](screenshots/1-today-empty.png) | ![Reminder](screenshots/2-reminder.png) |

## Features

**In-App**

- **Today** — Lists today's scheduled doses in chronological order with one-tap **Taken / Skip / Undo**, plus a `2 / 4 completed` progress summary and progress bar at the top.
- **Medications** — Add, edit, and delete medications; each medication supports multiple daily reminder times (e.g., `08:00` / `13:00` / `20:00`).
- **On-Time Reminders** — Uses `AlarmManager` exact alarms + high-priority notifications; **tap "Taken" directly in the notification shade** to record a dose.
- **Auto-Recovery After Reboot** — Automatically reschedules alarms after device reboots or app updates.
- **History** — 7-day and 30-day completion rates with expandable daily dose logs.

**Home-Screen Widgets**

| Widget | Size | Contents |
|---|---|---|
| **Today's Meds** | 4×2 (resizable) | Date + completion progress + remaining doses for today, each with its own **Take** button — **log doses without opening the app** |
| **Next Dose** | 2×2 | `2/4` completion count + progress bar + next scheduled time/medication + **a single Take button, also usable without opening the app** |

- Both widgets support one-tap check-in: 4×2 shows all pending doses at once; 2×2 focuses on the very next dose.
- Tapping the date, counter, or medication name opens the app (the check-in button has an independent touch target so it never collides with launching the app).
- Resizing **Today's Meds** taller automatically displays more rows (up to 4 rows).
- **Instant refresh** whenever data changes (whether logged inside the app, from a notification, or from either widget).
- Automatic midnight refresh via an internal 00:00 alarm, backed by a 30-minute fallback refresh.
- Automatically adapts to system Light / Dark mode.

### How to Add Widgets

- **Xiaomi HyperOS / MIUI**: Long-press an empty area on the home screen → **Widgets** (bottom-left) → **All** (top-right) or search for **药盒 / MedBox** → drag the widget onto the home screen.
- **OPPO ColorOS**: Long-press an empty area on the home screen → **Widgets / Cards** → find **药盒 / MedBox** → drag onto the home screen.
- **Stock Android / Pixel**: Long-press the home screen → **Widgets** → **MedBox**.

> Both Xiaomi and OPPO launchers recognize standard Android AppWidgets natively — no extra companion package is needed.

## Two Required Steps After Installing

Otherwise reminders may fail to fire (a yellow banner on the **Today** screen reminds you if either is missing):

1. Allow **Notifications** (prompted on first launch on Android 13+).
2. Go to **Settings → Apps → MedBox → Alarms & reminders → Allow** (may default to off on Android 12+).

On Chinese OEM ROMs (Xiaomi / Huawei / OPPO / vivo), also allow **Auto-start**, **Background activity**, and **Unrestricted battery usage (Ignore battery optimizations)** — otherwise the OS will kill scheduled alarms (a common limitation across all reminder apps on these ROMs).

## Building from Source

Requirements: JDK 17+, Android SDK Platform 36, Gradle 8.13 (AGP 8.13.0 / Kotlin 2.2.21 / Compose BOM 2025.12.01).

```bash
# Create local.properties at the project root with your SDK path
# Windows example: sdk.dir=D\:\\Android\\Sdk

./gradlew :app:assembleDebug        # Linux / macOS
gradlew.bat :app:assembleDebug      # Windows
```

Or open the directory directly in Android Studio.

> `android.overridePathCheck=true` is enabled in `gradle.properties` so AGP does not reject project paths containing non-ASCII characters.

## Project Structure

```text
app/src/main/java/com/medbox/
├── MainActivity.kt          Entry point: initialization and notification permission prompt
├── Store.kt                 Data layer: medications + logs serialized as JSON in filesDir/medbox.json
├── Reminders.kt             Alarm scheduling, notifications, ReminderReceiver / BootReceiver
├── Widgets.kt               AppWidgets: RemoteViews builder, check-in broadcast, height-adaptive rows
└── ui/
    ├── Theme.kt             Material 3 color scheme (teal + light gray, with dark theme)
    ├── App.kt               Bottom 3-tab navigation and shared UI components
    ├── TodayScreen.kt       Today's check-in list and permission warnings
    ├── MedsScreen.kt        Medication list and delete confirmation
    ├── HistoryScreen.kt     Completion-rate stats and per-day breakdown
    └── MedEditorDialog.kt   Add/edit medication dialog + time picker

app/src/main/res/
├── layout/widget_today.xml          4×2 widget layout (4 fixed rows toggled by height)
├── layout/widget_summary.xml        2×2 widget layout
├── xml/widget_today_info.xml        Widget metadata (size, preview, resize mode)
├── xml/widget_summary_info.xml
└── drawable/widget_*                Rounded cards, button backgrounds, progress bar, preview drawables
```

Technical highlights:

- **Kotlin + Jetpack Compose + Material 3**, `minSdk 26` / `targetSdk 36`, zero third-party dependencies beyond AndroidX.
- **Storage** uses handwritten `org.json` serialization into a single JSON file — no Room or `kotlinx-serialization`.
- **Reminders** use `AlarmManager.setExactAndAllowWhileIdle` (falling back to `setAndAllowWhileIdle` when exact-alarm permission is not granted), automatically scheduling the next day once fired; `BootReceiver` reschedules on `BOOT_COMPLETED` / `MY_PACKAGE_REPLACED`.
- Requests only 4 permissions: `POST_NOTIFICATIONS`, `SCHEDULE_EXACT_ALARM`, `RECEIVE_BOOT_COMPLETED`, and `VIBRATE`.

### Widget Implementation Notes (OEM Launcher Compatibility)

| Pitfall | Workaround |
|---|---|
| Collection widgets (`ListView` / `GridView`) behave unreliably on MIUI and ColorOS | Avoided completely — uses **4 fixed rows in XML** toggled with `setViewVisibility` |
| OEM themes override default `Button` styling | Uses `TextView` with custom rounded drawables instead of `Button` |
| Some launchers ignore `previewLayout` (Android 12+ only) | Provides a vector `previewImage` fallback for older launchers |
| Inconsistent launcher grid cell sizing | Computes `minWidth` / `minHeight` as `70dp × cells − 30dp` alongside `targetCellWidth` / `targetCellHeight` for 4×2 and 2×2 |
| Crowded layout when users resize vertically | Reads `OPTION_APPWIDGET_MIN_HEIGHT` to dynamically show 1–4 rows |
| Parent container clicks hijacking button clicks | Only the header date/counter launches the app; check-in buttons have separate non-overlapping hit targets |
| Stale yesterday data after midnight | Internal midnight alarm triggers a refresh, with a 30-minute `updatePeriodMillis` fallback |

## Known Limitations

- Local-only storage; migrating to another phone currently requires manually copying `/data/data/com.medbox/files/medbox.json` (no UI export yet).
- Expected dose counts are calculated from each medication's creation date; changing dose times does not retroactively adjust past statistics.
- Widgets only support **Mark as taken** (open the app to **Skip** or **Undo**).
- The 2×2 widget's button always logs the single "next" dose; if multiple medications share a time slot, tap once per medication.
- No inventory tracking, family sharing, or CSV export yet.

## FAQ

**Widget shows "Can't load widget"?**
After installing a newer APK over an older version, some launchers (Pixel Launcher, ColorOS, etc.) temporarily cache stale resources from the old APK. Remove and re-add the widget, or reboot your phone — this is a launcher cache quirk rather than an app crash.

**Tapping the widget does nothing?**
Chinese OEM ROMs require granting **Auto-start / Background activity** so widget broadcast intents are not blocked. Also verify the app is not frozen by the OS.

## Roadmap

- [x] Home-screen widgets (4×2 check-in + 2×2 summary, Xiaomi / OPPO launcher compatible)
- [ ] Stock count & refill reminders
- [ ] Export CSV (for doctor visits)
- [ ] JSON backup / restore
- [ ] Multi-device sync

## Version History

- **v0.3.0** — Redesigned the 2×2 widget as **Next Dose** with direct check-in; updated preview drawables; expanded FAQ for launcher cache issues.
- **v0.2.0** — Added two home-screen widgets, dark-mode theming, direct widget check-in, and automatic midnight refresh.
- **v0.1.0** — Initial release: today's check-in, medication management, exact alarm reminders, and dose history stats.

## License

[MIT + NO CLAUDE License (MITNC-1.0)](LICENSE). Intended solely for personal logging and reminders; this app does not provide medical advice — always follow your doctor's instructions.
