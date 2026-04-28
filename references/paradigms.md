# 经典心理学实验范式参数库

按"任务类型"分组列出 10 个最常被实现的范式。每条目包含：标准参数、关键因变量、随机化策略、原始引用。**直接复制这里的参数作为 CONFIG 默认值**，除非用户明确要求改。

---

## 风险决策类

### Iowa Gambling Task (IGT)

爱荷华博弈任务。Bechara 等人（1994）提出，研究腹内侧前额叶损伤患者的决策。

**标准参数**：
- 4 副牌：A、B（不利）、C、D（有利）
- 100 次试次，被试每次从 4 副牌中选一张
- A、B 牌：每张获得 +¥100，但平均每 10 张含高额惩罚（A: 5×−¥250；B: 1×−¥1250），净期望 −¥250 / 10 张
- C、D 牌：每张获得 +¥50，惩罚少（C: 5×−¥50；D: 1×−¥250），净期望 +¥250 / 10 张
- 起始账户：¥2000

**核心 DV**：
- **Net score** = (C + D 选择数) − (A + B 选择数)
- 按 5 个 block（每 20 试次）观察 Net score 随时间的变化趋势
- 健康被试通常在 block 3 之后开始倾向 C/D

**随机化**：每副牌的奖励 / 惩罚序列**固定**（这是 Bechara 原版关键特征，不能洗牌）；4 副牌的左右位置可以固定也可以反平衡。

**引用**：Bechara, A., Damasio, A. R., Damasio, H., & Anderson, S. W. (1994). *Cognition, 50*(1-3), 7–15.

---

### Balloon Analogue Risk Task (BART)

气球模拟风险任务。Lejuez 等人（2002）提出，是个体真实风险倾向的经典行为测量。

**标准参数**：
- 30 个气球（也有 20 / 90 的版本）
- 每按一次"充气"获 +¥1 潜在收益
- 爆炸临界点 *k* 在 [1, max] 中均匀随机抽取，达到 *k* 即爆炸，本轮归零
- 经典版只有一种气球，max = 128
- 三色版（更具研究价值）：红 max=8，黄 max=32，蓝 max=128，每色等量

**核心 DV**：
- **Adjusted average pumps** = 未爆炸气球的平均充气次数（这是 BART 的关键指标）
- 不要用所有气球的平均——爆炸轮的充气数被人为截断，会低估风险倾向

**随机化**：气球出现顺序 Fisher-Yates 随机洗牌；爆炸临界点每个气球独立抽取。

**引用**：Lejuez, C. W., Read, J. P., Kahler, C. W., et al. (2002). *Journal of Experimental Psychology: Applied, 8*(2), 75–84.

---

### 延迟折扣任务 (Delay Discounting Task, DDT)

测量个体对延迟奖励的折扣率。Kirby & Marakovic（1996）问卷版；也有调整法（adjusting amount）变体。

**标准参数（Kirby 27 题问卷版）**：
- 27 道二选一：每题给"现在 X 元 vs N 天后 Y 元"
- 三组难度：小奖励（$25–$35）、中奖励（$50–$60）、大奖励（$75–$85）
- 延迟从 7 天到 186 天不等

**核心 DV**：
- 折扣率 *k*（双曲线模型 `V = A / (1 + k·D)`），用最大似然或经典查表法
- 选择"立即"的比例

**随机化**：题目顺序随机；左右位置（立即 / 延迟在屏幕哪边）反平衡。

**引用**：Kirby, K. N., & Maraković, N. N. (1996). *Psychonomic Bulletin & Review, 3*(1), 100–104.

---

## 注意 / 抑制控制类

### Stroop Task

色词冲突任务。MacLeod（1991）综述。

**标准参数**：
- 刺激：4 个颜色词（红、绿、蓝、黄），用 4 种颜色呈现
- **一致条件**（congruent）：词义 = 字色（如红色的"红"）
- **不一致条件**（incongruent）：词义 ≠ 字色（如蓝色的"红"）
- 中性条件（可选）：用 XXXX 着色
- 任务：忽略词义，**报告字色**
- 通常 100–200 试次，一致与不一致约 1:1 或 1:2

**核心 DV**：
- **Stroop interference effect** = RT(incongruent) − RT(congruent)
- 错误率：incongruent 错误率显著高于 congruent

**随机化**：刺激完全随机；条件比例固定但顺序随机。

**实现要点**：键盘映射 4 键（如 D/F/J/K → 红/绿/蓝/黄），按键提示要在屏幕上**始终可见**。

**引用**：MacLeod, C. M. (1991). *Psychological Bulletin, 109*(2), 163–203.

---

### Go/No-go Task

抑制控制经典范式。

**标准参数**：
- 单一刺激位置，连续呈现
- **Go 刺激**（如字母 X）：80%（频率不平衡是关键，让被试形成"按键习惯"，从而真正考察抑制）
- **No-go 刺激**（如字母 K）：20%
- 刺激呈现 500 ms，刺激间间隔 ISI 1000–2000 ms 抖动
- 反应窗口：刺激消失后 500 ms

**核心 DV**：
- **Commission error rate** = No-go 试次的错误按键率（关键指标）
- Omission error rate = Go 试次的漏反应率
- Go 的反应时

**随机化**：Go/No-go 序列伪随机（确保 No-go 不连续出现）。

**引用**：Donders, F. C. (1969 [1868]); Eriksen & Schultz (1979).

---

### Flanker Task (Eriksen)

侧抑制任务。

