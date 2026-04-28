# 视觉风格选择指南

**核心原则**：心理学实验程序的传统美学是"灰白蓝 + Helvetica + 表格"，被试看到就想关掉。本 skill 默认拒绝这种美学。

挑一个与任务气质匹配的鲜明风格，**写第一行代码之前**就把 :root CSS 变量定好。

---

## 风格选择决策表

按"任务气质"挑：

| 任务气质 | 推荐风格 | 心情关键词 |
|---|---|---|
| 风险 / 赌博 / 金钱 / 高风险 | Art Deco（暗夜赌场） | 神秘、奢华、危险 |
| 决策 / 经济 / 学术 | Editorial Bauhaus | 清醒、理性、有秩序 |
| 记忆 / 注意 / 工作记忆 | Minimal Academic | 专注、克制、不分心 |
| 社交 / 信任 / 合作 | Warm Hand-drawn | 友好、人性、温暖 |
| 反应时 / 速度 / 紧迫 | Cyber Neon | 紧张、速度感、未来 |
| 儿童被试 | Friendly Cartoon | 明亮、圆润、安全 |
| 临床 / 老年被试 | Clean Accessible | 高对比、大字、易读 |

不要混搭——每个项目坚持一种风格。

---

## 7 套预制配色（直接复制 :root 块）

### 1. Art Deco（暗夜赌场） · 已用于 IGT

深绿丝绒 + 古铜金 + 红黑对比。**适合**：风险决策、赌博、金钱博弈、Ultimatum。

```css
:root {
  --bg:        #0E1A14;
  --bg-deep:   #081108;
  --paper:     #1A2920;
  --ink:       #EDE3CC;
  --ink-soft:  #B8A678;
  --gold:      #C9A961;
  --gold-deep: #8B7338;
  --red:       #B83A3A;
  --green:     #4A7C5F;
  --rule:      #C9A961;
  --shadow:    0 12px 40px rgba(0,0,0,0.6);
  --font-display: 'Cormorant Garamond', 'Noto Serif SC', serif;
  --font-body:    'Inter', 'Noto Sans SC', system-ui, sans-serif;
  --font-mono:    'JetBrains Mono', monospace;
}
body { background: var(--bg); color: var(--ink); }
```

字体加载（Google Fonts）：`Cormorant+Garamond:wght@400;500;600;700&family=Inter:wght@300;400;500;600;700`

### 2. Editorial Bauhaus（奶油纸质） · 已用于 BART

奶油底 + 三原色 + 衬线大字 + 噪点纹理。**适合**：决策范式、学术化任务、需要"严肃但不冷"。

```css
:root {
  --bg:        #EDE6D6;
  --paper:     #F7F2E5;
  --ink:       #1A1814;
  --ink-soft:  #4A453C;
  --ink-faint: #8B8472;
  --red:       #D8483A;
  --yellow:    #F2B829;
  --blue:      #2C5FA8;
  --green:     #4A8B5C;
  --font-display: 'Fraunces', 'Noto Serif SC', serif;
  --font-body:    'Manrope', 'Noto Sans SC', sans-serif;
  --font-mono:    'JetBrains Mono', monospace;
}
```

噪点纹理（让纸感真实）：

```css
body {
  background-image: url("data:image/svg+xml;utf8,<svg viewBox='0 0 200 200' xmlns='http://www.w3.org/2000/svg'><filter id='n'><feTurbulence type='fractalNoise' baseFrequency='0.85' numOctaves='2'/><feColorMatrix values='0 0 0 0 0.1 0 0 0 0 0.09 0 0 0 0 0.07 0 0 0 0.06 0'/></filter><rect width='100%25' height='100%25' filter='url(%23n)'/></svg>");
}
```

### 3. Minimal Academic（极简学术）

近白底 + 单色调 + 大量留白。**适合**：Stroop、N-back、Flanker、视觉搜索——任何需要"被试不能被界面分心"的注意力任务。

```css
:root {
  --bg:        #FAFAF7;
  --paper:     #FFFFFF;
  --ink:       #0A0A0A;
  --ink-soft:  #4A4A4A;
  --ink-faint: #9E9E9E;
  --accent:    #2563EB;       /* 唯一强调色 */
  --error:     #DC2626;
  --success:   #16A34A;
  --rule:      #E5E5E5;
  --font-display: 'Inter', 'Noto Sans SC', sans-serif;
  --font-body:    'Inter', 'Noto Sans SC', sans-serif;
  --font-mono:    'JetBrains Mono', monospace;
}
```

刺激区永远在屏幕几何中心，背景纯白，**别加任何装饰**——这类任务里"装饰"就是噪声。

### 4. Warm Hand-drawn（温暖手绘）

米色底 + 手绘字体 + 偏弱对比。**适合**：信任游戏、囚徒困境、Ultimatum、Dictator、Cyberball——所有让被试"代入他人"的任务。

