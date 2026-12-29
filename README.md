# ❄️ 冬日来信 / Winter Letter

拆一封信，收集雪花，写一张属于你的冬日贺卡并下载保存——全部装进**一个 HTML 文件**。
Open a letter, collect snowflakes, and write your own winter greeting card to download — all in **one single HTML file**.

## 功能 / Features

| 功能 Feature | 说明 Description |
|---|---|
| ✉️ 拆信封 Envelope | 点信封，火漆印散开、封口翻起、信纸滑出，带完整动画。Tap the envelope: the seal fades, the flap flips open and the letter slides out. |
| ❄️ 收集雪花 Snow game | 点中飘落的雪花收集得分，金色雪花 +5，连击加成，速度渐快，最高分存本机。Tap falling flakes to collect them; golden flakes are worth 5, combos add bonus, speed ramps up, best score is saved. |
| 💌 写祝福贺卡 Card maker | 编辑收信人/标题/祝福/落款，实时预览，3 种主题（夜空/信纸/松林），随机祝福一键换。Edit recipient, title, message and signature with live preview, 3 themes and random blessing lines. |
| ⬇ 下载 PNG Download | 一键把贺卡绘制成 900×1200 PNG 图片下载保存/分享。Render the card to a 900×1200 PNG and download it. |
| 🔔 合成铃音 Chime | 可选的冬日铃音，由浏览器 WebAudio 实时合成原创音阶，**无任何版权音乐**。Optional winter chime synthesized live with WebAudio — **no copyrighted music**. |
| 🌨 飘雪背景 Snowfall | Canvas 飘雪氛围背景。Ambient canvas snowfall background. |

## 玩法 / How to play

1. **拆信**：点信封打开，信里的文字就是你下面写的祝福。Tap the envelope; the letter shows the blessing you write below.
2. **收集雪花**：点「开始收集」，点中飘落的雪花；漏接连击清零。Start the game and tap flakes before they land; missing one resets your combo.
3. **写贺卡**：填好四项、选主题，点「下载贺卡 PNG」保存。Fill in the fields, pick a theme, download your card as PNG.

## 用法 / Usage

- 直接用浏览器打开 `index.html` 即可，**无需联网、无需安装**。Open `index.html` in any browser — no network or install needed.
- 也可以部署到 GitHub Pages / 任意静态托管。Or deploy to GitHub Pages / any static host.
- 移动端适配，可「添加到主屏幕」当 App 用。Mobile-friendly; add to home screen to use like an app.
- 草稿与最高分保存在浏览器 **localStorage**，刷新不丢，只在本机。Draft and best score live in localStorage only — nothing is uploaded.

## 技术 / Tech

- 单文件 HTML + CSS + 原生 JS，零依赖、零外部资源、零音频文件。Single-file HTML/CSS/vanilla JS, zero dependencies, zero external assets, zero audio files.
- 贺卡图片用 Canvas 绘制生成。Card image is drawn with Canvas.
- 无个人信息、无密钥、无追踪、无版权音乐。No personal data, no keys, no tracking, no copyrighted music.

## 许可 / License

MIT — 自由使用、修改、分享。Use, modify and share freely.
