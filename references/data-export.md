# 实验数据导出规范

研究者真正会用导出文件去做分析（`pandas.read_csv`、`read.csv` in R、SPSS import）。三个铁律：

1. **CSV 而不是 JSON**——研究者基本上都会用统计软件，CSV 是通用语言
2. **UTF-8 with BOM**——否则 Excel 在中文环境下打开会乱码
3. **被试 ID 嵌入文件名 + 内容**——拿到一堆文件时不能靠记忆区分

---

## 文件命名

```
<TaskName>_<participant_id>_<YYYYMMDD>_<HHMMSS>.csv
```

例：`BART_P001_20260429_143025.csv`

```javascript
function pad2(n) { return n < 10 ? '0' + n : '' + n; }
function nowStamp() {
  const d = new Date();
  return d.getFullYear() + pad2(d.getMonth()+1) + pad2(d.getDate())
    + '_' + pad2(d.getHours()) + pad2(d.getMinutes()) + pad2(d.getSeconds());
}
function sanitizeForFilename(s) {
  // 只允许字母、数字、下划线、连字符；最多 32 字符
  return String(s).replace(/[^a-zA-Z0-9_\-]/g, '_').slice(0, 32) || 'anon';
}
const filename = 'BART_' + sanitizeForFilename(state.participantId) + '_' + nowStamp() + '.csv';
```

---

## CSV 三段式结构

实验数据 CSV 应该分三个区块，用空行分隔。这样 pandas 读取 `header=0, skip_blank_lines=False` 时仍能找到主表，研究者眼看也清楚：

```
# Section 1 主表：每行一个试次
participant_id,trial,block,condition,...
P001,1,1,congruent,...
P001,2,1,incongruent,...
...

# Section 2 汇总：按条件聚合
# SUMMARY · 汇总
condition,n,mean_rt,accuracy,...
congruent,80,612.3,0.96
incongruent,80,743.1,0.89

# Section 3 总体 + 元数据
# OVERALL · 总体
total_trials,160
mean_rt_all,677.7
experiment_start_iso,2026-04-29T14:30:25.000Z
experiment_end_iso,2026-04-29T14:42:11.000Z

# Section 4（可选）原子事件：每行一次按键 / 注视点 / 充气
# RAW EVENTS · 原子记录
trial,event_type,t_ms_since_start,...
```

---

## 主表必须包含的字段

不论什么范式，**这 6 列必须有**：

| 字段 | 类型 | 说明 |
|---|---|---|
| `participant_id` | string | 被试编号，每行都要写（不要只写第一行） |
| `trial` | int | 1-based 试次序号 |
| `block` | int | block 编号（1-based） |
| `rt_ms_since_start` | int | 距实验开始的总毫秒数（用于序列分析） |
| `trial_duration_ms` | int | 本试次耗时 |
| `iso_timestamp` | string | 本试次开始的 ISO 时间戳（可选但推荐） |

之后是范式专属字段——见各范式 README 模板。

---

## 范式专属字段模板

### IGT

```
trial, block, deck_chosen, win, loss, net, balance_after
```

### BART

```
trial, block, balloon_color, breakpoint, pumps, exploded, earned, balance_after
```

注意 `breakpoint`（爆炸临界值）也要导出——研究者可能想做"经过临界点附近才爆炸 vs 远未到"的精细分析。

### Stroop / Flanker

```
trial, block, stimulus, condition (congruent/incongruent), correct_response, response, rt_ms, correct
```

### Go/No-go

```
trial, block, stimulus, trial_type (go/nogo), responded, rt_ms, correct
```

注意 No-go 试次没有反应时——记 `rt_ms = NA` 或 `0`，但要明确文档约定。

### N-back

```
trial, block, n_level, stimulus, is_target, responded, rt_ms, correct
```

### Posner

```
trial, block, cue_side, target_side, validity (valid/invalid/neutral), soa_ms, rt_ms, correct
```

### Visual Search

```
trial, block, search_type (feature/conjunction), set_size, target_present, rt_ms, correct
```

### Trust Game

```
trial, block, role (investor/trustee), endowment, transfer_amount, multiplied, returned, payoff_self, payoff_other
```

---

## 完整导出函数（可直接用）

