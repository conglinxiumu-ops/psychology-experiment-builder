# 实战陷阱清单

每条都是 IGT / BART 开发过程中真实踩过的坑——加上原因分析与修复方案。**完成后逐条对照自检**。

---

## 1. 内联 style 优先级覆盖 CSS 类

**症状**：写了 `.balloon-stage.exploded .balloon-wrapper { display: none; }`，加 `.exploded` 类后球应该隐藏，但球还在原地显示。

**原因**：JavaScript 早些时候执行了 `wrap.style.display = 'block'`。**inline style 优先级永远高于普通 CSS 类规则**，所以 `display: none` 被顶住了。

**修复**：

```javascript
// 错：
wrap.style.display = 'block';

// 对：用 removeProperty，让默认 display: block 生效，CSS 类才能接管
wrap.style.removeProperty('display');
```

**通用原则**：能用 class 切换状态就用 class；必须用 inline style 时，对应的清理函数要用 `removeProperty()` 而不是 `=  ''`。

---

## 2. 爆炸特效从舞台中心而不是元素位置出发

**症状**：气球被缩放后，爆炸碎片仍然从舞台几何中心 50%/50% 飞出，看起来像"球还在原地，旁边发生了爆炸"。

**原因**：爆炸 layer 用了 `top: 50%; left: 50%;` 的固定定位，没有跟踪元素真实位置。

**修复**：爆炸瞬间用 `getBoundingClientRect()` 抓真实位置：

```javascript
function spawnFragments(color) {
  const wrap  = document.getElementById('balloonWrap');
  const stage = document.getElementById('balloonStage');
  const layer = document.getElementById('explosionLayer');

  // 关键：每次爆炸前重新计算真实位置
  const wRect = wrap.getBoundingClientRect();
  const sRect = stage.getBoundingClientRect();
  const cx = wRect.left + wRect.width / 2 - sRect.left;
  const cy = wRect.top  + wRect.height * 0.40 - sRect.top;
  layer.style.left = cx + 'px';
  layer.style.top  = cy + 'px';
  // ... 然后再生成碎片
}
```

---

## 3. 必须先生成碎片，再隐藏元素

**症状**：在 `explode()` 函数里先 `stage.classList.add('exploded')` 再 `spawnFragments()`，结果碎片定位错误（在屏幕角落）。

**原因**：加 `.exploded` 类后球被 `display: none`，`getBoundingClientRect()` 返回 `{ width: 0, height: 0, top: 0, left: 0 }`——元素已经从渲染流移除了。

**修复**：调整顺序：

```javascript
function explode(b) {
  // 1. 先抓位置 + 生成碎片
  spawnFragments(BALLOON_TYPES[b.color].color);
  // 2. 然后才隐藏球
  stage.classList.add('exploded', 'stage-shake');
}
```

---

## 4. AudioContext 被浏览器自动播放策略阻止

**症状**：开发时音效正常，部署后被试报告"什么声音都没有"。

**原因**：现代浏览器要求 `AudioContext` 在用户首次手势（点击 / 按键 / 触摸）后才能创建或 resume。如果在 `DOMContentLoaded` 里直接 `new AudioContext()`，初始状态是 `suspended` 且永远不会自动恢复。

**修复**：把音频初始化挂在第一个用户事件上：

```javascript
// 错：
window.addEventListener('DOMContentLoaded', () => {
  audioCtx = new AudioContext();   // 初始 suspended，永远不响
});

// 对：
const primeAudio = () => {
  if (soundEnabled && !audioCtx) {
    audioCtx = new AudioContext();
  }
  if (audioCtx && audioCtx.state === 'suspended') {
    audioCtx.resume();
  }
};
document.addEventListener('click',   primeAudio, { once: false });
document.addEventListener('keydown', primeAudio, { once: false });
```

**额外补救**：每个 `playXxx()` 函数开头都调一次 `ensureAudio()`，里面包含 `resume()` 调用——这样即使页面长时间不交互被挂起，下次播放也会自动恢复。

---

## 5. Block / 试次随机化没真随机

**症状**：研究者复盘数据发现某个条件总是排在前面 / 后面，怀疑有顺序效应。

