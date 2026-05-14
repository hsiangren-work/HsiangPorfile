# 祥人 · 網頁樣式規範 (Style Guide)

> 根據 `profile.html` 整理，供 AI 撰寫後續網頁時統一遵循。

---

## 1. 基礎設定

```css
* { box-sizing: border-box; margin: 0; padding: 0; }
html { scroll-behavior: smooth; }
```

- 語言：`lang="zh-TW"`
- 字元集：`UTF-8`
- Viewport：`width=device-width, initial-scale=1.0`

---

## 2. 色彩系統

| 用途 | 色票 | 說明 |
|------|------|------|
| 頁面背景 | `#070711` | 極深靛黑，幾乎純黑 |
| 卡片背景 | `rgba(255,255,255,0.025–0.03)` | 極淡白色疊層 |
| Alt Section 背景 | `rgba(255,255,255,0.02)` | 與主背景微微區分 |
| 主色 / 強調色 | `#06b6d4` (Cyan-500) | 連結、標籤、hover、icon、數字 |
| 主色 Hover | `#22d3ee` (Cyan-400) | 按鈕 hover 狀態 |
| 主色深色透明 | `rgba(6,182,212,0.08–0.15)` | 卡片背景、border、glow |
| 漸層 | `linear-gradient(135deg, #06b6d4, #3b82f6)` | Hero 標題漸層文字 |
| 主要文字 | `#e5e7eb` | body 基礎文字 |
| 標題文字 | `#fff` | 所有 h1/h2/h3 |
| 次要文字 | `#9ca3af` | 描述段落、說明文字 |
| 弱化文字 | `#6b7280` | label、note、footer |
| 最弱文字 | `#4b5563` | footer 版權文字 |
| 強調高亮 | `#67e8f9` | 特殊強調語句（Cyan-300） |
| 邊框（預設）| `rgba(255,255,255,0.06–0.07)` | 卡片、分隔線 |
| 邊框（hover）| `rgba(6,182,212,0.4–0.5)` | hover 時發光邊框 |
| Selection | `rgba(6,182,212,0.3)` | 文字選取反白色 |

**Tech Card 專屬顏色（四種）：**

| 類別 | 背景 | 邊框 | Dot |
|------|------|------|-----|
| 高效能底層 | `rgba(168,85,247,0.08)` | `rgba(168,85,247,0.25)` | `#a855f7` |
| 跨平台視覺 | `rgba(6,182,212,0.08)` | `rgba(6,182,212,0.25)` | `#06b6d4` |
| 資料庫後端 | `rgba(34,197,94,0.08)` | `rgba(34,197,94,0.25)` | `#22c55e` |
| 開發工具 | `rgba(249,115,22,0.08)` | `rgba(249,115,22,0.25)` | `#f97316` |

---

## 3. 字型

```css
font-family: 'Noto Sans TC', -apple-system, sans-serif;
```

- Google Fonts 載入：`Noto Sans TC` wght `300;400;500;700;900`
- 所有 button/input 必須手動設定 `font-family: inherit;`

**字重慣例：**

| 字重 | 用途 |
|------|------|
| 900 | Hero 大標題、Logo、數字強調 |
| 800 | Section 標題 |
| 700 | 卡片標題、按鈕主要文字 |
| 500 | 副標籤、次要強調、按鈕次要文字 |
| 400 | 一般內文 |
| 300 | 未使用（保留） |

**字級慣例：**

| 元素 | 字級 |
|------|------|
| Hero 大標題 | `clamp(32px, 5vw, 58px)` |
| Section 標題 | `clamp(26px, 3.5vw, 40px)` |
| Hero 副標 | `clamp(15px, 2vw, 18px)` |
| 卡片標題 | `18px` |
| 一般內文 | `15px` |
| 卡片描述 | `14px` |
| 卡片副標 | `13px` |
| 標籤 / Tag | `12–13px` |
| 小字 / Note | `11–12px` |

---

## 4. 間距系統

