# Web Audio 音效合成配方

**核心原则**：实验任务的音效要**实时合成**，不要引用 mp3 / wav 文件。原因：

1. 单文件部署不能依赖外部资源
2. 合成的声音可以参数化（音高随充气次数变化、根据正确性切换）
3. 文件音效在不同系统响度差异大，合成可控

---

## 通用基础设施（必须先放）

```javascript
let audioCtx     = null;
let soundEnabled = true;

function ensureAudio() {
  if (!audioCtx) {
    try {
      audioCtx = new (window.AudioContext || window.webkitAudioContext)();
    } catch (e) { return null; }
  }
  if (audioCtx.state === 'suspended') audioCtx.resume();
  return audioCtx;
}

// 关键：浏览器自动播放策略要求 AudioContext 在用户首次手势后创建
function primeAudioOnFirstGesture() {
  const fn = () => { if (soundEnabled) ensureAudio(); };
  document.addEventListener('click', fn, { once: false });
  document.addEventListener('keydown', fn, { once: false });
}

// 噪声 buffer 工具（多个配方都要用）
function makeNoise(duration, decayTimeConstant) {
  const ctx = audioCtx;
  const n   = Math.floor(ctx.sampleRate * duration);
  const buf = ctx.createBuffer(1, n, ctx.sampleRate);
  const d   = buf.getChannelData(0);
  const tau = ctx.sampleRate * decayTimeConstant;
  for (let i = 0; i < n; i++) {
    d[i] = (Math.random() * 2 - 1) * Math.exp(-i / tau);
  }
  return buf;
}
```

调用 `primeAudioOnFirstGesture()` 一次（在 IIFE 末尾），其它 `playXxx()` 函数才能在第一次按键 / 点击之后正常工作。

---

## 9 个常用配方

### 1. 充气声（"噗呲"，BART 用过）

带通滤波白噪声 + 三角波微"啾"，**音高随次数递增**让张力可感知：

```javascript
function playPump(pumpNo) {
  if (!soundEnabled) return;
  const ctx = ensureAudio(); if (!ctx) return;
  const t = ctx.currentTime, dur = 0.12;

  // 主层：带通噪声
  const noise = ctx.createBufferSource();
  noise.buffer = makeNoise(dur, 0.025);
  const baseFreq = 720 + Math.min(pumpNo * 24, 1200);
  const bp = ctx.createBiquadFilter();
  bp.type = 'bandpass'; bp.Q.value = 4;
  bp.frequency.setValueAtTime(baseFreq, t);
  bp.frequency.exponentialRampToValueAtTime(baseFreq * 1.45, t + 0.05);
  const g1 = ctx.createGain();
  g1.gain.setValueAtTime(0.18, t);
  g1.gain.exponentialRampToValueAtTime(0.001, t + dur);
  noise.connect(bp); bp.connect(g1); g1.connect(ctx.destination);
  noise.start(t); noise.stop(t + dur);

  // 副层：三角波微啾
  const osc = ctx.createOscillator();
  osc.type = 'triangle';
  const oscFreq = 240 + Math.min(pumpNo * 9, 380);
  osc.frequency.setValueAtTime(oscFreq, t);
  osc.frequency.exponentialRampToValueAtTime(oscFreq * 1.55, t + 0.06);
  const g2 = ctx.createGain();
  g2.gain.setValueAtTime(0.04, t);
  g2.gain.exponentialRampToValueAtTime(0.001, t + 0.08);
  osc.connect(g2); g2.connect(ctx.destination);
  osc.start(t); osc.stop(t + 0.08);
}
```

### 2. 爆炸声（三层叠加，BART 用过）

高频咔嚓 + 大噪声爆裂 + 低频轰鸣：

