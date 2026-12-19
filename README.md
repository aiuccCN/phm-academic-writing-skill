<h1 align="center">PHM 科研工作流</h1>
<p align="center"><strong>面向机械装备故障诊断、状态评估、寿命预测与预测性维护的两套研究技能</strong></p>
<p align="center"><a href="#快速开始">快速开始</a> · <a href="#两套技能">两套技能</a> · <a href="#研究流程">研究流程</a> · <a href="#示例">示例</a></p>

先确认现场问题是否成立，再用可复算的实验验证，最后写成读者能理解、审稿人能核对的论文。

## 快速开始

从 GitHub 下载仓库，按下表选择一个技能。将该技能的完整目录放入项目的 `.agents/skills/`，保留 `SKILL.md` 与相对的 `references/`。

| 想做什么 | 安装到项目中 | 在 Codex 中调用 |
| --- | --- | --- |
| 润色或审查现有论文 | `.agents/skills/phm-academic-writing-skill/` | `$phm-academic-writing-skill` |
| 从选题、实验推进到写作与交付 | `.agents/skills/dingyu-research-workflow/` | `$dingyu-research-workflow` |

第一个技能使用仓库根目录的 `SKILL.md` 和 `references/`。第二个直接复制下方链接指向的整个目录即可。两者是独立的 Markdown 技能，不需要一起安装。

## 两套技能

| 模块 | 什么时候用 | 交付什么 |
| --- | --- | --- |
| [PHM 论文润色](SKILL.md) | 已有稿件，只润色、查摘要、核术语数字或做全文审查 | 可替换文本、定位明确的审查意见与待核项 |
| [个人科研工作流](skills/dingyu-research-workflow/) | 需要选题、文献对照、统一数据集、设计实验、改稿或准备交付 | 有依据的研究判断、实验路线、修订稿或可核验的交付记录 |

**润色指南：** [SCI 英文稿](references/sci.md) · [中文博士论文](references/dissertation.md) · [分轮审查流程](references/workflow.md)

**研究指南：** [问题与实验](skills/dingyu-research-workflow/references/research.md) · [双轨写作](skills/dingyu-research-workflow/references/writing.md) · [审核与交付](skills/dingyu-research-workflow/references/delivery.md) · [验收用例](skills/dingyu-research-workflow/references/acceptance.md)

## 研究流程

```mermaid
flowchart LR
  A["01 选题与文献"] --> B["02 数据与实验"]
  B --> C["03 证据核查"]
  C --> D["04 SCI 或博士论文"]
  D --> E["05 审查与交付"]
  C -. "证据不足：回到验证" .-> B
```

1. **选题与文献**：先写清对象、工况、现场现象与所需判断。用常规方法作参照，确认现有方法在哪个条件下不够用。
2. **数据与实验**：优先复用统一数据池与划分。每项实验说明要回答的问题，以及哪些结果会推翻当前判断。
3. **证据核查**：核对照、分母、未来信息和工况边界。仿真、公开台架、离线记录与现场验证分别报告。
4. **写作**：按 SCI 期刊稿或博士毕业论文选择不同叙事；已有摘要、母稿和结论按任务约定保护。
5. **审查与交付**：只读审稿不改稿；文件修改另存，列出已核实证据与待核事项。所需工具不可用时如实标记，不把计划写成已完成。

## 示例

```text
$dingyu-research-workflow 只读审查这一章：先判断现场问题是否成立，
再列出能区分现有方法和新方法的最小实验。不改母稿。
```

```text
$phm-academic-writing-skill 只润色 SCI 引言。摘要和实验结果保持原样；
发现数字或引用冲突请另列，不替我改。
```

## 使用边界

仓库仅包含工作流、润色规范和虚构示例；不收录发表记录、稿件、数据或私有项目材料，不自动投稿。主页的流程导航与模块组织参考 [ARIS](https://github.com/wanshuiyin/Auto-claude-code-research-in-sleep)，润色的分轮检查参考 [SCIwrite](https://github.com/labarba/sciwrite)。两者都不是安装依赖。
