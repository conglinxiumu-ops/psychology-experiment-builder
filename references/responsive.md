# 响应式设计检查表

实验任务现在经常被被试在手机上完成（招募成本低、群体广）。手机适配不是可选项，是默认要求。

---

## 两层断点策略

```css
@media (max-width: 960px) { /* 平板 / 小笔记本 */ }
@media (max-width: 640px) { /* 手机 */ }
@media (max-width: 380px) { /* iPhone SE 等极小屏（可选） */ }
```

不要追求过多断点。两层覆盖 95% 设备，第三层只在出现明显挤压时启用。

---

## meta viewport（必加）

```html
<meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" />
```

`user-scalable=no` 阻止双指缩放——实验中被试不小心缩放会扰乱布局。但要平衡：如果被试需要看大量文字（说明页），可去掉这个限制。

---

## 视口高度的 dvh 修复

iOS Safari 的地址栏会动态显示 / 隐藏，`100vh` 在地址栏出现时会**超出可视区**。用 `100dvh`（dynamic viewport height）：

```css
#task-page {
  height: 100vh;       /* 兜底 */
  height: 100dvh;      /* 现代浏览器 */
  max-height: 100vh;
  max-height: 100dvh;
}
```

---

## 14 项手机端检查清单

**对每个项目都跑一遍这个清单**。在浏览器 DevTools 切到 iPhone 12 / iPhone SE / Galaxy S20 视口逐项确认。

### 布局

- [ ] **桌面侧栏在手机隐藏**——`.stage-side { display: none !important; }`
- [ ] **隐藏侧栏后关键信息有替代呈现**——例如 BART 的"当前充气数 / 潜在收益"在手机上要在球的上方有一个 mobile-stats 横条
- [ ] **HUD 折叠**——5 列变 2×2（隐藏被试编号格，因为手机用户自己就是被试）
- [ ] **多列网格变单列**——`.welcome-grid, .results-summary, .instr-grid { grid-template-columns: 1fr; }`
- [ ] **结果页操作按钮叠纵列**——`.results-actions { flex-direction: column; }`，每个按钮 `width: 100%`

### 字号

- [ ] **大标题缩小但保持冲击力**——hero 168px → 56px / 46px
- [ ] **正文 ≥ 14px** —— 13px 在手机上太小看不清（除非 mono 字体的标签）
- [ ] **input 字号 ≥ 16px** —— iOS 在 < 16px 输入框聚焦时会强制缩放页面，体验很差

### 触控

- [ ] **按钮最小尺寸 44×44px**——iOS HIG / Material Design 通用标准
- [ ] **隐藏键盘提示标签**——`.action-btn .key { display: none; }`（手机没物理键盘）
- [ ] **悬停效果改成激活效果**——`button:hover { transform: translate(-3px,-3px); }` 在手机上会"卡住"，要在手机断点里改成 `:active` 或干脆移除

### 装饰

- [ ] **角标文字隐藏只留必要图标**——`EXPERIMENTAL PSYCHOLOGY` 这种描述性副文字隐藏，保留小型音效开关
- [ ] **几何装饰隐藏**——浮动圆球之类在小屏会撞内容，`.deco-shapes-tr { display: none; }`
- [ ] **阴影偏移按比例缩小**——`box-shadow: 6px 6px 0 var(--red);` → `4px 4px 0 var(--red);`，否则移动端阴影显得过夸张

---

## HUD 折叠的标准做法

桌面 5 列 → 手机 2×2，并隐藏冗余格：

```css
@media (max-width: 640px) {
  .task-hud {
    grid-template-columns: 1fr 1fr;
  }
  .hud-cell:nth-child(1) { display: none; }    /* 隐藏被试编号格 */
  .hud-cell {
    padding: 10px 12px;
    border-bottom: 1px solid var(--ink);
  }
  .hud-cell:nth-child(2),
  .hud-cell:nth-child(4) { border-right: 1px solid var(--ink); }
  .hud-cell:nth-child(3) { border-right: none; }
  .hud-cell .hud-label { font-size: 8.5px; letter-spacing: 0.2em; margin-bottom: 4px; }
  .hud-cell .hud-value { font-size: 22px; }
}
```

