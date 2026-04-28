---
name: psychology-experiment-builder
description: 制作单文件 HTML 形式的心理学经典行为实验任务，例如 Iowa Gambling Task (IGT)、Balloon Analogue Risk Task (BART)、Stroop、Go/No-go、N-back、视觉搜索、IAT、延迟折扣、Flanker、Posner cueing、信任博弈等。Use this skill whenever the user asks to build, design, or implement any psychology / cognitive science / behavioral experiment as a web page or HTML file — even if they don't say "skill" or "experiment task" explicitly. Triggers include phrases like "做一个心理学任务", "制作 BART/IGT/Stroop", "气球赌博任务", "爱荷华博弈", "实验范式", "behavioral task", "cognitive paradigm", "实验程序", "被试参与的网页", or any request mentioning a named paradigm above. Also use this skill when the user wants to add experiment-grade features to an existing task (CSV data export, reaction time logging, block design, randomization, sound effects, mobile compatibility, attention checks). Don't use this skill for non-experimental psychology content like quiz apps, mental-health chatbots, personality tests for entertainment, or generic data dashboards.
---

# Psychology Experiment Builder

构建**单文件 HTML** 形式的心理学经典行为实验任务，兼顾**研究严谨性**与**被试参与度**。输出可直接双击打开运行，可部署到任何静态托管，可被研究者改造、被讲师课堂演示、被被试在桌面或手机上完成。

## 何时使用

用户要求做经典行为实验范式时使用——典型如 IGT（爱荷华博弈）、BART（气球风险）、Stroop、Go/No-go、N-back、Flanker、Posner cueing、视觉搜索、IAT、延迟折扣、信任博弈、Ultimatum game、心理旋转、Mental Rotation 等。也适用于在已有实验里添加 CSV 导出、反应时记录、Block 设计、音效、手机适配等"实验级"功能。

不适用于趣味测验、心理测评 App、心理健康聊天机器人这类非研究用途。

## 核心理念

心理学实验任务是**两个用户**的产品：

1. **研究者**——需要可信的数据、可复现的设计、可分析的导出
2. **被试**——需要清晰的指引、流畅的操作、有动机继续做完

绝大多数学术实验程序为研究者优化、把被试当数据源；本 skill 反过来——**先把被试体验做到位，再确保数据完整**。这两件事不冲突，只是被传统实验心理学软件长期割裂。

被试体验差 → 注意力涣散 / 退出率高 / 反应噪声大 → 数据反而不可信。所以**视觉设计、动画反馈、音效、移动端适配不是装饰，是数据质量的一部分**。

## 工作流（5 步）

每次构建一个实验任务时，按这 5 步推进。**每一步都先读对应的 reference**，那里有具体的参数、配方与陷阱清单。

### Step 1 · 锁定范式参数

读 `references/paradigms.md`，找到用户要做的范式。如果范式在表中：直接用表里的参数（试次数、刺激集、爆炸概率等）和**核心因变量**（key DV）作为默认值，并在和用户对话时复述这些参数让其确认或调整。

如果范式**不在表中**：先问用户三个最关键的问题——「试次结构是什么？」「核心 DV 是什么？」「Block / 随机化怎么设计？」——确认后再开始写代码。

### Step 2 · 选定视觉风格

读 `references/visual-design.md`。**不要用默认的灰白蓝**。从 reference 里挑一个与任务气质匹配的风格主题（赌博任务用 Art Deco / Editorial；记忆任务用极简学术；社交任务用温暖手绘；时间压力任务用未来派霓虹），并在和用户确认时给出 2~3 个候选。

视觉决策要在写代码**之前**完成——先有 :root CSS 变量（颜色、字体、阴影），再写组件，否则后期统一替换很痛苦。

### Step 3 · 搭骨架

复制 `assets/skeleton.html` 作为起点。骨架已经包含：

- 5 个 page 切换系统（welcome / instructions / task / break / results）
- 顶部 HUD 容器
- 被试编号录入与校验
- CSV 导出函数（含 BOM、文件名规范、被试 ID 嵌入）
- Web Audio 合成器（充气声、爆炸声配方，可改）
- 静音开关 + M 快捷键
- 双层响应式断点（≤960px 平板 / ≤640px 手机）

