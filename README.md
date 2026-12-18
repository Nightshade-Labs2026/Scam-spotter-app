<div align="center">

<!-- Header Banner / Stickers -->
<h1>🛡️ Scam &amp; Deepfake Spotter (2026 Edition)</h1>
<p><strong>Outsmart 2026’s AI-Powered Phishing, Voice Clones &amp; Digital Arrest Scams — One Swipe at a Time.</strong></p>

<p>
  <img src="https://img.shields.io/badge/Developed%20by-Nighthade%20Labs-0ea5e9?style=for-the-badge&logo=shield&logoColor=white" alt="Developed by Nighthade Labs" />
  <img src="https://img.shields.io/badge/Category-Open%20Innovation-6366f1?style=for-the-badge&logo=sparkles&logoColor=white" alt="Open Innovation" />
  <img src="https://img.shields.io/badge/Edition-2026-f43f5e?style=for-the-badge" alt="2026 Edition" />
</p>

<p>
  <img src="https://img.shields.io/badge/Tech-Pure%20HTML%20%2F%20JS-f7df1e?style=flat-square&logo=javascript&logoColor=black" alt="Pure JS" />
  <img src="https://img.shields.io/badge/Styling-Tailwind%20CSS-38bdf8?style=flat-square&logo=tailwindcss&logoColor=white" alt="Tailwind CSS" />
  <img src="https://img.shields.io/badge/Backend-Zero%20(Client--Side)-10b981?style=flat-square" alt="Zero Backend" />
  <img src="https://img.shields.io/badge/Storage-LocalStorage-a855f7?style=flat-square" alt="LocalStorage" />
  <img src="https://img.shields.io/badge/Scenarios-24%20Curated%20Cases-fb7185?style=flat-square" alt="24 Scenarios" />
  <img src="https://img.shields.io/badge/License-MIT-blue?style=flat-square" alt="MIT License" />
</p>

<!-- Quick Action Buttons -->
<p>
  <a href="#-live-features"><strong>✨ Features</strong></a> ·
  <a href="#-3-level-progression-system"><strong>🎮 3-Level System</strong></a> ·
  <a href="#-threat-coverage-report"><strong>📊 Threat Report</strong></a> ·
  <a href="#-architecture--state-machine"><strong>🧠 Architecture</strong></a> ·
  <a href="#-quick-start"><strong>🚀 Quick Start</strong></a>
</p>

</div>

---

## 📌 Overview

**Scam & Deepfake Spotter (2026 Edition)** is a fast, mobile-first, swipe-and-tap cybersecurity awareness game developed by **Nighthade Labs** under the **Open Innovation** category.

With AI-cloned voice notes, real-time deepfake video calls, homoglyph domain typos, and "ClickFix" browser malware dominating 2026 threat reports, users need **muscle memory**—not boring PDFs. This app puts players face-to-face with **24 realistic mock digital scenarios** across **3 escalating difficulty levels**, delivering instant forensic highlights directly inside the message.

---

## ✨ Live Features

| Feature | Description |
| :--- | :--- |
| 👆 **Swipe & Tap Controls** | Tinder-style card physics for touch & mouse (`← SCAM` / `→ SAFE`), plus big tactile buttons. |
| ⌨️ **Keyboard Shortcuts** | Power-user controls: `ArrowLeft` (Scam), `ArrowRight` (Safe), `Enter`/`Space` (Next Case). |
| 🔎 **Instant Red-Flag Forensics** | Highlights exact urgency traps, fake TLDs, homoglyph typos (`micros0ft`), and panic triggers in real time. |
| 🎙️ **AI Voice Waveform UI** | Animated audio transcript cards simulating spoofed voice notes, IVR calls, and deepfake meetings. |
| 🔥 **Streak & High Score Tracking** | Tracks live streaks, ranks your cyber instincts, and persists all-time best scores via `localStorage`. |
| 📤 **Shareable Cyber Score Card** | One-click clipboard copy generating a formatted **Street-Smart Cyber Score** badge for social sharing. |
| 🔒 **100% Privacy-First** | Pure client-side HTML/JS. Zero trackers, zero API calls, zero server data collection. |

---

## 🎮 3-Level Progression System

Players earn their way into harder tiers based on accuracy:

| Level | Tier Name | Scenarios | Unlock Requirement | Focus Areas |
| :---: | :--- | :---: | :---: | :--- |
| **LVL 1** | `Standard` | **12 Cases** | Starting Level | Urgent bank SMS, delivery typos, WhatsApp forwards, Digital Arrest IVR, valid OTPs |
| **LVL 2** | `Hard` | **7 Cases** | Score **≥ 9 / 12** (`75%`) in Level 1 | Executive Slack spear-phish, FASTag subdomain tricks, cloned voice notes, `.org` tax spoofs |
| **LVL 3** | `Ultra-Hard` | **5 Cases** | Score **≥ 5 / 7** (`71%`) in Level 2 | **ClickFix** (`Win+R`) malware, real-time deepfake Zoom calls, excessive OAuth consent phish |

