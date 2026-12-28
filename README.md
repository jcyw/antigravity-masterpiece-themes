<div align="center">

# Antigravity Masterpiece Themes

**Curated dark UI themes for Antigravity inspired by timeless public-domain masterpieces — including an animated WebP Masterpiece Carousel.**

[![License: MIT](https://img.shields.io/badge/License-MIT-5CB8B2.svg)](LICENSE)
[![Themes: 5](https://img.shields.io/badge/Themes-5%20Dark%20Presets-64A8E0.svg)](#themes-included)
[![WCAG AA](https://img.shields.io/badge/Contrast-WCAG%20AA%2FAAA-7FC99B.svg)](#design-principles)

**English** · [简体中文](README.zh-CN.md) · [日本語](README.ja.md) · [한국어](README.ko.md)

<br/>

![Antigravity Masterpiece Themes Banner](previews/banner.png)

</div>

---

## Highlights

- **4 Curated Masterpiece Themes** — Each theme pairs a custom-cropped, color-graded Home & Chat wallpaper with a harmonious dark palette and syntax highlighting extracted directly from the painting.
- **1 Animated Carousel Preset (`Masterpiece Carousel`)** — Cycles smoothly through all 4 masterpieces using native animated `.webp` crossfades for both Home and Chat views.
- **Zero-Fatigue Readability** — Home wallpapers keep crisp oil-painting/woodblock texture at the top; Chat wallpapers add subtle soft focus and a deep vertical gradient veil so long reading and coding sessions stay effortless (`WCAG AA/AAA` verified).
- **Translucent Glassmorphism** — Semi-transparent sidebars, cards, and composers with delicate hairline borders let the UI float over the canvas.
- **Subtle Micro-Motion** — `Midnight Almond Blossom` includes a pure-CSS SVG drifting almond-petal overlay along the reading margins (honors `prefers-reduced-motion: reduce`).
- **One-Command Install** — Repository root is a ready-to-use Antigravity plugin bundle. No build step required.

---

## Themes Included

| Preset | Artwork | Mode | Highlights |
| :--- | :--- | :---: | :--- |
| **Midnight Almond Blossom · 暗夜杏花** | Vincent van Gogh — *Almond Blossom* (1890) | Dark | Deep teal-black `#0B171D`, celadon `#5CB8B2`, warm ivory, drifting SVG almond petals |
| **Twilight Water Lilies · 暮色睡莲** | Claude Monet — *Water Lilies* | Dark | Twilight plum-indigo `#10101D`, lavender `#A69BE8`, mossy sage & blush accents |
| **Midnight Great Wave · 浮世沧浪** | Katsushika Hokusai — *The Great Wave off Kanagawa* (c. 1831) | Dark | Prussian indigo `#091321`, ukiyo-e cerulean `#64A8E0`, warm washi gold |
| **Starry Night Rhône · 罗纳星夜** | Vincent van Gogh — *Starry Night Over the Rhône* (1888) | Dark | Midnight cobalt `#08111F`, starlight gold `#E6C36A`, celestial cyan |
| **Masterpiece Carousel · 名画轮播** | All 4 paintings (Animated WebP) | Dark | Smooth crossfade slideshow on Home & Chat with a universal nocturnal gallery palette |

---

## Gallery Previews

### Midnight Almond Blossom · 暗夜杏花
![Midnight Almond Blossom Preview](previews/preview-almond.png)

### Twilight Water Lilies · 暮色睡莲
![Twilight Water Lilies Preview](previews/preview-lilies.png)

### Midnight Great Wave · 浮世沧浪
![Midnight Great Wave Preview](previews/preview-wave.png)

### Starry Night Rhône · 罗纳星夜
![Starry Night Rhone Preview](previews/preview-rhone.png)

---

## Installation

Clone this repository directly into your global Antigravity plugins directory:

### macOS / Linux
```bash
git clone https://github.com/jcyw/antigravity-masterpiece-themes.git \
  ~/.gemini/config/plugins/antigravity-masterpiece-themes
```

### Windows (PowerShell)
```powershell
git clone https://github.com/jcyw/antigravity-masterpiece-themes.git `
  "$env:USERPROFILE\.gemini\config\plugins\antigravity-masterpiece-themes"
```

### Applying a Theme
1. Open Antigravity and go to **Plugins** (or **Settings > Appearance > Preset**).
2. Ensure **antigravity-masterpiece-themes** is enabled.
3. Click **Apply** on any of the 5 theme presets (including **Masterpiece Carousel**).
4. Open **New Chat** (Home) or any conversation (Chat) to enjoy the wallpapers.

---

## Design Principles

- **WCAG AA/AAA Verified**: Every theme enforces `>= 4.5:1` contrast for body prose and primary controls, and `>= 3:1` for code comments, links, and status accents.
- **No Distortion**: All wallpapers are framed natively in `16:9` with focal-point anchoring (upper almond branches, water-lily cluster, wave crest + Mt. Fuji, starry sky + river reflections).
- **Lightweight Assets**: Static wallpapers and animated WebP carousels stay well within Antigravity's `4 MiB` per-asset limit.

---

## Artwork Attribution & License

- All source artworks (*Almond Blossom*, *Water Lilies*, *The Great Wave off Kanagawa*, and *Starry Night Over the Rhône*) are in the **Public Domain**.
- Plugin code, theme palettes, SVG animations, and documentation are licensed under the [MIT License](LICENSE).