```css
:root {
  --bg:        #F4EBDD;
  --paper:     #FFFAF0;
  --ink:       #3A2C20;
  --ink-soft:  #6B5644;
  --warm-red:  #C95C3A;
  --warm-blue: #4A6FA5;
  --warm-yellow: #E8B14E;
  --warm-green: #7A9968;
  --font-display: 'Caveat', 'Patrick Hand', cursive;
  --font-body:    'Nunito', 'Noto Sans SC', sans-serif;
}
```

手绘风边框（粗细随机）：`border-radius: 12px 18px 14px 16px; border: 2.5px solid var(--ink);`

### 5. Cyber Neon（赛博霓虹）

深紫黑底 + 荧光紫 / 青 / 粉。**适合**：Go/No-go、Posner、需要"速度感 + 紧张感"的反应时任务。

```css
:root {
  --bg:        #0A0014;
  --paper:     #1A0A2E;
  --ink:       #E8E8FF;
  --ink-soft:  #A0A0CC;
  --neon-pink: #FF2EC4;
  --neon-cyan: #00F0FF;
  --neon-purple: #9D4EDD;
  --neon-yellow: #FFD60A;
  --rule:      rgba(255,46,196,0.3);
  --font-display: 'Orbitron', 'Audiowide', monospace;
  --font-body:    'Rajdhani', 'Noto Sans SC', sans-serif;
}
.glow { text-shadow: 0 0 8px var(--neon-cyan), 0 0 24px var(--neon-cyan); }
```

### 6. Friendly Cartoon（儿童友好）

明亮糖果色 + 圆润字体。**适合**：儿童被试、教育研究、注意训练 App。

```css
:root {
  --bg:        #FFF5E1;
  --paper:     #FFFFFF;
  --ink:       #2A2A4E;
  --candy-pink: #FF8FA3;
  --candy-blue: #6BD0FF;
  --candy-yellow: #FFE066;
  --candy-green: #95E1A3;
  --candy-purple: #C39BD3;
  --font-display: 'Fredoka', 'Quicksand', sans-serif;
  --font-body:    'Quicksand', 'Noto Sans SC', sans-serif;
}
```

按钮全部 `border-radius: 999px;`，文字至少 18px。

### 7. Clean Accessible（无障碍）

高对比黑白 + 大号字体。**适合**：临床、老年人、视力障碍被试。

```css
:root {
  --bg:        #FFFFFF;
  --paper:     #FFFFFF;
  --ink:       #000000;
  --ink-soft:  #2A2A2A;
  --accent:    #0050CC;     /* WCAG AAA 对比度 */
  --error:     #C8001F;
  --rule:      #000000;
  --font-display: 'Atkinson Hyperlegible', 'Noto Sans SC', sans-serif;
  --font-body:    'Atkinson Hyperlegible', 'Noto Sans SC', sans-serif;
}
* { font-size: 18px; }   /* 全局放大 */
button { font-size: 22px; padding: 20px 32px; min-height: 56px; }
```

---

## 字体栈的中文回退

任何 `--font-display` 和 `--font-body` 都要带中文回退，否则中文会用浏览器默认（通常很丑）。固定模式：

```
'<英文字体>', 'Noto Serif SC' (衬线) 或 'Noto Sans SC' (无衬线), <系统字体回退>
```

中文字体加载（一次性）：

```html
<link href="https://fonts.googleapis.com/css2?family=Noto+Serif+SC:wght@400;500;700;900&family=Noto+Sans+SC:wght@300;400;500;700;900&display=swap" rel="stylesheet">
```

---

## 视觉细节加分项

这些不是必须，但做了会让被试觉得"诶这个有点用心"：

- **角标 / 编号**：每页右上角写 `No. 01 / Welcome`、`No. 02 / Instructions`，字体用 mono，字号小、letter-spacing 大
- **几何装饰**：欢迎页放 2~3 个浮动圆 / 三角，纯色填充无文字，绝对定位、`pointer-events: none;`、用 CSS animation 缓慢漂浮
- **大数字 + 小标签**：HUD 里数字用 display 字体放大 2~3 倍，标签用 mono 字体缩小 2~3 倍——这是编辑设计的常见对比技巧
- **手写感的"."**：标题写成 `How it works.`、`Well done.`，加个句号让标题有"已落定"的语气
- **斜体强调**：把数字 / 关键短语用衬线斜体，例如 `Trial 0<em>4</em>`，比加粗更优雅

---

## 反例（不要这样做）

- 不要直接用 `<input type="button">` 的浏览器默认样式
- 不要 `font-family: Arial, sans-serif;` —— 永远显式指定 Google Font
- 不要把刺激区放屏幕角落（除非范式要求） —— 视觉中心 = 屏幕几何中心
- 不要用 emoji 作为刺激或装饰（除非范式明确要求） —— emoji 在不同系统渲染差异大
- 不要混用风格 —— "Bauhaus 配色但用霓虹字体"会很奇怪
