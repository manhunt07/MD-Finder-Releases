# MD Finder 🛡️

**MD Finder** is a high-security device recovery and anti-theft solution designed for Android. It provides a robust set of remote-control tools that work even when data services are limited, ensuring you can always locate, secure, or wipe your device in an emergency.

---

## 🚀 Key Features

- **Live Telemetry:** Real-time monitoring of battery health, network carrier, screen state, and movement.
- **SMS Remote Engine:** Control your device from any other phone using secure, PIN-authorized SMS commands.
- **Tactical Siren:** Bypass system volume to trigger a maximum-decibel alarm to locate your device nearby.
- **Armed Lockdown:** Remotely lock your screen and arm an auto-wipe policy that triggers after 5 failed unlock attempts.
- **Critical Wipe:** Execute a complete factory reset via SMS to prevent unauthorized access to sensitive data.
- **Offline Fallback:** Intelligent location recovery using cached GPS data when active services are disabled.

---

## 📱 Emergency Command Guide

To control your device remotely, send an SMS to your number using the following format: `COMMAND [YourPIN]`

| Command | Action | Description |
| :--- | :--- | :--- |
| `HELP` | Get Guide | Returns this command list (No PIN required). |
| `LOCATION` | Track | Fetch coordinates, battery, carrier, and map link. |
| `SCREENLOCK` | Safe Lock | Instantly locks the screen without auto-wipe risk. |
| `ALARM` | Find | Triggers the max-volume tactical siren. |
| `ALARMSTOP` | Silence | Disarms and silences the active siren. |
| `ARMED-LOCK` | Secure | Locks screen and arms **Auto-Wipe** (5 attempts). |

---

## 🛡️ Security & Privacy

### AES-256 Encryption
All sensitive data, including your SMS Command PIN and Cloud authentication tokens, are stored using hardware-backed **AES-256-GCM** encryption via `EncryptedSharedPreferences`.

### Tanzania Law Compliance (PDPA)
MD Finder is built with strict adherence to the **Tanzania Personal Data Protection Act (2022)** and the **Cybercrimes Act (2015)**. We prioritize user consent and data integrity, ensuring that tracking telemetry is transmitted securely and only with explicit authorization.

---

## 🏗️ System Architecture

The "Flowless" design ensures immediate response between your device and the recovery gateway.

```mermaid
graph TD
    A[Sender Device] -- SMS Command --> B(MD Finder Engine)
    B -- PIN Auth Check --> C{Authorized?}
    C -- Yes --> D[Hardware Override]
    C -- No --> E[Drop Request]
    D -- Action --> F[GPS / Siren / Lock]
    F -- Multi-part SMS --> A
    B -- Heartbeat --> G((Shield Cloud))
    G -- MQTT Push --> B
```

---

## 🛠️ Technical Stack

- **UI:** Jetpack Compose (Material 3 "DeepTech" Theme)
- **Networking:** Retrofit 2.11.0 + OkHttp + Gson
- **Background:** WorkManager + Foreground Services
- **Security:** R8/ProGuard Hardening + Biometric/PIN Gates
- **Cloud:** MQTT Protocol for real-time command pushing

---

## 📥 Installation

1. Download the latest release from the [app/release/](app/release/) folder.
2. **Note:** you might have to temporarly pause play-protect services on installation
3. Complete the **System Protection Initialization** (Onboarding) to grant necessary permissions.
4. Set your **SMS Command PIN** in the settings drawer.
5. Keep the **MD Finder Active** notification visible to ensure persistent protection.

---
*© 2026 Manhunt Cybertech. Developed for ultimate device integrity.*
