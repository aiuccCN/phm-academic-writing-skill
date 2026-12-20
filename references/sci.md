# SCI 论文与中文底稿

先找出作者希望同行记住的一个研究问题。预测论文可能要解释一段监测记录怎样影响当前估计。维修论文可能要说明预测信息如何改变选修对象。以当前稿为准，按这项问题分配篇幅。中文底稿按期刊的论证顺序润色，作者说“先看中文”就停在中文。

## 保住已认可的叙事

作者指定一版摘要或目标刊范文时，先判断各句分别在引出什么问题、说明什么原理、展示哪项结果。目标刊的明确要求管篇幅、栏目和格式。相近期刊文章可用来判断信息密度、首段长度或时态选择，不照搬作者的主张和句子。若需核查最新指南，查当期官方页面并说明核查范围。

- **题目与关键词。** 让读者看到任务、区分该工作的机制或对象。若核心贡献是选择维修，寿命预测可作为决策输入。避免把所有模块缩写排进题目。关键词同正文术语一致。
- **摘要。** 当作者认可工程类方法论文的写法时，可依次安排背景、具体困难、所提方法、关键原理、案例与主要发现、研究结论。短稿可并句。原理句必须比方法名多给一条信息，指出输入如何改变估计或选择。用一项能区分设计作用的比较作结果，末句回答开头问题。原稿有另一种成熟写法时沿用。不要让新增的预算情景、敏感性分析或审稿答辩接管摘要。
- **引言。** 先解释已有办法解决了哪部分，再说明剩下哪个工程判断难作、原因何在。按处理同一困难的途径组织文献，把引用跟在它支持的命题后。贡献应说出可区分的设计、带来的能力和对应验证。不要把常用检测器或网络的名称本身列作创新。
- **方法。** 交代输入在何时可得、模型估计什么、哪项设计怎样约束输出、输出如何用于下游。保留复现所需的计算条件。若预测与维修同稿，写清寿命分布或状态估计怎样进入可靠度计算、候选动作评价或约束。若仅做预测，停在相应输出。
- **Results 与 Discussion。** 一段围绕一个可检验判断。交代比较条件与基线，报告主要差异，指出改变判断的例外。解释机制要有设计对照或其他依据。结果、可能解释、工程意义分清。正文不把整表换成一串句子。
- **结论。** 按引言提出的问题写出已获能力及其依据。挑能够改变判断的结果，不重复摘要全部数字。只在证据允许的范围说工程价值，避免行业级推广和模板化自我否定。

## 英文逐句决策

优先使用稿内已定义的对象作主语。作者要求第三人称时可用 the model、the controller、the estimated coefficients 或直接用观测量。强调采集或试验条件时保留自然的被动句。若原文没有说明谁导致变化，不为追求主动语态添加因果主体。

| 遇到的写法 | 怎么决定 |
| --- | --- |
| The implementation of the estimation of … | 已有明确主体时用 The model estimates …，突出求的是哪个量。 |
| It can be seen from Fig. 4 that … | 将可观察的差异放在主句，保留图号或原有交叉引用命令。 |
| The proposed model only … / It should be noted that … | 若只在划定实验范围，直接写 Under the tested loads, …。若 only 限定唯一输入、唯一工况或唯一改动，保留其含义。 |
| effectively / significantly / robustly | 优先给指标、方向和条件。统计显著须有对应检验或区间依据。没有定量值时保留原稿能支持的定性强度。 |
| therefore / because / thereby | 先查后句是否确由前句推得。两个同时出现的变化用并列或分句。 |
| prediction / reconstruction / estimation | 按输出对象和信息时点选词。避免把利用整段观测的 reconstruction 写成 forecast。 |

摘要和正文的缩写分别检查首次出现。沿用目标刊或原稿的英美拼法、单位和图表称呼。翻译前后反查修饰范围、否定、条件、比较方向和主语。中文解释与英文成稿分开，只要求英文正文时不附译文。若要求精确字数，用实际计数核对并注明口径，勿为凑字数删掉关键条件。

## 转投或回复后再读一遍

如果把新增分析拿掉，读者还能从标题、摘要和引言辨认原来的研究问题吗？若新增结果改变了原结论，应同步修改受影响的判断。若只增添一个情景或推导，放回相应方法、结果或讨论段。作者要求必要内容留在正文时，压缩重复描述，保留理解方法和检验结论所需的信息。
## 一个转投示范

以下为虚构材料。旧稿从共用停机机会引出维修部件的选择问题。该方法根据部件寿命分布估计任务可靠度，在满足可靠度要求和预算约束的方案中选择预计成本最低的方案。修订稿用决策后记录的负荷进行仿真评价。与受相同约束的固定优先级规则相比，该方法在各情景下的仿真成本平均低 4%，但在预算最紧时成本更高。若已获准按新证据改写，可作如下处理。

> A shared shutdown gives operators an opportunity to maintain several components at once. The challenge is to select which components to service while meeting a mission reliability requirement. The proposed method uses component lifetime distributions to estimate mission reliability and selects the maintenance plan with the lowest estimated cost among those meeting the reliability and budget constraints. Simulations using loads recorded after the decision time showed that mean cost across scenarios was 4% lower than under a fixed priority rule subject to the same constraints. Costs were higher under the tightest budget.

摘要仍然从维修选择讲起。预算分段解释什么条件下成本优势会消失。若原文没有说明两种规则使用同一可靠度要求，就不能自行补上这一条件。
