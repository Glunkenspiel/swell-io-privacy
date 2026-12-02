# Privacy Policy for Swell I/O

**Effective Date:** December 1, 2026  
**Developer:** Glunkenspiel  
**Application:** Swell I/O (`com.glunkenspiel.swellio`) for Android Phone, Tablet, Wear OS, and Android TV  
**Live Policy URL:** [https://glunkenspiel.github.io/swell-io-privacy/](https://glunkenspiel.github.io/swell-io-privacy/)

## Summary

**Swell I/O does not collect, store, or sell any personal data.** All guided breathing audio synthesis, visuals, and haptics are generated locally in real time on your device.

## Information Collection and Use

- **No Account or Personal Information:** Swell I/O requires no account registration, login, email address, name, or contact details.
- **No Advertising or Analytics Trackers:** Swell I/O contains zero advertising networks, marketing SDKs, or behavioral analytics trackers.
- **Local Preferences Only:** Your chosen breathing pattern, pace, haptic strength, and visual preferences are saved solely on your device using standard Android `SharedPreferences`. Tapping **Reset defaults** in Settings or uninstalling the app deletes these local preferences immediately.
- **Optional Google Cast Audio (Local Wi‑Fi):** On Android phones and tablets, Swell I/O includes optional **Google Cast** support (`com.google.android.gms:play-services-cast-framework`) so you can stream live synthesized breathing soundscapes over your local Wi‑Fi network to Chromecast, Google Nest, or Cast-enabled speakers and TVs. Network access (`INTERNET`, `ACCESS_NETWORK_STATE`, `ACCESS_WIFI_STATE`) is used strictly to discover Cast receivers on your local network and stream live audio from your device to your chosen speaker. When using Google Cast, Google Play Services on your device operates under the [Google Privacy Policy](https://policies.google.com/privacy).

## Device Permissions

- **Foreground Service & Media Playback (`FOREGROUND_SERVICE`, `FOREGROUND_SERVICE_MEDIA_PLAYBACK`, `WAKE_LOCK`):** Keeps real-time guided breathing soundscapes, Google Cast sessions, and your sleep timer running smoothly when you lock your screen or rest with your eyes closed.
- **Local Network & Wi‑Fi (`INTERNET`, `ACCESS_NETWORK_STATE`, `ACCESS_WIFI_STATE` — Phone/Tablet build only):** Used solely for optional local-network Google Cast device discovery and live audio streaming.
- **Notifications (`POST_NOTIFICATIONS`):** Displays standard Android media playback controls (Pause, Resume, Next soundscape) while a breathing session is active.
- **Vibration (`VIBRATE`):** Drives optional somatic vibration swells and gentle pulses synchronized to your breathing rhythm.

## Children's Privacy

Swell I/O does not knowingly collect any personal information from children or users of any age.

## Contact

If you have any questions about this Privacy Policy, please contact Glunkenspiel via [https://github.com/Glunkenspiel](https://github.com/Glunkenspiel).
