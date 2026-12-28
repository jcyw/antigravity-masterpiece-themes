<div align="center">

# Antigravity Masterpiece Themes

**퍼블릭 도메인 명화에서 영감을 받은 Antigravity 다크 UI 테마 플러그인 — 4종의 개별 명화 테마와 애니메이션 WebP 캐러셀 프리셋을 제공합니다.**

[![License: MIT](https://img.shields.io/badge/License-MIT-5CB8B2.svg)](LICENSE)
[![Themes: 5](https://img.shields.io/badge/Themes-5%20Dark%20Presets-64A8E0.svg)](#포함된-테마)
[![WCAG AA](https://img.shields.io/badge/Contrast-WCAG%20AA%2FAAA-7FC99B.svg)](#설계-원칙)

[English](README.md) · [简体中文](README.zh-CN.md) · [日本語](README.ja.md) · **한국어**

<br/>

![Antigravity Masterpiece Themes Banner](previews/banner.png)

</div>

---

## 주요 특징

- **4종의 큐레이션 명화 테마**: 반 고흐, 모네, 호쿠사이의 대표작에서 직접 추출한 컬러 팔레트와 구문 강조, 왜곡 없는 `16:9` 맞춤 배경화면을 제공합니다.
- **애니메이션 캐러셀 프리셋 (`Masterpiece Carousel`)**: Antigravity가 기본 지원하는 애니메이션 `.webp`를 활용해 Home과 Chat 화면에서 4점의 명화가 부드럽게 크로스페이드되며 순환합니다.
- **피로감 없는 가독성**: Home 화면은 원화의 질감을 선명하게 살리고, Chat 화면은 은은한 소프트 포커스와 상하 그라데이션 베일을 적용해 장시간 코딩과 독서에도 눈이 편안합니다 (`WCAG AA/AAA` 검증 완료).
- **반투명 글래스모피즘**: 반투명 사이드바·카드·입력창과 섬세한 테두리 라인으로 캔버스 위에 떠 있는 듯한 깊이감을 구현합니다.
- **절제된 마이크로 모션**: `Midnight Almond Blossom` 테마에는 읽기 영역 좌우 가장자리를 따라 천천히 흩날리는 순수 CSS SVG 꽃잎 효과가 포함되어 있습니다 (`prefers-reduced-motion` 지원).

---

## 포함된 테마

| 프리셋 | 원화 | 모드 | 특징 |
| :--- | :--- | :---: | :--- |
| **Midnight Almond Blossom · 暗夜杏花** | 빈센트 반 고흐 — *아몬드 꽃* (1890) | Dark | 딥 틸 `#0B171D`, 청록 `#5CB8B2`, 흩날리는 SVG 꽃잎 애니메이션 |
| **Twilight Water Lilies · 暮色睡莲** | 클로드 모네 — *수련* | Dark | 황혼 인디고 `#10101D`, 라벤더 `#A69BE8`, 세이지 그린 포인트 |
| **Midnight Great Wave · 浮世沧浪** | 가쓰시카 호쿠사이 — *가나가와 해변의 높은 파도 아래* (c. 1831) | Dark | 프러시안 블루 `#091321`, 우키요에 시안 `#64A8E0`, 한지 골드 |
| **Starry Night Rhône · 罗纳星夜** | 빈센트 반 고흐 — *론강의 별이 빛나는 밤* (1888) | Dark | 미드나잇 코발트 `#08111F`, 별빛 골드 `#E6C36A`, 천청색 |
| **Masterpiece Carousel · 名画轮播** | 4점 명화 크로스페이드 (애니메이션 WebP) | Dark | Home & Chat 자동 순환, 모든 작품에 어우러지는 갤러리 다크 팔레트 |

---

## 미리보기

### Midnight Almond Blossom · 暗夜杏花
![Midnight Almond Blossom Preview](previews/preview-almond.png)

### Twilight Water Lilies · 暮色睡莲
![Twilight Water Lilies Preview](previews/preview-lilies.png)

### Midnight Great Wave · 浮世沧浪
![Midnight Great Wave Preview](previews/preview-wave.png)

### Starry Night Rhône · 罗纳星夜
![Starry Night Rhone Preview](previews/preview-rhone.png)

---

## 설치 방법

Antigravity 글로벌 플러그인 디렉터리에 바로 클론하면 별도 빌드 없이 사용할 수 있습니다.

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

### 적용 방법
1. Antigravity의 **Plugins**에서 `antigravity-masterpiece-themes`를 활성화합니다.
2. **Themes** 목록 또는 **Settings > Appearance > Preset**에서 원하는 프리셋의 **Apply**를 클릭합니다.

---

## 설계 원칙 & 라이선스

- 모든 테마는 `WCAG AA/AAA` 명암비 기준을 충족합니다.
- 사용된 원화 4점은 모두 **퍼블릭 도메인(Public Domain)** 작품입니다.
- 플러그인 구성, 팔레트, SVG 애니메이션 및 문서는 [MIT License](LICENSE)를 따릅니다.
