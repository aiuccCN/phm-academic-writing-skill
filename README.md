<p align="center"><img src="assets/cover.svg" width="900" alt="PHM Academic Writing Skill：润色文字，保留证据"></p>

<p align="center"><a href="#先看效果">效果</a> · <a href="#快速开始">安装与调用</a> · <a href="#四种编辑模式">编辑模式</a> · <a href="references/examples.md">中英文示例</a></p>

**给已有稿件做语言润色，不替作者做研究。** 面向 PHM 与工程论文，支持英文 SCI 期刊稿和中文博士学位论文。可改一句、一个摘要或整篇稿件；不自动扩写贡献，不改数字、公式或论断。

## 先看效果

> **原句**：The proposed method was demonstrated to have an excellent capability of prediction under operating conditions that were previously unseen.  
> **润色**：The method predicted bearing temperature under a load condition not seen during training.

这里假定上下文已经明确是轴承温度和一个未参与训练的负荷工况。如果原稿没交代对象或工况数量，**不能这样补写**；只能把信息缺口留给作者。

> **原句**：该方法实现了对设备运行状态表征能力的有效提升。  
> **润色**：在所测试的两种负荷下，该方法重构振动信号的误差均低于线性基线。

这里假定结果表确实给出了两种负荷及对照。把能够核对的比较写出来，不把重构误差写成故障诊断准确率。更多边界示例见 [对照样例](references/examples.md)。

## 快速开始

1. 下载发布包，把包含 `SKILL.md`、`references/` 的完整目录放入 `.agents/skills/phm-academic-writing-skill/`。
2. 在 Codex 中调用技能，再贴入原文或指定文件和段落：

   ```text
   $phm-academic-writing-skill 轻改这段英文摘要。保留原有数字、比较对象和结论强度，只给改后文本。
   ```
   ```text
   $phm-academic-writing-skill 润色第二章 2.1 节。只调整表达，不改章节结构。术语不确定的地方另列。
   ```

## 四种编辑模式

| 模式 | 适合 | 默认交付 |
| --- | --- | --- |
| **轻改** | 语法、搭配、去赘词；一句或一节 | 可替换文本，不附逐句评论 |
| **段落润色** | 调整句序、主语与段落信息重心 | 可替换文本；另列可能影响技术含义的疑点 |
| **摘要润色** | 一段内讲清问题、方法、结果与范围 | 摘要改稿；数字、字数或证据待核项（如有） |
| **一致性检查** | 同义混用、单位、交叉引用、摘要与结果对不上 | 只读清单：位置、冲突、建议；不修改正文 |

**工作顺序：** 锁定改动范围 → 标记不能改变的事实 → 逐句与逐段润色 → 回查数字、限定词和引文 → 交付替换稿或只读清单。

### 核心文件

[技能入口](SKILL.md) · [编辑流程](references/workflow.md) · [英文期刊](references/sci.md) · [中文博士论文](references/dissertation.md) · [边界样例](references/examples.md)

本技能不做选题、设计或运行实验，也不用于规避 AI 披露与检测。所有样例均为虚构，不包含发表记录、原稿、项目数据或凭证。分轮审校的组织方式参考 [SCIwrite](https://github.com/labarba/sciwrite)，不是安装依赖。
