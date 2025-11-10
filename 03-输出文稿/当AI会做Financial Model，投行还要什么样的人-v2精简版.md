# 当AI会做Financial Model，投行还要什么样的人？

**字数统计：**约2600字
**阅读时间：**6 分钟
**版本：**v2（精简版）
**创建时间：**2025-11-04

---

![年轻分析师工作场景](https://images.unsplash.com/photo-1553877522-43269d4ea984?w=900&h=383&fit=crop)

## 10 分钟，AI做完了一个DCF

2025 年 9 月，纽约某投行。

VP在Shortcut AI里输入："给我做一个[某零售公司]的DCF估值，用最近三年的财报数据。"

10 分钟后，完整的DCF模型出现：三张表、FCF计算、WACC、终值，连sensitivity table都有。

VP把文件发给Analyst："Check一下，明天早上要用。"

第二天早上，Analyst冲进办公室："这个模型有问题。三个致命错误：Revenue和COGS有circular reference，terminal growth rate设成8%但行业GDP增速才3%，财年和自然年搞混了。"

VP愣了两秒："还好你查出来了。"

那天下午，Analyst花了 3 小时修复AI的错误。

一周后，VP在团队会上说："以后所有模型都要人double check。**AI会做，但不会查。我们需要能发现错误的人。**"

虽然这是虚构场景，但类似的事每天都在投行发生。

---

## 2025 年的AI，到底能做什么？

![团队讨论数据分析](https://images.unsplash.com/photo-1600880292089-90a7e086ee0c?w=900&h=600&fit=crop)

过去一年，金融AI工具一个接一个冒出来。我调研了几个最火的：

**Claude for Financial Services（2025 年 7 月发布）**

Anthropic专门为金融行业推出，和Excel深度集成。在Financial Modeling World Cup中通过 7 关中的 5 关，准确率 83%。挪威央行用了之后，生产力提升 20%，节省 21.3 万小时。

**Shortcut AI**

专门做financial modeling，真正能读写.xlsx文件。10 分钟完成Excel World Championship案例，得分 80%+，而人类平均要 100 分钟。有VP评价："就像口袋里随时有个Analyst。"

**Hebbia**

主打文档生成，从原始数据直接生成pitch deck和CIM。Centerview Partners、Charlesbank这些顶尖投行都在用。

### AI的能力边界

**✅ AI能做：**
- 数据提取、标准模板、格式化、重复计算

**❌ AI做不了：**
- 判断假设合理性（不知道5%还是15%的growth更合理）
- 发现逻辑矛盾（不会challenge"revenue降但margin升"）
- 行业知识应用（不懂不同行业的合理区间）
- 创意性方案（不会问"有没有考虑这个交易结构？"）

### AI常犯的三类错误

**错误1：公式链接问题** - Circular reference、硬编码、公式断链

**错误2：假设不合理** - Growth rate过高、WACC明显不对、Depreciation不符惯例

**错误3：时间线混乱** - 财年自然年混淆、Q4数据对不上

有个数据：88%的Excel模型至少有1%错误。AI在复杂计算中引入新错误的概率依然很高。

**投行现在面临的问题不是"AI会不会做模型"，而是"谁来查AI的模型？"**

---

## 投行需要什么样的人？

![职场导师指导](https://images.unsplash.com/photo-1522071820081-009f0129c71c?w=900&h=600&fit=crop)

AI改变的不是"要不要人"，而是"要什么样的人"。

### 技能1：Excel Debugging —— 找出AI的错误

AI生成模型 10 分钟，检查可能要 3 小时。

以前，Analyst的工作是"从零做模型"。现在，是"检查AI做的模型，找出所有bug"。

**需要什么能力？**
- 快速定位公式错误（circular reference、hardcode）
- 识别不合理假设（WACC = 2%一眼看出不对）
- 发现时间线不一致（财年vs.自然年混淆）

**典型场景：**某Analyst检查AI生成的LBO模型，发现debt schedule还款顺序错了。AI把Revolver和Term Loan优先级搞反了。这个错误会导致整个杠杆率计算和return分析全废。

**这就是AI做不到的——它不懂"行业惯例"。**

### 技能2：Prompt Engineering for Finance

会提问的人，能让AI产出质量高10倍。

很多人以为用AI就是"随便打几个字"。错了。

**需要什么能力？**
- 写清楚业务背景（不是"做DCF"，而是"为SaaS公司做DCF，ARR $50M，增长30%"）
- 明确假设要求（"用行业中位数margin"而非"用合理假设"）
- 提供参考案例（"用类似[某公司]IPO的估值方法"）

好的prompt能让AI少犯一半错误。

### 技能3：Judgment & Taste —— 知道何时challenge AI

AI不懂"常识"和"行业经验"。它只会计算和生成，不会判断和质疑。

**需要什么能力？**
- 知道何时AI的输出"看起来对，但不对"
- 能提出AI想不到的交易结构
- 能基于行业经验调整假设

**典型场景：**某Associate review AI生成的comp set，发现AI把不同business model的公司混一起了。AI逻辑："它们在同一行业分类。"但实际上，一家是asset-light平台，一家是asset-heavy直营。用它们做comp没意义。

**这需要人的judgment——AI不懂"什么是真正的可比"。**

---

普华永道AI业务负责人说："新员工三年内就要承担经理级工作。"

当AI接管基础工作，投行不再需要"螺丝钉式"员工。你要么快速成长，要么被淘汰。

**AI时代的投行，要的是"能和AI协作，但不被AI替代"的人。**

---

## 给在校生的三个建议

![职业发展规划](https://images.unsplash.com/photo-1434030216411-0b793f4b4173?w=900&h=600&fit=crop)

### 建议1：Excel基础还是要学，但重点变了

**以前：**会做公式、会建模型
**现在：**会查错误、会改模型

重点学习：模型审查checklist、快速trace公式、识别常见错误。

Excel从"建造者"变成"质检员"。

### 建议2：主动用AI工具做side project

不要等入职才接触AI。现在就开始。

**建议做的事：**
1. 用ChatGPT或Shortcut AI生成DCF模型
2. 仔细检查，找出错误
3. 记录发现了什么bug，怎么发现的
4. 面试时展示"debugging"经验

这会让你在面试中有明显优势。别人说"我会建模"，你说"我会查AI模型的错误"。

### 建议3：培养"人的价值"

AI替代不了三件事：

**关系** - 和客户、同事建立信任
**判断** - 知道什么是"合理"的假设
**创意** - 提出AI想不到的方案

这三个能力，才是长期竞争力。技术会变，但"人的价值"不会过时。

---

## 能发现错误的人

回到开头那个场景。

那个Analyst后来升职了。不是因为Excel最好，而是因为他能发现VP和AI都没发现的问题。

在一次pitch前夜，他发现AI假设客户capital structure未来 5 年不变。但客户刚宣布债务重组计划。如果用AI的模型，会在客户面前出丑。

**这就是"人"的价值。**

![团队协作成功](https://images.unsplash.com/photo-1507679799987-c73779587ccf?w=900&h=600&fit=crop)

---

投行的工作在变，但对人的需求不会消失。只是，需求变了。

**AI时代的投行，不需要不犯错的人，而是需要能发现错误的人。**

**从今天开始，做一件事：**

用AI做一个financial model，然后找出它的所有错误。

每找到一个bug，你就离"不可替代的人"更近一步。

---

**想了解更多金融求职和职业发展的内容？**

关注我们，获取最新的行业洞察和求职攻略。
