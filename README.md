# Psychology Experiment Builder

> 一个 Claude Skill，用来快速构建**单文件 HTML** 形式的心理学经典行为实验任务。

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Skill](https://img.shields.io/badge/Type-Claude%20Skill-D97757)](https://www.anthropic.com)

## 这个 Skill 能做什么

让 Claude 一句话就能为你生成一个**研究级别的心理学实验程序**：

- 经典范式：IGT、BART、Stroop、Go/No-go、N-back、Flanker、Posner cueing、视觉搜索、IAT、延迟折扣、信任博弈等
- 单文件 `index.html`，双击即可运行，零依赖
- 内置 7 套视觉风格、9 个 Web Audio 音效配方
- 自动生成符合研究规范的 CSV 导出（含被试 ID、反应时、原子事件记录）
- 桌面 + 平板 + 手机响应式适配
- 配有 README、参考文献引用、参数表

只要对 Claude 说：

> 帮我做一个 Stroop 实验，用极简学术风格

它会自动调用本 Skill，按规范的范式参数、视觉设计、数据导出标准帮你生成。

## 演示

仓库里 `examples/BART/` 是用本 Skill 制作的一个完整气球模拟风险任务（Balloon Analogue Risk Task）——直接打开 `examples/BART/index.html` 即可体验。

## 安装

### 方式 1 · 直接下载 .skill 文件（推荐）

1. 在 [Releases](../../releases) 页面或仓库根目录下载 `psychology-experiment-builder.skill`
2. 进入 Claude.ai → **Settings → Capabilities → Skills**
3. 点击 **Upload skill**，选择刚下载的 `.skill` 文件
4. 完成。下次和 Claude 对话提到任何心理学实验任务，本 Skill 会自动触发

### 方式 2 · 自己打包

如果你想自己改一改再打包：

```bash
git clone https://github.com/<your-username>/psychology-experiment-builder.git
cd psychology-experiment-builder
# 修改 SKILL.md 或 references/ 里的内容
# 然后压缩为 zip，重命名为 .skill
zip -r psychology-experiment-builder.skill SKILL.md assets/ references/
```

### 方式 3 · Claude Code

```bash
mkdir -p ~/.claude/skills
cp -r psychology-experiment-builder ~/.claude/skills/
```

## 仓库结构

```
psychology-experiment-builder/
├── SKILL.md                     主入口（5 步工作流 + 7 条铁律）
├── assets/
│   └── skeleton.html            单文件 HTML 骨架（22 个 TODO 标记待替换）
├── references/                  详细参考文档
│   ├── paradigms.md             10 个经典范式的标准参数 + 核心 DV
│   ├── visual-design.md         7 套预制配色 + 风格选择决策表
│   ├── web-audio.md             9 个音效合成配方
│   ├── data-export.md           CSV 三段式 + 各范式专属字段模板
│   ├── responsive.md            14 项手机端检查清单
│   └── pitfalls.md              15 个真实踩过的坑 + 修复方案
└── examples/
    └── BART/                    完整示例：气球模拟风险任务
        ├── index.html
        └── README.md
```

## 设计理念

心理学实验任务是**两个用户**的产品：

1. **研究者**——需要可信的数据、可复现的设计、可分析的导出
2. **被试**——需要清晰的指引、流畅的操作、有动机继续做完

绝大多数学术实验程序为研究者优化、把被试当数据源；本 Skill 反过来——**先把被试体验做到位，再确保数据完整**。视觉设计、动画反馈、音效、移动端适配不是装饰，是数据质量的一部分（被试体验差 → 注意力涣散 / 退出率高 / 反应噪声大 → 数据反而不可信）。

## 如何使用（典型工作流）

1. **告诉 Claude 你想做什么实验**：

   > 帮我做一个 BART 任务，用 Editorial Bauhaus 风格，30 个气球分两个 Block。

2. **Claude 会按 SKILL.md 的 5 步工作流推进**：
   - 锁定范式参数（参考 `references/paradigms.md`）
   - 选定视觉风格（参考 `references/visual-design.md`）
   - 复制骨架并填入 paradigm-specific 逻辑
   - 加上视觉特效与音效（参考 `references/web-audio.md`）
   - 移动端适配 + CSV 导出 + 自检（参考 `references/responsive.md`、`data-export.md`、`pitfalls.md`）

3. **得到产出**：
   - `index.html` —— 单文件实验程序
   - `README.md` —— 任务说明、参数表、CSV 字段、参考文献

## 已支持的实验范式

| 范式 | 中文名 | 参数表 |
|---|---|---|
| Iowa Gambling Task | 爱荷华博弈 | ✅ |
| BART | 气球模拟风险 | ✅ |
| Stroop | 色词冲突 | ✅ |
| Go/No-go | 抑制控制 | ✅ |
| Flanker | 侧抑制 | ✅ |
| N-back | 工作记忆 | ✅ |
| Posner Cueing | 注意定向 | ✅ |
| Visual Search | 视觉搜索 | ✅ |
| Delay Discounting | 延迟折扣 | ✅ |
| Trust Game | 信任博弈 | ✅ |

不在表中的范式也支持——Claude 会向你确认试次结构、核心因变量、随机化策略，然后从骨架推导。

## 贡献

欢迎提 Issue 或 Pull Request。最有价值的贡献方向：

- **新增范式参数**：在 `references/paradigms.md` 加入新范式的标准参数和核心 DV
- **新增视觉风格**：在 `references/visual-design.md` 添加新的预制配色块
- **新增音效配方**：在 `references/web-audio.md` 添加 Web Audio 合成代码
- **新增示例实现**：在 `examples/` 提交用本 Skill 做出的实验
- **报告 bug**：在 `references/pitfalls.md` 补充新踩到的坑及修复方案

## 许可证

[MIT License](LICENSE) · 你可以自由用于教学、研究、商业项目。

## 引用

如果本 Skill 在你的研究中起到了作用，可以这样引用（可选）：

```bibtex
@software{psych_experiment_builder_2026,
  author = {周一不上班},
  title  = {Psychology Experiment Builder: A Claude Skill for Building Behavioral Experiments},
  year   = {2026},
  url    = {https://github.com/conglinxiumu-ops/psychology-experiment-builder}
}
```

各范式本身的原始文献请参考 `references/paradigms.md` 中每个范式条目末尾的引用条目。

