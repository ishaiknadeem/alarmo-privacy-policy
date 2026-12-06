# Privacy Policy for Alarmo

**Effective Date:** December 6, 2026  
**App Name:** Alarmo  
**Package Name:** `app.alarmo.mission`  
**Developer Contact:** ishaiknadeem@gmail.com

---

## 1. Overview

Alarmo ("the App") is an offline-first alarm clock application designed to help users wake up using interactive dismissal missions (Quick Math, Shake Phone, Pattern Grid, and Type Phrase).

We respect your privacy. **Alarmo does not collect, store on external servers, sell, or share any personal data.**

---

## 2. Data We Collect and Store

- **No Personal Information:** Alarmo does not require an account, login, name, email address, phone number, or location.
- **No Analytics or Advertising SDKs:** Alarmo contains no third-party analytics, crash-tracking, or advertising networks.
- **Local Device Storage Only:** Your alarm times, repeat days, enabled states, and chosen dismissal mission type are stored **exclusively on your device** (using local app storage and Android `SharedPreferences`). Uninstalling the App removes this local data.

---

## 3. Device Permissions and Sensors

Alarmo requests only the permissions required for core alarm clock functionality:

- **Notifications (`POST_NOTIFICATIONS`):** Used to display active ringing alarm alerts.
- **Exact Alarms (`SCHEDULE_EXACT_ALARM`, `USE_EXACT_ALARM`):** Used to trigger alarms accurately at your scheduled times, including when the app is closed or in the background.
- **Full-Screen Notifications (`USE_FULL_SCREEN_INTENT`):** Used to display the dismissal mission screen over your lock screen when an alarm rings.
- **Foreground Service & Audio Playback (`FOREGROUND_SERVICE`, `FOREGROUND_SERVICE_MEDIA_PLAYBACK`):** Used to ring the alarm audio stream continuously until the dismissal mission is completed.
- **Wake Lock, Vibration & Boot Completed (`WAKE_LOCK`, `VIBRATE`, `RECEIVE_BOOT_COMPLETED`):** Used to wake the screen, vibrate during an active alarm, and reschedule your saved alarms automatically after your phone restarts.
- **Accelerometer / Motion Sensor:** Accessed **locally in real time only** while the **Shake Phone** mission screen is active to count physical shakes. Motion readings are never saved, logged, or transmitted off your device.

---

## 4. Third-Party Sharing

Because Alarmo does not collect or transmit user data off your device, **zero user data is shared with third parties**.

---

## 5. Children's Privacy

Alarmo does not knowingly collect any personal information from anyone, including children under the age of 13.

---

## 6. Changes to This Privacy Policy

We may update this Privacy Policy if new features are added in future versions of the App. Any updates will be posted at this URL with an updated effective date.

---

## 7. Contact Us

If you have any questions about this Privacy Policy, contact us at:  
**Email:** ishaiknadeem@gmail.com
