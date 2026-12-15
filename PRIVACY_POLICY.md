# Privacy Policy for Aurelia

**Last Updated:** December 15, 2026

This Privacy Policy explains how **Aurelia** ("the App") handles information when you use the Android application.

## 1. Overview

Aurelia is designed to operate primarily on your device. We do not require you to create an account, we do not serve third-party advertisements, and we do not sell or rent your personal information.

## 2. Information & Permissions Used by Aurelia

### A. Audio & Microphone Permission (`RECORD_AUDIO` — Optional)
Aurelia requests the `RECORD_AUDIO` permission **only** if you choose to enable:
- **Live Spectrum / Beat Sensing (Android Visualizer API)** for real-time Simple ML beat tracking and spectrum visualization.
- **Adapt to Noise (Ambient Sensing)** to measure background room noise levels.

All audio analysis occurs **strictly in real time on your device**. Aurelia **never records, saves, transmits, or shares** voice audio, microphone recordings, or music streams to any external server. You can decline or revoke this permission at any time in your Android system settings.

### B. Local Audio Files, AutoEQ Imports & Settings
- When you import local audio tracks or AutoEQ `ParametricEQ.txt` files, Aurelia uses Android's system file picker (Storage Access Framework) to read only the files you explicitly select.
- Your equalizer curves, custom presets, per-device output preferences, and optional hearing calibration curves are stored **locally on your device** (using Android DataStore).

### C. Producer Sound Profile Web Search (Optional)
If you use the **Search Web** feature in Simple ML mode to look up a music producer or mixing engineer:
- Aurelia sends the **producer name you entered** and your **general audio output category** (for example, wireless earbuds, car audio, or wired headphones) to **Firebase AI Logic (Google Gemini API)** with Google Search grounding in order to generate a matching 10-band EQ profile.
- **Firebase App Check** is used solely to verify app authenticity and prevent abuse of the backend service.
- These search requests do not include your personal identity, contacts, or audio recordings. Data processed by Google Firebase / Gemini is handled in accordance with the [Google Privacy Policy](https://policies.google.com/privacy) and [Firebase Privacy and Security terms](https://firebase.google.com/support/privacy).

### D. Audio Routing (`MODIFY_AUDIO_SETTINGS`)
Aurelia uses Android's standard audio settings permission locally to detect connected audio outputs (such as headphones, Bluetooth earbuds, car audio, or USB DACs) and apply your equalizer and DSP processing settings.

## 3. Data Retention & Deletion

- All presets, EQ curves, and app preferences remain solely on your device. You can delete them at any time by clearing the app's storage in Android Settings or uninstalling Aurelia.
- Producer web search queries are processed transiently to return your requested sound profile and are not stored in any user account database operated by Aurelia.

## 4. Third-Party Services

Aurelia uses the following Google services strictly for the optional Producer Web Search feature and backend protection:
- **Firebase AI Logic (Gemini API)**
- **Firebase App Check**

Aurelia does not include third-party advertising SDKs or data brokers.

## 5. Children's Privacy

Aurelia does not knowingly collect personal information from children under 13 (or the applicable age of digital consent in your region).

## 6. Changes to This Policy

We may update this Privacy Policy if Aurelia's features change. Any updates will be reflected by updating the "Last Updated" date at the top of this page.

## 7. Contact

If you have any questions about this Privacy Policy or Aurelia's data practices, please contact the developer at:

**Email:** melonheadnic7@gmail.com
