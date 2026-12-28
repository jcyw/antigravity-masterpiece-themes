<div align="center">

# Antigravity Masterpiece Themes

**世界の名画（パブリックドメイン）に着想を得た Antigravity 用ダーク UI テーマプラグイン。4 種類の独立テーマに加え、アニメーション WebP による名画カルーセルを収録。**

[![License: MIT](https://img.shields.io/badge/License-MIT-5CB8B2.svg)](LICENSE)
[![Themes: 5](https://img.shields.io/badge/Themes-5%20Dark%20Presets-64A8E0.svg)](#収録テーマ)
[![WCAG AA](https://img.shields.io/badge/Contrast-WCAG%20AA%2FAAA-7FC99B.svg)](#設計ポリシー)

[English](README.md) · [简体中文](README.zh-CN.md) · **日本語** · [한국어](README.ko.md)

<br/>

![Antigravity Masterpiece Themes Banner](previews/banner.png)

</div>

---

## 主な特徴

- **4 つの名画テーマ**：ゴッホ、モネ、葛飾北斎の名作から色調・シンタックスハイライトを抽出し、`16:9` で歪みなくトリミングした専用壁紙を同梱。
- **名画カルーセル（`Masterpiece Carousel`）**：Antigravity がネイティブ対応するアニメーション `.webp` を活用し、Home / Chat の両画面で 4 作品を滑らかにクロスフェード再生。
- **高い視認性と目の疲れ軽減**：Home では筆致の美しさを活かし、Chat では控えめなソフトフォーカスと上下グラデーションで長時間の読書・コーディングでも文字がくっきり読めます（`WCAG AA/AAA` 準拠）。
- **グラスモーフィズム UI**：半透明のサイドバー・カード・入力欄と繊細なボーダーが、絵画の上に浮かぶような質感を実現。
- **控えめなマイクロアニメーション**：「Midnight Almond Blossom」では、左右の余白を静かに舞い落ちる純 CSS SVG のアーモンド花びら演出を搭載（`prefers-reduced-motion` 対応）。

---

## 収録テーマ

| プリセット | 原画 | モード | 特徴 |
| :--- | :--- | :---: | :--- |
| **Midnight Almond Blossom · 暗夜杏花** | ゴッホ《花咲くアーモンドの木の枝》(1890) | Dark | 深海ティール `#0B171D`・青緑 `#5CB8B2`・花びら SVG アニメーション |
| **Twilight Water Lilies · 暮色睡莲** | モネ《睡蓮》 | Dark | 黄昏のインディゴ `#10101D`・ラベンダー `#A69BE8`・セージグリーン |
| **Midnight Great Wave · 浮世沧浪** | 葛飾北斎《神奈川沖浪裏》(1831頃) | Dark | プルシアンブルー `#091321`・浮世絵シアン `#64A8E0`・和紙ゴールド |
| **Starry Night Rhône · 罗纳星夜** | ゴッホ《ローヌ川の星月夜》(1888) | Dark | ミッドナイトコバルト `#08111F`・星明かりゴールド `#E6C36A` |
| **Masterpiece Carousel · 名画轮播** | 全 4 作品のクロスフェード（アニメ WebP） | Dark | Home / Chat ともに自動切替、どの絵画にも調和するギャラリー配色 |

---

## プレビュー

### Midnight Almond Blossom · 暗夜杏花
![Midnight Almond Blossom Preview](previews/preview-almond.png)

### Twilight Water Lilies · 暮色睡莲
![Twilight Water Lilies Preview](previews/preview-lilies.png)

### Midnight Great Wave · 浮世沧浪
![Midnight Great Wave Preview](previews/preview-wave.png)

### Starry Night Rhône · 罗纳星夜
![Starry Night Rhone Preview](previews/preview-rhone.png)

---

## インストール方法

Antigravity のグローバルプラグインディレクトリへ直接クローンするだけで利用できます。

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

### 適用手順
1. Antigravity の **Plugins** で `antigravity-masterpiece-themes` を有効化します。
2. **Themes** または **Settings > Appearance > Preset** からお好みのテーマの **Apply** をクリックします。

---

## 設計ポリシー & ライセンス

- 全テーマで `WCAG AA/AAA` コントラスト基準を検証済みです。
- 使用している原画 4 点はすべて **パブリックドメイン** 作品です。
- プラグイン設定・配色・SVG・ドキュメントは [MIT License](LICENSE) で公開しています。