**原因**：用 `Math.random() - 0.5` 做 sort 比较函数。这是**经典错误**——在 V8 引擎里得到的不是均匀洗牌（前几位偏向原顺序）。

**修复**：用 Fisher-Yates 算法：

```javascript
// 错：
arr.sort(() => Math.random() - 0.5);

// 对：
function shuffle(arr) {
  for (let i = arr.length - 1; i > 0; i--) {
    const j = Math.floor(Math.random() * (i + 1));
    [arr[i], arr[j]] = [arr[j], arr[i]];
  }
  return arr;
}
```

---

## 6. localStorage 在 Claude Artifacts 里不能用

**症状**：在 Claude Artifacts 环境里测试好的代码，部署后 `localStorage.setItem` 直接抛错。

**原因**：Claude Artifacts 出于沙箱原因禁用了 localStorage / sessionStorage。

**修复**：用纯内存状态（`state` 对象），实验数据就靠 CSV 导出。如果一定需要持久化中间状态（比如长实验中途崩溃可恢复），让被试手动下载并上传一个 JSON 文件。

---

## 7. setTimeout 不准导致试次时间不一致

**症状**：研究者发现"刺激呈现 500ms"实际记录的是 480~640ms 不等。

**原因**：`setTimeout(fn, 500)` 不保证精确 500ms——浏览器有最小 4ms 间隔，而且 tab 在后台时会被节流到 1000ms。

**修复**：

- 反应时记录用**事件回调里的真实时间戳差**，不要依赖 setTimeout 的 delay 参数
- 关键时序用 `requestAnimationFrame` 同步到屏幕刷新（16.67ms / 60Hz）
- 永远记录"实际呈现时间" `actualOnsetTs = Date.now()`，而不是"预计呈现时间"

```javascript
// 错：假设刺激准时呈现
const targetOnsetTs = Date.now() + 500;
setTimeout(() => showStimulus(), 500);
// rt = responseTs - targetOnsetTs;  ← 错误！

// 对：测量实际呈现时刻
setTimeout(() => {
  showStimulus();
  state.actualOnsetTs = Date.now();
}, 500);
// rt = responseTs - state.actualOnsetTs;  ← 准确
```

---

## 8. Web Animations API 的 transform 累积陷阱

**症状**：用 `element.animate()` 给一组碎片做飞散动画，第一次正常，第二次起始位置不对。

**原因**：`fill: 'forwards'` 让动画结束后保持终态，但元素的 `style.transform` 并未真正写入——下次再 animate 时基线还是初始的 `transform: none`。

**修复**：每次创建**新元素**而不是复用旧元素：

```javascript
function spawnFragments(color) {
  layer.querySelectorAll('.shard').forEach(n => n.remove());  // 清掉旧的
  for (let i = 0; i < N; i++) {
    const shard = createShard(color);
    layer.appendChild(shard);
    shard.animate([...], {...}).onfinish = () => shard.remove();
  }
}
```

或者在动画结束时**显式写回 transform**：`shard.style.transform = finalTransform;`

---

## 9. 中文 CSV 在 Excel 里乱码

**症状**：研究者打开 CSV，所有中文变成 `╨┐` 之类乱码。

**原因**：UTF-8 编码的 CSV 没有 BOM 头，Excel 默认按 GBK 解释。

**修复**：Blob 内容前加 BOM `\ufeff`：

```javascript
// 错：
const blob = new Blob([csv], { type: 'text/csv;charset=utf-8;' });

// 对：
const blob = new Blob(['\ufeff' + csv], { type: 'text/csv;charset=utf-8;' });
```

pandas 和 R 不受 BOM 影响（会自动跳过），所以加 BOM 是无成本的。

---

## 10. iOS Safari 的 100vh 在地址栏出现时溢出

**症状**：iPhone 上打开页面，操作按钮被地址栏遮挡。

**原因**：Safari 的 `100vh` 计算时不考虑动态地址栏。

**修复**：用 `100dvh`（dynamic viewport height）：

```css
#task-page {
  height: 100vh;       /* 兜底 */
  height: 100dvh;      /* 现代浏览器优先用 */
}
```

