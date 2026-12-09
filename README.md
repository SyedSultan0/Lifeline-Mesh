<div align="center">

# 🛟 Lifeline Mesh

### When the internet goes down, people still need to reach help.

**An open-source emergency communication app for Android, extended from the open-source Knit mesh messenger.**
SOS alerts · Emergency SMS · Live location · Severity-based triage. No internet, no servers, no accounts.

![Open Source](https://img.shields.io/badge/OPEN%20SOURCE-100%25-brightgreen?style=for-the-badge)
![License](https://img.shields.io/badge/License-GPL--3.0--or--later-blue?style=for-the-badge)
![Platform](https://img.shields.io/badge/Android-10%2B-3DDC84?style=for-the-badge&logo=android&logoColor=white)

![Wi-Fi Aware](https://img.shields.io/badge/Wi--Fi-Aware-1F6FEB)
![Bluetooth LE](https://img.shields.io/badge/Bluetooth-LE-0082FC?logo=bluetooth&logoColor=white)
![Offline](https://img.shields.io/badge/Works-Fully%20Offline-orange)
![Serverless](https://img.shields.io/badge/Servers-None-lightgrey)

</div>

---

## 🔓 Open Source. Open Source. Open Source.

**This is an open-source project, built on an open-source project, released as open source.**

Lifeline Mesh is an **open-source enhancement** of **[Knit](https://github.com/getknit/knit)**, the free, open-source, offline mesh messenger created by the Knit developers. Knit is licensed under **GPL-3.0-or-later**, and so is this project. The full source code is public, free to use, free to study, and free to improve.

I took Knit's open-source mesh foundation and **expanded it into an emergency-response tool**. Everything under **"What I Built"** below is my own work, contributed back to the open-source ecosystem.

---

## 🚀 What I Built

Knit provides a powerful serverless mesh messenger. I extended it into a system designed for the worst moments, when people need to call for help and the network is gone.

| | Feature | What it does |
|---|---|---|
| 🆘 | **One-tap SOS alerts** | Broadcasts a distress signal across the mesh to every reachable device, with no internet or account needed |
| 📍 | **Live location sharing** | Attaches the sender's location to emergency alerts so responders know exactly where help is needed |
| 🚦 | **Severity levels** | Every request carries an urgency level, so critical situations stand out from routine ones |
| 📲 | **Emergency SMS** | Extends emergency alerts over SMS, so a call for help can reach people beyond the mesh when a cellular signal is available |

**The idea:** most messaging apps assume a network exists. Lifeline Mesh assumes it's gone.

---

## 🌍 Why This Matters

Floods, earthquakes, cyclones, power failures and crowded events all share one problem: **the moment people most need to communicate is the moment cell towers and internet fail.**

Lifeline Mesh turns ordinary Android phones into a **self-organising, infrastructure-free emergency network**. Phones relay messages directly to each other, hop by hop, so every additional device extends the reach of the network.

---

## 🕸️ How It Works

```
 📱 Phone A  ──────▶  📱 Phone B  ──────▶  📱 Phone C  ──────▶  🚑 Help
 sends SOS +          relays               relays               receives alert
 location +           (BLE + Wi-Fi         (BLE + Wi-Fi         with severity
 severity             Aware)               Aware)               and location
```

1. A user triggers an **SOS** and chooses a **severity level**.
2. The app attaches the device's **location** and broadcasts the alert.
3. Nearby phones **relay** it onward through the mesh, holding it until it can be delivered.
4. Anyone in range sees the emergency alert with its **severity and origin**.
5. Where cellular service is available, the alert can also go out by **emergency SMS**.

---

## 🧬 Built on Knit (inherited open-source foundation)

These capabilities come from the original open-source Knit project and make everything above possible:

- 📡 **Dual-radio mesh**: Wi-Fi Aware and Bluetooth LE running at the same time
- 🔁 **Store-and-forward relay**: messages wait and deliver when a recipient comes back into range
- 🔐 **End-to-end encryption**, with keys generated on-device
- 🛡️ **On-device content moderation**, running fully offline
- 🚫 **No Google Play Services, no accounts, no servers, no tracking**
- 📲 **Offline app sharing**: pass the app to a nearby phone without an app store

> Knit is the work of its original developers. Please [visit and support the original project](https://github.com/getknit/knit).

---

## ✨ Highlights

- 🌐 **100% offline**: device-to-device communication only
- ⚡ **Built for urgency**: SOS in one tap, severity visible at a glance
- 🔓 **Open source end to end**: extends a real community project under its original license
- 📱 **No SIM, data plan or sign-up needed** for mesh communication

---

## ⚙️ Getting Started

**Requirements**
- Android Studio (latest stable)
- A **physical** Android device running **Android 10 (API 29) or newer** with Wi-Fi Aware and/or Bluetooth LE. Emulators can't test radios.
- Two or more phones to see the mesh in action

**Run it**

```bash
git clone https://github.com/SyedSultan0/Lifeline-Mesh.git
cd KNIT-Offline-Emergency-Communication-Open-Source-enhancement-
```

Open the folder in Android Studio, let Gradle sync, then press **Run ▶** on a connected device. Install on a second phone to test relaying.

---

## Credits & Attribution

- **Original project:** [**Knit**](https://github.com/getknit/knit), copyright © 2026 Jeffrey Walter Mixon, licensed under **GPL-3.0-or-later**. All credit for the base mesh-messaging architecture goes to the original author and contributors.
- **Emergency-response extension** (SOS alerts, live location sharing, severity levels, emergency SMS): designed and implemented by [**Syed Sultan Mohiuddin Quadri**](https://github.com/SyedSultan0). This is a modified version of Knit; modifications made in December 2026.
- **Third-party components:** Knit bundles open-source libraries, on-device moderation models and data files under their own licenses (Apache-2.0, MIT, BSD, Unicode License). See [`THIRD-PARTY-NOTICES.md`](THIRD-PARTY-NOTICES.md) for the full list.

---

## 📄 License

This project is **open source** and licensed under the **GNU General Public License v3.0 or later (GPL-3.0-or-later)**, the same license as the original Knit project. See the [`LICENSE`](LICENSE) file for the full text.

---

<div align="center">

**Built by [Syed Sultan Mohiuddin Quadri](https://github.com/SyedSultan0)** · Hyderabad, India
*Applied AI and systems engineer: building software that keeps working when conditions don't.*

⭐ **Star this repo** if you believe emergency tools should be open source.

</div>