- 內容容器最大寬：`max-width: 1100px; margin: 0 auto;`
- 容器側邊 padding：`padding: 0 24px`
- Section padding：`96px 24px`
- Section Alt（交替底色區）：同上，加 `background: rgba(255,255,255,0.02)`
- Hero padding：`120px 24px 80px`
- 導覽列高度：`68px`

---

## 5. 圓角

| 元素 | 圓角 |
|------|------|
| 主要按鈕 / 次要按鈕 | `12px` |
| 服務卡片 / Tech 卡片 | `20px` |
| Stat 卡片 / 聯絡卡片 | `16px` |
| Mid CTA 區塊 | `24px` |
| 聯絡 Icon 背景 | `12px` |
| Tech Dot | `50%`（圓形，6×6px） |

---

## 6. 按鈕

### btn-primary（主要按鈕）
```css
background: #06b6d4;
color: #030712;
border: none;
border-radius: 12px;
padding: 14px 28px;
font-size: 15px;
font-weight: 700;
display: inline-flex; align-items: center; gap: 8px;
transition: background 0.2s, transform 0.15s, box-shadow 0.2s;

/* hover */
background: #22d3ee;
transform: scale(1.04);
box-shadow: 0 0 20px rgba(6,182,212,0.4);
```

### btn-secondary（次要按鈕）
```css
background: transparent;
color: #9ca3af;
border: 1px solid rgba(255,255,255,0.12);
border-radius: 12px;
padding: 14px 28px;
font-size: 15px;
font-weight: 500;
display: inline-flex; align-items: center; gap: 8px;
transition: border-color 0.2s, color 0.2s;

/* hover */
border-color: #06b6d4;
color: #06b6d4;
```

---

## 7. 卡片

### service-card / tech-card（主要卡片）
```css
background: rgba(255,255,255,0.025);
border: 1px solid rgba(255,255,255,0.07);
border-radius: 20px;
padding: 32px;
transition: border-color 0.2s, transform 0.2s, box-shadow 0.2s;

/* hover */
border-color: rgba(6,182,212,0.5);
transform: translateY(-4px);
box-shadow: 0 20px 40px rgba(6,182,212,0.08);
```

### stat-card（數字統計卡片）
```css
background: rgba(255,255,255,0.03);
border: 1px solid rgba(255,255,255,0.07);
border-radius: 16px;
padding: 28px 20px;
text-align: center;

/* hover */
border-color: rgba(6,182,212,0.4);
```

---

## 8. Section 標籤結構

每個 section 開頭慣用雙層標題：

```html
<p class="section-tag">English Label</p>   <!-- 英文小標，主色，全大寫 -->
<h2 class="section-title">中文大標題</h2>
```

```css
.section-tag {
  color: #06b6d4;
  font-size: 12px;
  font-weight: 600;
  letter-spacing: 0.15em;
  text-transform: uppercase;
  margin-bottom: 12px;
}
.section-title {
  color: #fff;
  font-size: clamp(26px, 3.5vw, 40px);
  font-weight: 800;
  margin-bottom: 24px;
  letter-spacing: -0.02em;
}
```

---

## 9. 動畫

```css
@keyframes fadeUp {
  from { opacity: 0; transform: translateY(24px); }
  to   { opacity: 1; transform: translateY(0); }
}
@keyframes bounce {
  0%, 100% { transform: translateY(0); }
  50%       { transform: translateY(8px); }
}

.fade-up   { animation: fadeUp 0.7s ease both; }
.fade-up-2 { animation: fadeUp 0.7s 0.15s ease both; }  /* delay 150ms */
.fade-up-3 { animation: fadeUp 0.7s 0.30s ease both; }  /* delay 300ms */
.bounce    { animation: bounce 2s infinite; }
```

**慣例：** Hero 區塊元素由上而下依序套用 `.fade-up` → `.fade-up-2` → `.fade-up-3`。

---

## 10. 導覽列

- Fixed 吸頂，z-index: 100
- 預設透明背景
- 捲動超過 60px 後 JS 加上 `.scrolled`：
  ```css
  background: rgba(7,7,17,0.95);
  backdrop-filter: blur(12px);
  border-bottom: 1px solid rgba(255,255,255,0.06);
  ```