**标准参数**：
- 5 个箭头（如 `>>>>>`），中心箭头是目标
- **一致**：`>>>>>` or `<<<<<`
- **不一致**：`>><>>` or `<<><<`
- 中性（可选）：`--<--`
- 100–200 试次
- 任务：报告**中心箭头方向**（左 / 右）

**核心 DV**：
- **Flanker interference** = RT(incongruent) − RT(congruent)
- 错误率差异

**引用**：Eriksen, B. A., & Eriksen, C. W. (1974). *Perception & Psychophysics, 16*(1), 143–149.

---

## 工作记忆类

### N-back Task

工作记忆经典连续任务。

**标准参数**：
- 刺激：单字母 / 数字 / 位置（visuospatial）
- 序列长度：每 block 20–30 试次
- N = 1, 2, 3（被试间或 block 间操纵）
- 刺激呈现 500 ms，ISI 2500 ms（典型）
- 任务：当前刺激是否与 N 步之前的相同？
- Target 比例约 25%（4 中有 1 是 match）

**核心 DV**：
- **d′**（信号检测论）—— 推荐 over 简单正确率，因为能分离敏感性与决策标准
- Hit rate / False alarm rate
- 反应时

**实现要点**：要含**练习 block**——N-back 真的不直观，没练习数据会很噪。

**引用**：Kirchner (1958); Owen et al. (2005). *Human Brain Mapping*.

---

## 空间注意类

### Posner Cueing Task

注意定向。Posner（1980）。

**标准参数**：
- 屏幕中心固定点 + 左右两个方框
- **Cue**：中央箭头（内源性）或方框闪烁（外源性）指向某一侧，呈现 100–500 ms
- **Target**：cue 后 100–800 ms 出现在某一方框中
- **Valid**（cue 与 target 同侧）：80%
- **Invalid**（异侧）：20%
- 任务：检测 target 出现（按键）或辨别 target

**核心 DV**：
- **Validity effect** = RT(invalid) − RT(valid)
- 区分 facilitation（valid 加速）与 cost（invalid 减慢）

**引用**：Posner, M. I. (1980). *Quarterly Journal of Experimental Psychology, 32*(1), 3–25.

---

### Visual Search Task

视觉搜索。Treisman 特征整合理论。

**标准参数**：
- **Set size**：4 / 8 / 16 / 32（操纵参数）
- **Feature search**（弹出）：目标与干扰在单一特征不同（红色 O 在绿色 O 中）
- **Conjunction search**（联合）：目标 = 两特征联合（红色 X 在红绿色 O 与红绿色 X 中）
- Target 出现概率 50%
- 任务：target 是否存在（present / absent）

**核心 DV**：
- **Search slope** = RT 对 set size 的回归斜率
- Feature search slope ≈ 0（平行搜索）
- Conjunction search slope ~ 20–30 ms/item（系列搜索）

**引用**：Treisman, A. M., & Gelade, G. (1980). *Cognitive Psychology, 12*(1), 97–136.

---

## 社会决策类

### Trust Game / Investment Game

信任与互惠。Berg, Dickhaut, & McCabe（1995）。

**标准参数（一次性版）**：
- 投资者获得 ¥10 启动资金
- 选择给受托人的金额 X ∈ [0, 10]
- 实验者把 X **三倍化** 转给受托人（受托人得 3X）
- 受托人决定返还多少 Y ∈ [0, 3X]
- 投资者最终获得 (10 − X + Y)，受托人最终获得 (3X − Y)
- 重复版：10–20 轮 vs 同一对手 / 不同对手

**核心 DV**：
- 投资者的转账金额 X（信任度）
- 受托人返还比例 Y / 3X（互惠度）

**随机化**：受托人可以是真人（双盲实验）也可以是计算机预设策略（更易操纵）。

**引用**：Berg, J., Dickhaut, J., & McCabe, K. (1995). *Games and Economic Behavior, 10*(1), 122–142.

---

## 范式快速选择表

| 用户提到的关键词 | 对应范式 | 主要 DV |
|---|---|---|
| 风险 / 赌博 / 决策 / 牌堆 | IGT | Net score (C+D−A−B) |
| 气球 / 充气 / 爆炸风险 | BART | Adjusted avg. pumps |
| 折扣 / 即时奖励 / 等待 | DDT | 折扣率 *k* |
| 颜色 / 字色干扰 / 冲突 | Stroop | RT(incon) − RT(con) |
| 抑制 / 按键 / 不要按 | Go/No-go | Commission error rate |
| 箭头 / 侧翼 / 干扰 | Flanker | RT 干扰量 |
| 工作记忆 / 序列匹配 | N-back | d′ |
| 注意定向 / 提示 / 朝向 | Posner | RT(invalid) − RT(valid) |
| 搜索 / 找目标 / 弹出 | Visual Search | Search slope |
| 信任 / 投资 / 合作 | Trust Game | 转账金额 X |

---

## 不在表中的范式怎么办

如果用户提到的范式不在上述列表（例如 IAT 内隐联想、心理旋转、Mental Rotation、Ultimatum game、Dictator game、Eyes Test、Cyberball 排斥、Probabilistic Reversal Learning），先和用户确认这三件事再写代码：

1. **试次结构**：每个试次发生什么？刺激怎么呈现？反应是什么？
2. **核心因变量**：研究者关心什么数？平均反应时？正确率？某种偏差分？
3. **随机化策略**：什么需要随机？什么需要平衡？什么需要固定？

这三个问题的答案直接决定 CONFIG 对象、CSV 字段、results 页的统计图。
