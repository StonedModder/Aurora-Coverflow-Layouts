<!-- unleashedapi -->
<p align="center">
  <a href="https://unleashedapi.com/?utm_source=github&utm_medium=readme&utm_campaign=stonedmodder&utm_content=Aurora-Coverflow-Layouts">
    <img src="https://raw.githubusercontent.com/StonedModder/unleashedapi/main/assets/banner-slim.png" alt="UnleashedAPI — uncensored OpenAI-compatible AI API. Free to start." width="100%">
  </a><br>
  <a href="https://unleashedapi.com/?utm_source=github&utm_medium=readme&utm_campaign=stonedmodder&utm_content=Aurora-Coverflow-Layouts"><strong>UnleashedAPI</strong></a> — uncensored OpenAI-compatible models. Free to start, no prompt logging.
</p>

<div align="center">

![Aurora Coverflow Layouts](.github/assets/banner.svg)

# Aurora Coverflow Layouts

### CoverFlow layouts, skins & backgrounds for the **Aurora Dashboard** on modded Xbox 360

[![Downloads](https://img.shields.io/github/downloads/StonedModder/Aurora-Coverflow-Layouts/total?style=for-the-badge&logo=github&label=Downloads&color=107C10)](../../releases)
[![Latest Release](https://img.shields.io/github/v/release/StonedModder/Aurora-Coverflow-Layouts?style=for-the-badge&color=3ad13a)](../../releases/latest)
[![Platform](https://img.shields.io/badge/Platform-Xbox_360-107C10?style=for-the-badge&logo=xbox&logoColor=white)](https://en.wikipedia.org/wiki/Xbox_360)
[![Dashboard](https://img.shields.io/badge/Dashboard-Aurora-3ad13a?style=for-the-badge)](https://www.aurora.re/)
[![Layouts](https://img.shields.io/badge/CoverFlow_Layouts-47-blueviolet?style=for-the-badge)](Aurora/Media/Layouts)
[![Skins](https://img.shields.io/badge/Skins-76-16b0a8?style=for-the-badge)](Aurora/Skins)
[![PRs Welcome](https://img.shields.io/badge/PRs-Welcome-orange?style=for-the-badge)](#-contributing)

[**Follow on X**](https://x.com/StonedModder) • [**Layouts**](Aurora/Media/Layouts) • [**Skins**](Aurora/Skins) • [**Report an Issue**](../../issues)

</div>

---

## 📖 Overview

A curated pack of **CoverFlow layouts**, **skins (.xzp)**, and **backgrounds** for the [Aurora Dashboard](https://www.aurora.re/) on JTAG/RGH modified Xbox 360 consoles. Drop the `Aurora` folder onto your console, pick a layout or skin in the dashboard, and restyle your whole interface.

Contents:

| Category | Location | What it is |
|----------|----------|------------|
| 🌀 **CoverFlow Layouts** | [`Aurora/Media/Layouts`](Aurora/Media/Layouts) | `.cfljson` files that change how game covers scroll/arrange |
| 🎨 **Skins** | [`Aurora/Skins`](Aurora/Skins) | `.xzp` theme packs that restyle the dashboard |
| 🖼️ **Backgrounds** | [`Aurora/User/Backgrounds`](Aurora/User/Backgrounds) | Wallpapers (NXE, OG Xbox, Aura sets) |

---

## 🚀 Installation

1. **Clone** this repo (or download the ZIP from [Releases](../../releases)).
2. **Extract or FTP** the `Aurora` folder to where your Aurora install lives on the console.
3. **Overwrite** any files if prompted.
4. In Aurora → **(B) View → Theme** → choose your CoverFlow layout.

---

## 🎯 Usage

### Apply a CoverFlow layout

```
Aurora → (B) View → Theme → choose your CoverFlow Layout
```

### Apply the NXE CoverFlow (special setup)

```
Aurora → (B) View → Theme
   • Turn OFF Animation
   • Choose AuroraNXE CoverFlow Layout
   • Go to Skin → Status when Idle: Hide → choose CleanNXE Skin
   • Go to Display → Turn OFF Profile / Disc Panel   (optional)
   • Turn ON RSS Feed for NXE Stage                  (optional)
```

---

## 📁 Aurora File Structure

Place the unzipped `Aurora` folder at your Aurora root and overwrite. This pack only touches the highlighted folders:

```
Aurora/
├── Data/ Logs/
├── Media/
│   ├── Assets/ Effects/ Fonts/ Scripts/
│   └── Layouts/        ← CoverFlow layouts (.cfljson)   ★
├── Plugins/
├── Skins/              ← Skins (.xzp)                   ★
├── User/
│   ├── Backgrounds/    ← Wallpapers                     ★
│   ├── Icons/ Import/ Scripts/ Trainers/
├── Aurora.xex
├── live.json
└── nxeart
```

---

## 🎮 Aurora Controls

| Button | Action |
|--------|--------|
| **A** | Enter / Confirm / Launch |
| **B** | View Settings / Back |
| **X** | Browse / Search games · multi-select in file manager |
| **Y** | Game details · sync working dirs in file manager |
| **Start** | Settings |
| **Back** | System info / tools |
| **LB / RB** | Change content category |
| **LT / RT** | Scroll content (fast) |
| **Left Stick** | Scroll content (slow) |
| **Right Stick** | Peek left / right |
| **D-Pad** | Move left / right |

---

## 🤝 Contributing

Got previews of these CoverFlow layouts, or a layout/skin that's missing? **Open a pull request.**

Please keep the repo clean — **only Aurora content** (`.cfljson`, `.xzp`, background images) belongs here. No scripts, helper tools, or generated files.

---

<div align="center">

### Built for the Xbox 360 modding community

If this pack styled your dashboard, drop a ⭐ and follow for more.

[![Follow @StonedModder on X](https://img.shields.io/badge/Follow-@StonedModder-000000?style=for-the-badge&logo=x&logoColor=white)](https://x.com/StonedModder)

</div>