---

## 移动端专用信息条

桌面侧栏显示的"当前状态"在手机隐藏后需要替代。在主舞台顶部插入一个紧凑横条：

```html
<div class="mobile-stats" aria-hidden="true">
  <div class="ms-cell">
    <span class="ms-label">PUMPS</span>
    <span class="ms-value" id="mobilePumps">0</span>
  </div>
  <div class="ms-cell">
    <span class="ms-label">POTENTIAL</span>
    <span class="ms-value" id="mobilePotential">¥0</span>
  </div>
</div>
```

```css
.mobile-stats { display: none; }     /* 桌面默认隐藏 */

@media (max-width: 640px) {
  .mobile-stats {
    display: flex;
    justify-content: space-around;
    width: 100%;
    padding: 10px 14px;
    background: var(--paper);
    border: 1px solid var(--ink);
    box-shadow: 3px 3px 0 var(--ink);
    gap: 18px;
  }
  .ms-cell { text-align: center; flex: 1; }
  .ms-cell + .ms-cell { border-left: 1px solid rgba(26,24,20,0.15); }
  .ms-label {
    display: block;
    font-family: var(--font-mono);
    font-size: 9px; letter-spacing: 0.2em;
    color: var(--ink-faint); margin-bottom: 3px;
  }
  .ms-value {
    font-family: var(--font-display);
    font-weight: 500; font-size: 26px;
    letter-spacing: -0.02em; line-height: 1;
  }
}
```

更新数据时**同时更新**桌面侧栏和移动端横条：

```javascript
function updateUI() {
  const v = state.currentValue;
  $('#sidePumps').textContent       = v;
  $('#sidePotential').textContent   = '¥' + v;
  $('#mobilePumps').textContent     = v;     // 也要更新
  $('#mobilePotential').textContent = '¥' + v;
}
```

---

## Hover 效果的处理

桌面 hover 在手机上会"卡住"——用户点一下后样式停留，看起来很奇怪。

**手机断点里禁用 hover 效果**：

```css
@media (max-width: 640px) {
  .action-btn:hover {
    transform: none;                    /* 取消 hover transform */
    box-shadow: 4px 4px 0 var(--red);  /* 还原默认阴影 */
  }
  .action-btn:active {
    transform: translate(2px, 2px);
    box-shadow: 2px 2px 0 var(--red);
  }
}
```

或者用 `@media (hover: hover)` 包住所有 hover 效果——只在真正支持 hover 的设备上生效：

```css
@media (hover: hover) {
  .action-btn:hover { transform: translate(-3px, -3px); }
}
```

---

## 字体缩放的两种方式

**方式 A · clamp()**（响应式自适应，推荐）：

```css
.hero-title {
  font-size: clamp(56px, 11vw, 168px);
}
```

桌面大屏 168px、平板按 11vw 缩放、手机最小 56px。一个 CSS 规则覆盖所有断点。

**方式 B · 媒体查询里改写**（精确控制）：

```css
.hero-title { font-size: 168px; }
@media (max-width: 960px) { .hero-title { font-size: 80px; } }
@media (max-width: 640px) { .hero-title { font-size: 56px; } }
```

简单标题用 A，复杂混合排版用 B。

---

## 调试工具

**Chrome DevTools 设备模拟**：F12 → Toggle device toolbar (`Ctrl+Shift+M`) → 切换到 iPhone 12 / iPhone SE / iPad / Galaxy S20 逐一测试。

**真机测试**：把 `index.html` 拖到 GitHub Gist / Glitch，用手机扫二维码访问。模拟器解决不了 iOS Safari 的地址栏遮挡、硬件键盘弹出等真实问题。

---

## 不要做的事

- 不要 `position: fixed; bottom: 0;` 放按钮——iOS 软键盘弹出时会遮挡
- 不要假设按键反馈—— 手机用户没键盘，所有靠快捷键的功能要有触屏替代
- 不要 `overflow: hidden` 在 body 上——会让某些移动浏览器无法滚动到底
- 不要忘记测试**横屏**——手机横屏时高度变小，HUD + 操作区可能挤压，必要时再加横屏样式