骨架里所有"业务逻辑"都用 `// TODO(paradigm):` 标记。沿着 TODO 把任务专属的逻辑（刺激生成、判定规则、计分）填进去即可。

### Step 4 · 把动画 / 音效 / 反馈做满

读 `references/web-audio.md` 选音效配方。**关键反馈不能省**：

- 每个**决策瞬间**都要有视觉反馈（飘字、闪光、震动、粒子）
- **失败 / 错误**的反馈应当比**成功**更夸张（被试需要"感受到"代价）
- 任何延时 ≥ 200ms 的等待都要有 progress 提示
- 涉及空间位置的特效（爆炸、粒子）要从**元素的真实位置**出发，不要从舞台中心—— `getBoundingClientRect()` 拿到当前位置后再生成

### Step 5 · 移动端适配 + 数据导出 + 自检

读 `references/responsive.md` 和 `references/data-export.md` 完成最后一步：

- 在 ≤640px 断点下做完整检查（HUD 折叠、侧栏隐藏、按钮变大、键盘提示移除）
- CSV 必须包含被试 ID、所有可分析字段、原子级时间戳（如每次按键）、汇总区块
- 写完后读一遍 `references/pitfalls.md`，对照清单自检常见 bug

## 设计原则（七条铁律）

写代码时随时回到这七条。它们是从 IGT 和 BART 两个项目的迭代中提炼的，每一条都对应过真实踩过的坑。

1. **单文件部署**——HTML/CSS/JS 全在一个 `index.html`，只允许引用 Google Fonts CDN（可选）。不引入 React / Vue / 任何打包工具。被试不需要装环境，研究者不需要部署后端。

2. **CONFIG 集中化**——所有可调参数（试次数、时间限制、概率参数、奖励结构）放在 JS 顶部一个 `CONFIG` 对象里；颜色、字体、阴影放在 CSS `:root` 变量里。研究者改参数不需要看懂全部代码。

3. **数据完整性优先**——每次决策、每次原子动作（按键、注视点）都记录时间戳。即便用户只要"最简单的"导出，也要默认把详细数据写入 CSV——研究者后期改主意的成本远高于多导出几列。

4. **反馈即代价**——失败的视觉/音效反馈要比成功的更强烈，这不是惩罚被试，是让风险与代价**可感知**，让被试在内部模型中正确编码反馈。

5. **真实位置爆炸**——任何与元素位置相关的特效（爆炸、消散、粒子）都先用 `getBoundingClientRect()` 抓真实位置再生成。否则元素隐藏 / 缩放 / 漂移后特效会"飘"。

6. **内联 style 是定时炸弹**——`element.style.display = 'block'` 这种 inline style 优先级高于任何 CSS 类规则，会让 `.hidden` 类失效。能用 class 就用 class，必须用 inline style 时切换状态用 `removeProperty()`。

7. **音频上下文只能由用户手势创建**——浏览器自动播放策略要求 `AudioContext` 在用户首次点击/按键后才能 `resume()`。所以音频初始化必须挂在第一个用户事件上，不能在 `DOMContentLoaded` 里直接 new。

## 输出形式

完成后产出三件东西：

1. `index.html` ——单文件实验程序，放在 `/mnt/user-data/outputs/`
2. `README.md` ——含范式介绍、参数表、CSV 字段说明、参考文献、自定义指引
3. **简短的总结对话**——告诉用户你做了什么核心决策（视觉风格、范式参数、关键反馈设计），以及如果他们想改什么应该改 CONFIG 还是 :root 的什么变量

## 与用户对话的原则

- 范式参数**先确认再开工**，不要凭印象写一个错版本然后让用户改
- 视觉风格**给候选**，不要直接定（除非用户已经明确说了风格）
- 写完后**主动指出**：哪些参数在 CONFIG / 哪些颜色在 :root / 怎么改 Block 数 / 怎么单 Block 模式
- **不要堆砌专业术语**：用户可能是教师、研究生、临床心理师，不一定都熟悉 jsPsych / E-Prime / PsychoPy 的术语