`dvh` 是 2022 年新增的，覆盖率已经 95%+；老浏览器降级为 `vh`，体验略差但能用。

---

## 11. iOS Safari 的 input 字号 < 16px 自动缩放页面

**症状**：被试在手机上点击被试编号输入框，整个页面突然放大。

**原因**：iOS Safari 出于辅助阅读，在 `input` 字号 < 16px 时聚焦会自动缩放页面。

**修复**：

```css
.field-input { font-size: 16px; }  /* 不能小于 16px */
```

或者在 `<meta viewport>` 里禁用缩放（但 Apple 不推荐）。

---

## 12. 中文标点和字体回退

**症状**：英文字体（如 Fraunces）显示中文时，混排标点（句号、引号）变成方框 / 默认衬线。

**原因**：英文 webfont 不含中文 glyph，浏览器回退到下一个字体——但标点符号在英文字体里**有定义**（比如句号），优先级反而高于中文回退。

**修复**：始终带中文字体回退：

```css
--font-display: 'Fraunces', 'Noto Serif SC', serif;  /* 中文回退在前，serif 在后 */
```

更彻底的方案：用 `unicode-range` 限制英文字体只用于拉丁字符：

```css
@font-face {
  font-family: 'Fraunces';
  src: url(...);
  unicode-range: U+0020-007E;  /* 只用于 ASCII */
}
```

但这通常不必要，把 `Noto Serif SC` 放到回退序列就够了。

---

## 13. CSS shadow + transform 触发的渲染卡顿

**症状**：手机端按钮按下后有明显的延迟 / 卡顿。

**原因**：`transition: transform 0.2s, box-shadow 0.2s` 同时变化大阴影，会在每帧触发 paint+composite。

**修复**：

- 阴影偏移在手机断点里减小（6px → 4px → 2px）
- 用 `will-change: transform;` 提示浏览器开 GPU 层
- 避免在 hover / active 之间切换大阴影；改成轻微 transform 就够了

---

## 14. 长时间实验被浏览器后台节流

**症状**：被试切到别的 tab 几分钟回来，发现实验状态错乱（计时器跑歪了）。

**原因**：现代浏览器对后台 tab 节流：setTimeout / setInterval 最低 1000ms 一次，requestAnimationFrame 完全暂停。

**修复**：

- 关键时序**不要依赖** setTimeout 跑到准确时间——总是用 `Date.now()` 校准
- 在 `visibilitychange` 事件里冻结实验或弹出"请保持窗口活跃"提示
- 长实验加上心跳检测，发现长时间无活动则提示被试

```javascript
document.addEventListener('visibilitychange', () => {
  if (document.hidden) {
    // 暂停实验或记录
  } else {
    // 提示被试继续
  }
});
```

---

## 15. 重新开始按钮没清空状态

**症状**：被试在结果页点"重新实验"，回到欢迎页输入新编号开始，结果数据混合了上次的试次。

**原因**：只重置了 `state.currentIdx = 0` 没重置 `state.trials = []`。

**修复**：写一个专门的 `resetState()` 函数把所有状态字段都重置：

```javascript
function resetState() {
  state.participantId = '';
  state.balloons      = [];
  state.currentIdx    = 0;
  state.balance       = 0;
  state.trials        = [];
  state.pumpEvents    = [];
  state.expStartTs    = 0;
  // ... 所有字段
}
```

---

## 自检清单（写完最后跑一遍）

- [ ] 桌面浏览器 1280×800 下完整流程跑一遍
- [ ] DevTools 切到 iPhone 12 视口跑一遍
- [ ] DevTools 切到 iPhone SE (375×667) 视口跑一遍
- [ ] 关闭音效跑一遍（验证静音不影响逻辑）
- [ ] 故意按错快捷键 / 不输被试编号 / 中途刷新页面，看是否优雅处理
- [ ] 完整跑一次后导出 CSV，用 Excel 打开看中文不乱码
- [ ] 用 pandas / R 读取 CSV 看主表能 parse
- [ ] 重新开始一次，确认数据完全清空
