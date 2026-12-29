<div align="center">

# 冬日来信 · Winter Letter

**拆一封信，写一张属于你的冬日贺卡。**

Open a letter and write your own winter greeting card — all in one single HTML file.

`单文件` · `零依赖` · `离线可用` · `无需安装` · `MIT`

</div>

---

| 项目卡片 | |
|---|---|
| 类型 | 单文件网页应用（HTML + CSS + 原生 JS） |
| 运行 | 浏览器直接打开 `index.html`，或部署到 GitHub Pages / 任意静态托管 |
| 依赖 | 无。零外部资源、零音频文件、零网络字体 |
| 数据 | 草稿只存浏览器 localStorage，不上传、无追踪 |
| 许可 | MIT — 自由使用、修改、分享 |

## 功能 / Features

| 功能 Feature | 说明 Description |
|---|---|
| 拆信封 Envelope | 点信封，火漆印散开、封口翻起、信纸滑出，带完整动画。Tap the envelope: the seal fades, the flap flips open and the letter slides out. |
| 写祝福贺卡 Card maker | 编辑收信人/标题/祝福/落款，实时预览，随机祝福一键换。Edit recipient, title, message and signature with live preview and random blessing lines. |
| 6 种主题 Themes | 夜空 / 信纸 / 松林 / 晨曦 / 极光 / 墨金，预览与导出同步，装饰与雪点配色随主题走。Six themes — Night, Paper, Pine, Dawn, Aurora, Ink & Gold. |
| 4 种字体 Fonts | 楷体 / 宋体 / 圆体 / 手写，全部走系统字体栈（Kaiti / Songti / Yuanti / HanziPen 等），不下载网络字体、离线可用，不同系统自动回退到最接近的字体。Four type styles via system font stacks — no webfont download. |
| 4 种尺寸 Sizes | 竖版 3:4（900×1200）、方版 1:1（1080×1080）、横版 4:3（1200×900）、长图 9:16（900×1600），预览比例与 PNG 导出一致，长祝福自动缩小字号适配。Four card sizes; preview aspect ratio matches the exported PNG, and long messages auto-shrink to fit. |
| 下载 PNG Download | 一键把贺卡按所选主题/字体/尺寸绘制成 PNG 图片下载保存/分享。Render the card to PNG in the chosen theme, font and size. |
| 合成铃音 Chime | 可选的冬日铃音，由浏览器 WebAudio 实时合成原创音阶，**无任何版权音乐**。Optional winter chime synthesized live with WebAudio — **no copyrighted music**. |
| 飘雪背景 Snowfall | Canvas 飘雪氛围背景。Ambient canvas snowfall background. |

## 怎么用 / How to use

1. **拆信**：点信封打开，信里的文字就是你下面写的祝福。Tap the envelope; the letter shows the blessing you write below.
2. **写贺卡**：填好四项，选主题、字体和尺寸，点「下载贺卡 PNG」保存。Fill in the fields, pick a theme, font and size, then download your card as PNG.

## 用法 / Usage

- 直接用浏览器打开 `index.html` 即可，**无需联网、无需安装**。Open `index.html` in any browser — no network or install needed.
- 也可以部署到 GitHub Pages / 任意静态托管。Or deploy to GitHub Pages / any static host.
- 移动端适配，可「添加到主屏幕」当 App 用。Mobile-friendly; add to home screen to use like an app.
- 草稿（含主题/字体/尺寸选择）保存在浏览器 **localStorage**，刷新不丢，只在本机。Your draft and style choices live in localStorage only — nothing is uploaded.

## 技术 / Tech

- 单文件 HTML + CSS + 原生 JS，零依赖、零外部资源、零音频文件。Single-file HTML/CSS/vanilla JS, zero dependencies, zero external assets, zero audio files.
- 字体只用系统字体栈，不引入网络字体，保证离线与隐私。System font stacks only — no webfonts, so it stays offline-friendly and private.
- 贺卡图片用 Canvas 按所选尺寸绘制生成。Card image is drawn with Canvas at the selected size.
- 无个人信息、无密钥、无追踪、无版权音乐。No personal data, no keys, no tracking, no copyrighted music.

## 许可 / License

MIT — 自由使用、修改、分享。Use, modify and share freely.