### 🏆 Rank Badges
- **Grandmaster Sentinel 🛡️** — Reached Level 3 & scored ≥ 4/5 in Ultra-Hard
- **Ultra-Hard Challenger ⚡** — Unlocked and completed Level 3
- **Street-Smart Spotter 🔍** — Unlocked Level 2
- **Sharp Defender 👀** — Scored ≥ 75% overall
- **Rookie Surfer** — Great start! Replay to master the red flags

---

## 📊 Threat Coverage Report

Distribution of the **24 curated scenarios** by threat vector and verdict:

```text
Threat Vector Breakdown (24 Total Cases)
────────────────────────────────────────────────────────────
SMS & Messaging Phishing   ██████████░░  (6 cases)   25.0%
AI Voice / Deepfake Calls  ██████░░░░░░  (4 cases)   16.7%
Lookalike / Typo Domains   ██████░░░░░░  (4 cases)   16.7%
Legitimate / Safe Controls ████████████  (8 cases)   33.3%
ClickFix & OAuth Hijacking ███░░░░░░░░░  (2 cases)    8.3%
```

```text
Verdict Ratio
────────────────────────────────────────────────────────────
🚨 SCAM / THREAT : 16 cases (66.7%)  ████████████████░░░░░░░░
✅ SAFE / LEGIT  :  8 cases (33.3%)  ████████░░░░░░░░░░░░░░░░
```

---

## 🧠 Architecture & State Machine

The entire application runs inside a **single self-contained HTML file** (`scam_spotter_2026.html`) powered by a clean client-side state machine.

```mermaid
flowchart TD
    A[Intro Screen] -->|Start Assessment| B[Level 1: 12 Cases]
    B --> C{User Swipes / Taps}
    C -->|SCAM or SAFE| D[Instant Forensic Highlight + Flag Chips]
    D -->|Next Case| B
    B -->|Completed 12/12| E{Score >= 9/12?}
    E -->|Yes| F[Level 2 Unlocked Interstitial]
    E -->|No| Z[Final Results + Share Score]
    F --> G[Level 2: 7 Hard Cases]
    G -->|Completed 7/7| H{Score >= 5/7?}
    H -->|Yes| I[Level 3 Unlocked Interstitial]
    H -->|No| Z
    I --> J[Level 3: 5 Ultra-Hard Cases]
    J -->|Completed 5/5| Z
    Z -->|Save Best Score| LS[(localStorage)]
```

---

## 🚀 Quick Start

No build tools, Node.js, or package managers required!

1. **Clone or Download**
   ```bash
   git clone https://github.com/nighthade-labs/scam-spotter-2026.git
   cd scam-spotter-2026
   ```
2. **Run Locally**
   Simply double-click `scam_spotter_2026.html` to open it in any modern browser (Chrome, Edge, Safari, Firefox).
3. **Host Free (GitHub Pages / Netlify / Vercel)**
   Rename `scam_spotter_2026.html` to `index.html` and enable **GitHub Pages** under `Settings → Pages`.

---

## 🕹️ Controls Cheat Sheet

| Input Method | Mark as SCAM | Mark as SAFE | Next Case |
| :--- | :---: | :---: | :---: |
| **Touch / Mouse Drag** | Swipe **Left** | Swipe **Right** | Tap button |
| **On-Screen Buttons** | Tap **`SCAM`** | Tap **`SAFE`** | Tap **`Next Case`** |
| **Keyboard** | `←` Left Arrow | `→` Right Arrow | `Enter` / `Space` |

---

## 💾 Local Storage Specification

| Key | Type | Description |
| :--- | :--- | :--- |
| `nighthade_scam_spotter_2026_highscore` | `Integer (0–100)` | Stores the player's all-time highest overall percentage score locally on the device. |

---

## 🤝 Contributing (Open Innovation)

This project is released under the **Open Innovation** category to help communities stay ahead of evolving cyber threats. Contributions are welcome!

- **Add new 2026 scam scenarios** (QR quishing, fake AI customer support, passkey fatigue).
- **Translate scenarios** into regional languages (Hindi, Tamil, Telugu, Spanish, etc.).
- **Improve accessibility** (ARIA live regions for screen-reader verdict announcements).

1. Fork the repository
2. Create your feature branch (`git checkout -b feat/new-scenario`)
3. Commit your changes (`git commit -m 'Add QR quishing scenario'`)
4. Push to the branch (`git push origin feat/new-scenario`)
5. Open a Pull Request

---

## 📜 Attribution & License

<div align="center">

Developed with ❤️ by **Nighthade Labs**  
Submitted under the **Open Innovation** category

<img src="https://img.shields.io/badge/Stay%20Safe-Verify%20Before%20You%20Trust-10b981?style=for-the-badge" alt="Stay Safe" />

<sub>Released under the MIT License. All mock brands, numbers, and domains in this simulation are used strictly for educational cyber-safety awareness.</sub>

</div>
