<div align="center">

# Antigravity Masterpiece Themes（名画深色主题集）

**基于传世公版名画打造的 Antigravity 精选深色 UI 主题插件——内置 4 套独立油画/浮世绘主题 + 1 套动态 WebP 名画轮播主题。**

[![License: MIT](https://img.shields.io/badge/License-MIT-5CB8B2.svg)](LICENSE)
[![Themes: 5](https://img.shields.io/badge/Themes-5%20套深色主题-64A8E0.svg)](#包含主题)
[![WCAG AA](https://img.shields.io/badge/对比度-WCAG%20AA%2FAAA-7FC99B.svg)](#设计理念)

[English](README.md) · **简体中文** · [日本語](README.ja.md) · [한국어](README.ko.md)

<br/>

![Antigravity Masterpiece Themes Banner](previews/banner.png)

</div>

---

## 核心特性

- **4 套独立名画主题**：分别取自梵高、莫奈、葛饰北斋的经典名作，针对每幅画定制无变形 `16:9` 构图、色板与复古油画风代码高亮。
- **1 套动态轮播主题（`Masterpiece Carousel · 名画轮播`）**：基于 Antigravity 原生支持的动态 `.webp` 格式，在首页（Home）与聊天区（Chat）实现 4 幅名画平滑淡入淡出自动轮播。
- **极致可读性与防挡字设计**：首页保留清透的笔触与色彩质感；聊天区自动叠加柔和柔焦与自上而下的深色暗化渐变遮罩，全套色板通过 `WCAG AA/AAA` 对比度校验，长时间阅读与写代码不累眼。
- **半透明毛玻璃层次**：侧边栏、卡片与输入框采用低饱和半透明深色玻璃质感，搭配极细微光描边，悬浮于画布之上。
- **克制的微动效细节**：「暗夜杏花」主题在阅读区左右边缘内置纯 CSS SVG 飘落杏花瓣动效，不干扰点击与阅读，且自动遵循系统减少动态效果设置（`prefers-reduced-motion`）。
- **一条命令开箱即用**：仓库根目录即为标准 Antigravity 插件结构，无需编译打包。

---

## 包含主题

| 主题预设 | 灵感画作 | 模式 | 视觉特色 |
| :--- | :--- | :---: | :--- |
| **Midnight Almond Blossom · 暗夜杏花** | 梵高《盛开的杏花》(1890) | 深色 | 深海青黑 `#0B171D`、青绿 `#5CB8B2`、暖米白，附边缘飘落杏花瓣动效 |
| **Twilight Water Lilies · 暮色睡莲** | 莫奈《睡莲》 | 深色 | 暮紫靛蓝 `#10101D`、薰衣草紫 `#A69BE8`、苔绿与淡粉点缀 |
| **Midnight Great Wave · 浮世沧浪** | 葛饰北斋《神奈川冲浪里》(约 1831) | 深色 | 普鲁士靛蓝 `#091321`、浮世绘青蓝 `#64A8E0`、和纸暖金 |
| **Starry Night Rhône · 罗纳星夜** | 梵高《罗纳河上的星夜》(1888) | 深色 | 午夜钴蓝 `#08111F`、星光暖金 `#E6C36A`、星夜天青 |
| **Masterpiece Carousel · 名画轮播** | 4 幅名画平滑淡入淡出（动态 WebP） | 深色 | 首页与聊天区均自动轮播，搭配百搭的夜间美术馆深色色板 |

---

## 效果预览

### 暗夜杏花 · Midnight Almond Blossom
![暗夜杏花效果图](previews/preview-almond.png)

### 暮色睡莲 · Twilight Water Lilies
![暮色睡莲效果图](previews/preview-lilies.png)

### 浮世沧浪 · Midnight Great Wave
![浮世沧浪效果图](previews/preview-wave.png)

### 罗纳星夜 · Starry Night Rhône
![罗纳星夜效果图](previews/preview-rhone.png)

---

## 安装与使用

直接将本仓库克隆到 Antigravity 的全局插件目录即可：

### Windows (PowerShell)
```powershell
git clone https://github.com/jcyw/antigravity-masterpiece-themes.git `
  "$env:USERPROFILE\.gemini\config\plugins\antigravity-masterpiece-themes"
```

### macOS / Linux
```bash
git clone https://github.com/jcyw/antigravity-masterpiece-themes.git \
  ~/.gemini/config/plugins/antigravity-masterpiece-themes
```

### 启用步骤
1. 打开 Antigravity，进入 **插件（Plugins）** 页面，确认 `antigravity-masterpiece-themes` 已启用。
2. 在插件详情页的 **Themes** 列表或 **Settings > Appearance > Preset** 中，点击任意主题预设的 **Apply**（包括 **名画轮播**）。
3. 打开 **新建对话（Home）** 或任意历史对话（Chat）即可预览完整效果。

---

## 设计理念

- **WCAG AA/AAA 对比度校验**：正文与主按钮对比度均 `>= 4.5:1`，注释、链接与状态色均 `>= 3:1`。
- **构图不拉伸变形**：全部壁纸均按 `16:9` 原生比例聚焦裁切（杏花上枝、睡莲花丛、巨浪与富士山、星河与倒影）。
- **轻量化资源**：单张静态壁纸与动态轮播 WebP 均严格控制在 Antigravity 的 `4 MiB` 限制之内。

---

## 版权与开源协议

- 所有原始画作（《盛开的杏花》《睡莲》《神奈川冲浪里》《罗纳河上的星夜》）均属于 **公有领域（Public Domain）** 作品。
- 插件配置、色彩体系、SVG 动效与文档遵循 [MIT License](LICENSE) 开源。