- 導覽連結顏色：`#9ca3af`，hover：`#06b6d4`
- 手機版（≤768px）：隱藏連結列，顯示漢堡選單

---

## 11. Hero 背景 Blob 效果

```html
<div class="blob" style="
  position: absolute;
  top: 20%; left: 50%; transform: translateX(-50%);
  width: 600px; height: 600px;
  border-radius: 50%; pointer-events: none;
  background: radial-gradient(circle, rgba(6,182,212,0.12) 0%, transparent 70%);
"></div>
```

- 通常 2 個 blob，一主（cyan）一副（purple `rgba(168,85,247,0.1)`）
- 純裝飾，`pointer-events: none`
- 需在父層設 `position: relative; overflow: hidden`

---

## 12. 文字漸層（Hero 標題）

```css
.hero-gradient {
  background: linear-gradient(135deg, #06b6d4 0%, #3b82f6 100%);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
}
```

用於 `<span>` 包住需要漸層效果的文字。

---

## 13. Grid 佈局慣例

| 區塊 | 桌機 | 手機（≤768px） |
|------|------|---------------|
| About | `1fr 1fr`，gap: 64px | `1fr`，gap: 32px |
| Services | `repeat(2, 1fr)`，gap: 20px | `1fr` |
| Tech Stack | `repeat(2, 1fr)`，gap: 20px | `1fr` |
| Stats | `1fr 1fr`，gap: 16px | 維持 2 欄 |

---

## 14. 響應式斷點

唯一斷點：`@media (max-width: 768px)`

手機版變更：
- 導覽列：隱藏 `.nav-links`，顯示漢堡 `.hamburger`
- About / Services / Tech：從 2 欄改為 1 欄
- Mid CTA：padding 縮減為 `32px 24px`

---

## 15. Footer

```css
footer {
  border-top: 1px solid rgba(255,255,255,0.06);
  padding: 32px 24px;
  text-align: center;
  color: #4b5563;
  font-size: 13px;
}
footer p + p { margin-top: 4px; font-size: 12px; }
```

---

## 16. 行高慣例

| 用途 | line-height |
|------|-------------|
| body 基礎 | `1.6` |
| 段落 / 說明文字 | `1.8` |
| 大標題 | `1.2` |

---

## 17. Letter Spacing 慣例

| 用途 | letter-spacing |
|------|----------------|
| 大標題 / Logo | `-0.02em`（緊縮） |
| 標籤 / Tag（全大寫） | `0.15em`（寬鬆） |
| nav-link | `0.03em` |
| 聯絡 label | `0.06em` |
| fits-label | `0.08em` |

---

## 18. SVG Icon 慣例

- 全部使用 inline SVG，`fill="none"`，`stroke="currentColor"`，`stroke-width="2"`
- 尺寸：導覽列 24×24，聯絡 icon 22×22，Hero 箭頭 24×24
- 顏色跟隨父層 `color` 繼承

---

## 19. JavaScript 行為

| 功能 | 描述 |
|------|------|
| 捲動監聽 | `window.scroll` → 超過 60px 加 `.scrolled` 到 nav |
| 手機選單 | `toggleMenu()` 切換 `.open`，同步切換 menu/close icon |
| 平滑捲動 | `smoothScroll(href)` → `el.scrollIntoView({ behavior: 'smooth' })` |

---

## 20. 整體設計風格摘要

- **主題**：深色系（Dark Mode），極深背景 + 半透明白色卡片
- **強調色**：單一主色 Cyan（`#06b6d4`），搭配漸層 Cyan→Blue
- **卡片風格**：玻璃質感（glassmorphism-lite），低透明背景 + 細邊框
- **互動**：hover 時邊框發光 + 輕微上移（`translateY(-4px)`）
- **文字**：標題純白，說明灰色，強調主色
- **動畫**：進場 fadeUp，裝飾 bounce，其餘 transition 0.2s ease
- **佈局**：單欄寬容器（1100px），雙欄卡片格，section 間距均勻（96px）