```javascript
function playPop() {
  if (!soundEnabled) return;
  const ctx = ensureAudio(); if (!ctx) return;
  const t = ctx.currentTime;

  // (1) 极短高频咔嚓：起始锐度
  const click = ctx.createOscillator();
  click.type = 'square'; click.frequency.value = 2400;
  const cg = ctx.createGain();
  cg.gain.setValueAtTime(0.18, t);
  cg.gain.exponentialRampToValueAtTime(0.001, t + 0.018);
  click.connect(cg); cg.connect(ctx.destination);
  click.start(t); click.stop(t + 0.022);

  // (2) 大噪声爆裂，低通频率下扫
  const dur = 0.42;
  const noise = ctx.createBufferSource();
  noise.buffer = makeNoise(dur, 0.06);
  const lp = ctx.createBiquadFilter();
  lp.type = 'lowpass'; lp.Q.value = 1;
  lp.frequency.setValueAtTime(3500, t);
  lp.frequency.exponentialRampToValueAtTime(220, t + 0.32);
  const ng = ctx.createGain();
  ng.gain.setValueAtTime(0.42, t);
  ng.gain.exponentialRampToValueAtTime(0.001, t + dur);
  noise.connect(lp); lp.connect(ng); ng.connect(ctx.destination);
  noise.start(t); noise.stop(t + dur);

  // (3) 低频"嘭"
  const osc = ctx.createOscillator(); osc.type = 'sine';
  osc.frequency.setValueAtTime(180, t);
  osc.frequency.exponentialRampToValueAtTime(40, t + 0.22);
  const og = ctx.createGain();
  og.gain.setValueAtTime(0.5, t);
  og.gain.exponentialRampToValueAtTime(0.001, t + 0.26);
  osc.connect(og); og.connect(ctx.destination);
  osc.start(t); osc.stop(t + 0.28);
}
```

### 3. 正确反馈（Stroop / N-back / Go-NoGo 命中）

短促上行二音，让被试感觉"对了"：

```javascript
function playCorrect() {
  if (!soundEnabled) return;
  const ctx = ensureAudio(); if (!ctx) return;
  const t = ctx.currentTime;
  [659.25, 987.77].forEach((freq, i) => {  // E5 → B5
    const osc = ctx.createOscillator(); osc.type = 'sine';
    osc.frequency.value = freq;
    const g = ctx.createGain();
    g.gain.setValueAtTime(0, t + i * 0.06);
    g.gain.linearRampToValueAtTime(0.18, t + i * 0.06 + 0.01);
    g.gain.exponentialRampToValueAtTime(0.001, t + i * 0.06 + 0.18);
    osc.connect(g); g.connect(ctx.destination);
    osc.start(t + i * 0.06); osc.stop(t + i * 0.06 + 0.2);
  });
}
```

### 4. 错误反馈（按错键、commission error）

低沉下行二音，比正确更"沉"：

```javascript
function playWrong() {
  if (!soundEnabled) return;
  const ctx = ensureAudio(); if (!ctx) return;
  const t = ctx.currentTime;
  const osc = ctx.createOscillator(); osc.type = 'sawtooth';
  osc.frequency.setValueAtTime(220, t);
  osc.frequency.exponentialRampToValueAtTime(110, t + 0.25);
  const g = ctx.createGain();
  g.gain.setValueAtTime(0.18, t);
  g.gain.exponentialRampToValueAtTime(0.001, t + 0.3);
  osc.connect(g); g.connect(ctx.destination);
  osc.start(t); osc.stop(t + 0.32);
}
```

### 5. 翻牌 / 抽卡（IGT 用过）

滤波短脉冲，模拟扑克牌摩擦：

```javascript
function playCardFlip() {
  if (!soundEnabled) return;
  const ctx = ensureAudio(); if (!ctx) return;
  const t = ctx.currentTime;
  const noise = ctx.createBufferSource();
  noise.buffer = makeNoise(0.08, 0.015);
  const hp = ctx.createBiquadFilter();
  hp.type = 'highpass'; hp.frequency.value = 2000;
  const g = ctx.createGain();
  g.gain.setValueAtTime(0.12, t);
  g.gain.exponentialRampToValueAtTime(0.001, t + 0.08);
  noise.connect(hp); hp.connect(g); g.connect(ctx.destination);
  noise.start(t); noise.stop(t + 0.08);
}
```

### 6. 金币入账（任何金钱奖励）

二音 + 高频亮泽：

