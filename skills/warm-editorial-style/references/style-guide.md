# Anthropic Editorial Style Guide

用法：把這整份檔案貼在 prompt 開頭（或在 Claude Code 裡說「依照 @anthropic-editorial-style.md 的風格」），再描述你要的頁面內容。

---

依照以下設計系統生成單一自包含 HTML 檔（inline CSS，零框架、零外部資源）：

## 色彩（CSS 變數，嚴格使用，禁止其他顏色）

```css
:root {
  --ivory:  #FAF9F5;  /* 頁面背景 */
  --paper:  #FFFFFF;  /* 卡片背景 */
  --slate:  #141413;  /* 主文字 */
  --clay:   #D97757;  /* 唯一主強調色 */
  --clay-d: #B85C3E;
  --oat:    #E3DACC;  /* hover 背景、連結底線 */
  --olive:  #788C5D;  /* 次要點綴（少量） */
  --g100: #F0EEE6; --g200: #E6E3DA; --g300: #D1CFC5;
  --g500: #87867F; --g700: #3D3D3A;
  --serif: ui-serif, Georgia, "Times New Roman", serif;
  --sans: system-ui, -apple-system, "Segoe UI", Roboto, sans-serif;
  --mono: ui-monospace, "SF Mono", Menlo, Consolas, monospace;
}
```

## 字體規則

- **h1/h2/卡片標題**：serif、`font-weight: 500`、負字距（h1 用 `letter-spacing: -0.018em`、`line-height: 1.06`、`clamp(38px, 5.4vw, 62px)`）。h1 中挑一個關鍵詞包 `<em>`：斜體 + `var(--clay)`。
- **標籤/眉題/編號/檔名**：mono、11–13px、大寫、`letter-spacing: 0.12em`、色 `--g500`。
- **內文**：sans、13.5–16.5px、`line-height: 1.5–1.55`、色 `--g700`。

## 版面

- `max-width: 1120px` 置中，左右 padding 32px。
- masthead：上 padding 80px，底部 `border-bottom: 1.5px solid var(--g300)`。
- eyebrow 眉題前加 `::before` 一條 24px × 1.5px 的 `--clay` 短橫線。
- 章節編號 `01` `02` `03`：mono、`--clay`、寬 34px；章節內文與卡片整體 `margin-left: 50px` 對齊（mobile 取消）。
- 卡片網格：`repeat(auto-fill, minmax(316px, 1fr))`、gap 20px。

## 元件細節

- 所有邊框 `1.5px solid var(--g300)`（不是 1px）。
- 卡片：白底、圓角 14px；hover 時 `translateY(-3px)` + `box-shadow: 0 10px 30px rgba(20,20,19,.10)` + 邊框變 `--slate`，transition 150ms。
- 卡片縮圖區：高 132px、背景 `--g100`，hover 變 `--oat`；內容用簡約幾何 SVG 示意圖（線稿 stroke-width 2.5、圓角矩形、虛線 `stroke-dasharray: 4 4`），只用上面的色票。
- pill 導覽：`border-radius: 999px`、1.5px 邊框、12.5px 字。
- 連結：`--clay` 文字、底線色 `--oat`、`text-underline-offset: 3px`，hover 底線變 `--clay`。
- 卡片底部 meta 列：mono 檔名 + `→` 箭頭，hover 時箭頭 `translateX(3px)` 並變橘。
- footer：頂部 1.5px 分隔線，左側放一句 serif 斜體的雋語。

## 深色模式

元件一律只認語意變數（`--bg` / `--paper` / `--ink`），不認具體色碼。深色版靠 `[data-theme="dark"]` 覆寫變數完成：

```css
[data-theme="dark"] {
  --bg: #1A1917;    /* 暖黑，禁止純 #000 */
  --paper: #232220;
  --ink: #F0EEE6;
  --clay: #E08B67;  /* 提亮一階補足對比 */
  --clay-d: #EBA283;
  --oat: #57503F;   /* 燕麥降暗成焦糖 */
  --olive: #94A878;
  --g100: #23221F; --g200: #2E2C28; --g300: #3F3D37;
  --g500: #8F8D84; --g700: #C6C3BA;
  --shadow: rgba(0,0,0,.45);
}
```

切換鈕：masthead 右上角 pill 按鈕；JS 讀 `localStorage.theme`，無值時跟隨 `prefers-color-scheme`，點擊時寫回並設定 `<html data-theme>`。body 加 `transition: background 200ms ease, color 200ms ease`。

## 整體氣質

溫暖、編輯感（editorial）、像高級紙本刊物。留白慷慨（section 間距 72px+）。強調色極度克制——橘色只出現在：編號、em 關鍵詞、hover 狀態、小圓點。禁止漸層背景、禁止純黑純白大面積、禁止藍紫色系、禁止照片。
