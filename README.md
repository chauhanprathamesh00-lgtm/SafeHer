# 🛡️ SafeHer — Personal Safety Companion (India)

**SafeHer** is a production-grade, mobile-first personal safety web application engineered specifically for women across India. It features a bright, attractive neo-glassmorphism aesthetic, vivid jewel-toned action cards, high-energy Rose-Crimson SOS accents, and an authentic **Discreet Calculator Camouflage** that launches by default.

---

## ⚡ Zero-Setup Quick Start

SafeHer runs **immediately in any modern web browser** with **zero installation, zero dependencies, and zero backend configuration**.

1. Navigate to the directory:
   ```
   C:\Users\hp5cd\.gemini\antigravity\scratch\safeher\
   ```
2. Double-click or open **`index.html`** directly in Chrome, Edge, Safari, Brave, or Firefox.
3. **Discreet Calculator Mode Launch**: The app opens directly into a fully functioning dark-mode smartphone calculator.
4. **Secret Unlock**: Type **`112=`** (or tap **`• Safe Mode`** in the top left) to unlock the full SafeHer dashboard!

---

## 🔒 1. Discreet Calculator Mode (Default on Launch)

To ensure maximum safety and privacy when someone might be watching:
- **Default Interface**: On every page open or refresh, SafeHer presents a dark-mode calculator.
- **Robust Math Engine**: Supports addition, subtraction, multiplication, division, percentages (`%`), sign inversion (`+/-`), decimals, clear (`C` / `AC`), and backspace (`DEL`).
- **Edge-Case Hardened**: Zero crashes on division by zero (shows `"Cannot divide by 0"`), repeated operators, or multiple decimals.
- **Secret Vault Trigger**: Entering **`112=`** triggers a smooth unlocking sequence and transitions to the main safety dashboard.
- **Instant Camouflage Lock**: Tap the calculator icon in the top header anytime to instantly lock back into Calculator mode. All active alarms, sirens, and call sounds are automatically terminated upon locking.

---

## 🌸 2. Vibrant & Attractive Color System

SafeHer defaults to a bright, lively, and attractive color scheme with 1-click dynamic theme switching:

1. 🌸 **Radiant Rose & Coral (Default — Bright & Vibrant)**:
   - Soft blush & lilac mist backdrop (`#FFF1F4` to `#F8EEFC`).
   - Frosted crystal glass cards with subtle rose ambient glow.
   - Electric Rose-Coral (`#FF144D` to `#FF6B6B`) SOS beacon with dynamic pulsing radar rings.
   - High-contrast typography with a colorful gradient hero headline: *"You deserve to feel safe."*

2. 🌅 **Golden Sunset Aura (Warm, Bright & Energetic)**:
   - Golden peach, warm sunrise amber, and vivid magenta accents.

3. 🌑 **Midnight Obsidian (Dark Chic)**:
   - Deep plum-obsidian dark mode for night-time comfort.

> 💡 **Quick Switch:** Tap the 🎨 **Palette icon** in the top header to cycle through themes instantly, or choose your favorite in the **Settings** modal!

---

## 🌟 3. Core Safety Features & Reliability Specs

### 🚨 TAB 1 — SOS Distress Beacon
- **Central SOS Trigger**: High-impact glowing Rose-Crimson button (`#FF2A5F`) with 2 animated pulsing radar rings.
- **Dual Trigger Modes**: Tap immediately or press & hold for 1.2 seconds with a circular SVG progress indicator.
- **Smart Geolocation with Graceful Fallback**:
  - Attempts high-accuracy GPS positioning (`navigator.geolocation.getCurrentPosition` with a 5-second timeout).
  - Automatically falls back to **Approximate Location (Fallback)** if location permissions are denied or unavailable (e.g. desktop PCs).
- **Anti-Spam Debounce**: 3-second lockout cooldown prevents duplicate requests if rapidly double-clicked.
- **Make.com Webhook Dispatch**: Automatically dispatches a structured JSON payload to your custom Webhook URL, treating HTTP 200–299 and plain-text "Accepted" as confirmed deliveries.
- **Emergency Action Relay**: One-tap shortcuts for WhatsApp live location broadcast, direct SMS, and instant calls to your emergency contact or 112 National Police.

### 📞 TAB 2 — Lifelike Fake Call Simulator
- Designed for uncomfortable situations (e.g., being followed, suspicious cabs, or dark streets).
- **Scheduled Triggers**: Call Immediately, In 10 Seconds, In 30 Seconds, or In 1 Minute.
- **Zero-Glitch Audio Engine**: Ringtone oscillators and voice audio are immediately stopped and reset (`currentTime = 0`) upon Decline, End Call, tab switch, or Calculator lock—even after 100+ repeated triggers.
- **Embedded Hindi Audio Playback**:
  - Automatically plays Papa's voice recording:
    > *"अरे कहाँ हो तुम? मैं बस मेन गेट के बाहर ही खड़ा हूँ। गाड़ी यहीं सामने पार्क की है। फोन मत काटना, लाइन पर रहो। मैं बस दो मिनट में आ रहा हूँ।"*
  - Includes a real-time animated audio waveform and subtitles to help you respond naturally (*"Haan Papa, main bas bahar nikal rahi hoon..."*).
- **Custom Audio Uploader**: Upload your own `.mp3` or `.wav` file, automatically converted to Base64 and safely persisted in storage.

### 🔊 TAB 3 — Acoustic Siren & Visual Strobe Deterrent
- **High-Decibel Siren**: Dual-tone police wail synthesized via the browser's native Web Audio API (sweeping 850Hz – 1350Hz), operating 100% offline with zero external audio assets.
- **Visual Strobe Flasher**: High-frequency strobe effect to disorient aggressors in dark environments and signal bystanders.
- **Maximum Panic Alarm**: Triggers both siren and strobe simultaneously. Automatically stops upon switching tabs or locking into Calculator mode.

### 🇮🇳 TAB 4 — India Helplines & Safe Spaces
- **Direct Dial Hotlines**:
  - **112** — National Emergency Response System (Police, Fire, Ambulance)
  - **1091** — Women Police Helpline
  - **181** — Women in Distress / NCW Helpline
  - **1090** — Women Power Line (Anti-Stalking & Harassment)
  - **108** — Free Emergency Ambulance
- **Nearby Safe Space Finder**: Instant Google Maps queries for Police Stations, 24/7 Hospitals, 24-Hour Pharmacies, and Metro Stations.
- **Legal Rights Guide**: Highlights crucial Indian legal protections (Zero FIR rights, prohibition of night arrests for women, etc.).

### ⏱️ TAB 5 — "Walk With Me" Journey Tracker
- Set your route and duration (5 min, 15 min, 30 min, 45 min).
- Real-time countdown timer with clean `setInterval` lifecycle management to prevent timer drift.
- **Auto-SOS Expiry Protection**: Automatically initiates the SOS beacon if you do not check in before the timer hits 00:00.
- One-tap WhatsApp trip sharing with live ETA.

---

## 🔗 Make.com Webhook Configuration

### Default Configuration
You can pre-configure your Webhook URL directly in `index.html` at the top of the script:
```javascript
const DEFAULT_WEBHOOK_URL = "https://hook.eu1.make.com/your-custom-webhook-id";
```
Or simply open **Settings** inside the app (top right gear icon), paste your URL, and click **Test Webhook**.