```javascript
function playCoin() {
  if (!soundEnabled) return;
  const ctx = ensureAudio(); if (!ctx) return;
  const t = ctx.currentTime;
  [880, 1760].forEach((freq, i) => {
    const osc = ctx.createOscillator(); osc.type = 'sine';
    osc.frequency.value = freq;
    const g = ctx.createGain();
    g.gain.setValueAtTime(0, t + i * 0.04);
    g.gain.linearRampToValueAtTime(0.12, t + i * 0.04 + 0.005);
    g.gain.exponentialRampToValueAtTime(0.001, t + i * 0.04 + 0.16);
    osc.connect(g); g.connect(ctx.destination);
    osc.start(t + i * 0.04); osc.stop(t + i * 0.04 + 0.18);
  });
}
```

### 7. 倒计时 tick（反应时窗口、N-back ISI）

每秒 1 次的低响 tick：

```javascript
function playTick() {
  if (!soundEnabled) return;
  const ctx = ensureAudio(); if (!ctx) return;
  const t = ctx.currentTime;
  const osc = ctx.createOscillator(); osc.type = 'sine';
  osc.frequency.value = 1000;
  const g = ctx.createGain();
  g.gain.setValueAtTime(0.06, t);
  g.gain.exponentialRampToValueAtTime(0.001, t + 0.04);
  osc.connect(g); g.connect(ctx.destination);
  osc.start(t); osc.stop(t + 0.05);
}
```

### 8. 关卡 / Block 完成

四音上行琶音：

```javascript
function playLevelUp() {
  if (!soundEnabled) return;
  const ctx = ensureAudio(); if (!ctx) return;
  const t = ctx.currentTime;
  [523, 659, 784, 1047].forEach((freq, i) => {  // C E G C
    const osc = ctx.createOscillator(); osc.type = 'triangle';
    osc.frequency.value = freq;
    const g = ctx.createGain();
    g.gain.setValueAtTime(0, t + i * 0.1);
    g.gain.linearRampToValueAtTime(0.16, t + i * 0.1 + 0.02);
    g.gain.exponentialRampToValueAtTime(0.001, t + i * 0.1 + 0.4);
    osc.connect(g); g.connect(ctx.destination);
    osc.start(t + i * 0.1); osc.stop(t + i * 0.1 + 0.45);
  });
}
```

### 9. 注视点 / 警示音（试次开始）

非常短的 tick：

```javascript
function playFixation() {
  if (!soundEnabled) return;
  const ctx = ensureAudio(); if (!ctx) return;
  const t = ctx.currentTime;
  const osc = ctx.createOscillator(); osc.type = 'sine';
  osc.frequency.value = 440;
  const g = ctx.createGain();
  g.gain.setValueAtTime(0.08, t);
  g.gain.exponentialRampToValueAtTime(0.001, t + 0.08);
  osc.connect(g); g.connect(ctx.destination);
  osc.start(t); osc.stop(t + 0.1);
}
```

---

## 静音开关

骨架已经包含了，但要点是：

```javascript
function setSoundEnabled(on) {
  soundEnabled = on;
  // 更新 UI 状态（按钮 class、ON/OFF 文字）
  const btn = document.getElementById('soundToggle');
  if (btn) {
    btn.classList.toggle('muted', !on);
    btn.querySelector('.sound-state').textContent = on ? 'ON' : 'OFF';
  }
  if (on) ensureAudio();
}

// 全局 M 键切换
document.addEventListener('keydown', e => {
  if (e.key && e.key.toLowerCase() === 'm' && !e.target.matches('input,textarea')) {
    setSoundEnabled(!soundEnabled);
  }
});
```

---

## 配方选择速查

| 实验场景 | 用哪个配方 |
|---|---|
| BART 充气 | playPump(n) |
| BART 爆炸 | playPop() |
| IGT 翻牌 | playCardFlip() |
| Stroop / Flanker 正确 | playCorrect() |
| Stroop / Flanker 错误 | playWrong() |
| Go/No-go commission error | playWrong() |
| 任何金钱奖励 | playCoin() |
| N-back ISI | playTick() 或 playFixation() |
| Block 结束 | playLevelUp() |
| 试次开始注视点 | playFixation() |

---

## 不要做的事

- 不要在每个试次都创建新的 `AudioContext`——浏览器有 6 个上下文上限，会爆
- 不要在 `playXxx()` 里 `await` 任何东西——音效要立即开始才显得"和动作同步"
- 不要把 gain 设为 1.0——做实验的环境通常很安静，0.15~0.5 已经很大
- 不要在没有用户手势前调 `ensureAudio()`——会被浏览器拒绝
