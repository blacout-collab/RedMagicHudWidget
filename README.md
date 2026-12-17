# REDMAGIC HUD Launcher (Android / Kotlin + Jetpack Compose)

A full replacement **Android Home Screen Launcher** (`CATEGORY_HOME`) styled after RedMagic 12 Pro / RedMagic OS 11.5:
- **Zero widget limits:** real inline typing directly inside Notes & Tasks on your home screen.
- **Custom RedMagic Icon Styles:** switch live between **HUD** (dark chamfered frames), **NEON** (accent-glowing rims), and **MONO** (stealth grayscale icon filter) right from the top bar.
- **Full Searchable App Drawer:** loads every installed app on your phone via `PackageManager`.
- **Live Analogue Clock + Open-Meteo Weather** (no API key needed; default coordinates set to Hulhumalé, Maldives).
- **1-at-a-Time AI Wire & Local News** carousels with `‹ / ›` arrows + tap-to-open.
- **Gemini Agent Shortcut Bar** + persistent bottom RedMagic dock (Phone, Messages, Drawer, Browser, Settings).

## Auto-Build APK on GitHub Actions (Zero Android Studio)
1. Upload this folder to a new GitHub repo (making sure `.github/workflows/build-apk.yml` is included).
2. Open the **Actions** tab → wait ~3 minutes for **Build RedMagic HUD Launcher APK** to turn green.
3. Download **`redmagic-hud-launcher-apk`**, unzip it, and tap **`app-debug.apk`** on your phone to install.
4. Press the **Home** button → select **REDMAGIC HUD Launcher** → **Always**!
