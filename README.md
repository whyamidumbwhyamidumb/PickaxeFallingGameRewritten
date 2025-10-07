# 🎮 Falling Pickaxe

![Python](https://img.shields.io/badge/Python-3.x-blue?logo=python\&logoColor=white) ![License](https://img.shields.io/badge/License-MIT-green) ![YouTube](https://img.shields.io/badge/YouTube-Support-red?logo=youtube\&logoColor=white) ![Stars](https://img.shields.io/github/stars/whyamidumbwhyamidumb/PickaxeFallingGameRewritten?style=social)

**Falling Pickaxe** is an **interactive, fast-paced mining arcade game** designed for streamers. Smash blocks, trigger TNT, collect ores, and let your viewers control the game via live chat commands!

Perfect for YouTube streamers, content creators, and anyone who loves **audience-driven, chaotic fun**.

---

## 📹 Gameplay Video

[![Watch Video](https://img.youtube.com/vi/gcjeidHWEb4/0.jpg)](https://www.youtube.com/watch?v=gcjeidHWEb4)

Experience the chaos of falling pickaxes, explosive MegaTNTs, and viewer-triggered events in real time!

---

## 📋 Table of Contents

1. [Before You Stream](#⚠️-before-you-stream)
2. [Installation & Quick Start](#🚀-installation--quick-start)
3. [Manual Setup](#🛠-manual-setup-advanced)
4. [Optional YouTube Integration](#⚙️-optional-configuration)
5. [Chat Commands](#💬-available-chat-commands)
6. [MegaTNT Spawning](#💥-megatnt-spawning)
7. [Streamer Tips](#📝-tips-for-streamers)
8. [Feature Highlights](#🌟-feature-highlights)
9. [Screenshots](#🖼-screenshots)
10. [Contributing](#💡-contributing)
11. [Inspiration & Credits](#🌟-inspiration--external-contributors)
12. [SEO / Extra Description](#📝-seo--extra-description)

---

## ⚠️ Before You Stream

If you stream this game on YouTube, **please credit the creator**. This ensures the project continues to grow and supporters can find the original content.

**Original Creator (Vycdev):**

```
Falling Pickaxe game by Vycdev
YouTube: https://www.youtube.com/@vycdev
GitHub: https://github.com/vycdev/falling-pickaxe
```

**Rewritten Version (StarGalaxyTobias):**

```
Falling Pickaxe game by StarGalaxyTobias
YouTube: https://www.youtube.com/@SGTMinecraft
GitHub: https://github.com/whyamidumbwhyamidumb/PickaxeFallingGameRewritten/
```

💖 Support the project via:

* [YouTube Super Thanks](https://www.youtube.com/watch?v=gcjeidHWEb4)
* [Patreon](https://patreon.com/vycdev?utm_medium=unknown&utm_source=join_link&utm_campaign=creatorshare_creator&utm_content=copyLink)

> Giving credit encourages further development and community support.

---

## 🚀 Installation & Quick Start

*Tutorial video: [Watch here](https://youtu.be/aFrvoFE7r_g)*

### Quick Start (Recommended)

**Windows:**

```powershell
./scripts/run.ps1
```

**Linux/macOS:**

```bash
chmod +x ./scripts/run.sh
./scripts/run.sh
```

**Automatic Script Features:**

* Creates Python virtual environment if missing
* Installs all required dependencies
* Launches the game with automatic crash recovery
* Exits cleanly when closing the game window

> Perfect for unattended streams and long livestreams.

---

## 🛠 Manual Setup (Advanced)

1. Install **Python 3.x** ([Official Link](http://python.org/downloads/))
2. Create and activate virtual environment:

```bash
python -m venv .venv
# Windows:
.venv\Scripts\activate
# Linux/macOS:
source .venv/bin/activate
```

3. Install dependencies:

```bash
pip install -r requirements.txt
```

4. Run the game:

```bash
python ./src/main.py
```

> Manual setup is ideal if you want **full control** over Python, packages, or debugging.

---

## ⚙️ Optional YouTube Integration

Enable live chat commands, MegaTNT, and automatic subscriber detection:

1. Copy `default.config.json` → `config.json`
2. Create a **Google API Key**
3. Enable **YouTube Data API v3**
4. Enter credentials in `config.json`
5. Set your **YouTube channel ID** and **livestream ID**
6. Customize settings: polling frequency, spawn intervals, visuals

> Disable integration by setting `"CHAT_CONTROL": false`.

---

## 💬 Available Chat Commands

Viewers can interact in real time:

```
tnt
fast
slow
big
wood
stone
iron
gold
diamond
netherite
```

> Commands allow viewers to **influence gameplay**, increasing engagement and stream interactivity.

---

## 💥 MegaTNT Spawning

MegaTNT adds **chaotic fun** to the game:

* New subscribers add `"New Subscriber"` to the `mega_tnt_queue`
* Queue processed every `QUEUES_POP_INTERVAL_SECONDS`
* Polling frequency: `YT_POLL_INTERVAL_SECONDS`
* Requirements: `"CHAT_CONTROL": true`, valid `live_chat_id` & `CHANNEL_ID`
* Manual spawn: press **M**
* MegaTNT effects: large explosion radius, 4s detonation, strong camera shake

> Optional: modify code to display actual subscriber usernames.

---

## 📝 Tips for Streamers

* Host **subscriber challenges** and donation-triggered events
* Adjust **spawn intervals**, block sizes, and commands for variety
* Combine with **stream overlays and alerts** for professional presentation
* Use MegaTNT **strategically** to create excitement without overwhelming gameplay

---

## 🌟 Feature Highlights

* 🔴 **Live Chat Integration** – Let viewers control the game
* 💥 **Explosive Visuals** – Stunning physics, particles, and animations
* 🏆 **Community Challenges** – Subscriber and donation events
* 💰 **Monetization Friendly** – Super Chats, donations, sponsorships
* ⚡ **Automatic Crash Recovery** – No missed moments
* 🕹 **Manual & Automated Play** – Flexible for different setups
* 🛠 **Customizable Configurations** – Change settings easily

---

## 🖼 Screenshots / GIFs

<div align="center">
  <img src="https://i.imgur.com/2k4xklQ.png" width="45%" alt="Gameplay Screenshot 1">
  <img src="https://i.imgur.com/LiH4ZQx.png" width="45%" alt="Gameplay Screenshot 2">
</div>

<div align="center">
  <img src="https://i.imgur.com/8kXxXfg.gif" width="60%" alt="Gameplay GIF">
</div>

---

## 💡 Contributing

All contributions are welcome:

* Bug fixes 🐛
* Code refactoring ⚡
* New features ✨
* Suggestions 💡

Open an **issue** or **pull request**, I’ll review ASAP.

> Supporting via subscriptions, Patreon, or YouTube also helps sustain development.

---

## 🌟 Inspiration & External Contributors

Inspired by [Petyr](https://www.youtube.com/@petyrguardian) and other YouTubers who created their own Falling Pickaxe versions.

**External Contributors:**

* [Iklzzz](https://www.youtube.com/@Iklzzz)

---

## 📝 SEO / Extra Description

**Falling Pickaxe: Interactive Mining Arcade Game for Streamers – Explosive Action & Viewer Engagement!**

Step into **Falling Pickaxe**, a **viewer-driven mining arcade game**:

* 🔴 Live Chat Integration – Let your audience control gameplay
* 💥 Explosive Physics & Visuals – TNT, blocks, and particles
* 💰 Monetization – Super Chats, donations, and challenges
* 🏆 Community Fun – Subscriber competitions & donation-triggered events

Transform your channel into an **interactive, chaotic, high-energy arcade experience** with **Falling Pickaxe**!

---

✅ **Ready for your next-level YouTube stream?** Start now and make your channel interactive like never before!

Do you want me to make that version next?