```javascript
function exportCSV() {
  const rows = [];

  // 1. 主表表头 + 数据
  rows.push([
    'participant_id','trial','block','condition',
    'response','rt_ms','correct','trial_duration_ms','rt_ms_since_start'
  ]);
  state.trials.forEach(t => {
    rows.push([
      state.participantId, t.trial, t.block, t.condition,
      t.response, t.rtMs, t.correct ? 1 : 0,
      t.trialDurationMs, t.rtMsSinceStart
    ]);
  });

  // 2. 汇总（按条件）
  rows.push([]);
  rows.push(['# SUMMARY · 汇总（按条件聚合）']);
  rows.push(['condition','n','mean_rt','sd_rt','accuracy']);
  const stats = computeStatsByCondition();
  Object.keys(stats).forEach(cond => {
    const s = stats[cond];
    rows.push([cond, s.n, s.meanRt.toFixed(2), s.sdRt.toFixed(2), s.accuracy.toFixed(3)]);
  });

  // 3. 总体 + 元数据
  rows.push([]);
  rows.push(['# OVERALL · 总体']);
  rows.push(['total_trials', state.trials.length]);
  rows.push(['mean_rt_all', stats._all.meanRt.toFixed(2)]);
  rows.push(['accuracy_all', stats._all.accuracy.toFixed(3)]);
  rows.push(['experiment_start_iso', new Date(state.expStartTs).toISOString()]);
  rows.push(['experiment_end_iso', new Date().toISOString()]);

  // 4. 原子事件（可选）
  if (state.events && state.events.length) {
    rows.push([]);
    rows.push(['# RAW EVENTS · 原子记录']);
    rows.push(['trial', 'event_type', 't_ms_since_start']);
    state.events.forEach(e => rows.push([e.trial, e.type, e.tMs]));
  }

  // 转成 CSV 字符串
  const csv = rows.map(r => r.map(escapeCSV).join(',')).join('\r\n');
  
  // 加 BOM，让 Excel 正确识别 UTF-8
  const blob = new Blob(['\ufeff' + csv], { type: 'text/csv;charset=utf-8;' });
  const url = URL.createObjectURL(blob);
  const a = document.createElement('a');
  a.href = url;
  a.download = 'TaskName_' + sanitizeForFilename(state.participantId) + '_' + nowStamp() + '.csv';
  document.body.appendChild(a);
  a.click();
  setTimeout(() => {
    document.body.removeChild(a);
    URL.revokeObjectURL(url);
  }, 100);
}

function escapeCSV(v) {
  if (v === null || v === undefined) return '';
  const s = String(v);
  if (/[,"\r\n]/.test(s)) return '"' + s.replace(/"/g, '""') + '"';
  return s;
}
```

---

## 反应时记录的精度问题

`Date.now()` 精度大约 1ms，对绝大多数行为实验够用。但要注意：

- **不要**用 `setTimeout(fn, 1000)` 然后 `Date.now()` 算反应时——setTimeout 不准
- **要**直接在按键事件里 `const rt = Date.now() - state.stimulusOnsetTs;`
- 想做亚毫秒精度的研究（罕见），用 `performance.now()`

记录时：

```javascript
state.stimulusOnsetTs = Date.now();
// 等待按键...

document.addEventListener('keydown', e => {
  if (validResponse(e.key)) {
    const rt = Date.now() - state.stimulusOnsetTs;
    state.trials.push({ ..., rtMs: rt });
  }
});
```

---

## 反应时窗口超时怎么记

如果范式有反应时窗口（比如 Go/No-go 给 800ms 反应窗口），超时后：

- `rt_ms = NA` 或者特殊值如 `-1`
- `responded = 0`
- `correct = (trial_type === 'nogo') ? 1 : 0`  ← Go 试次超时算错，No-go 超时算对

**导出时记得在 README 里说明这些约定**，否则研究者会困惑。

---

## 不要做的事

- 不要把 CSV 字段名写中文（pandas 处理 UTF-8 列名有时会出错；可以在 README 里给中文翻译）
- 不要把多列合并成 JSON 字符串塞进一列（这违反"宽表"原则，让 R / SPSS 难处理）
- 不要在导出按钮上加 `confirm()` 确认框——研究者要批量导出几十个文件
- 不要默认覆盖文件——浏览器自己处理重名（追加 `(1)`, `(2)`），不要试图干预
- 不要导出后清空数据——研究者可能想再导一次（增加列、改格式）
