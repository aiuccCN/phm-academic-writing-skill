<p align="center"><img src="assets/cover.svg" width="900" alt="PHM Academic Writing Skill"></p>

# 让读者看懂方法解决了什么问题

用于已有的中文博士学位论文、SCI 中文底稿和英文稿。可以只改一句，也可以按作者认可的范文重理整节。重点处理 PHM 写作中最容易丢失的关系。一个监测量为什么变，模型怎样用到它，哪项实验支持这一步，又能据此作出什么判断。

## 先看效果

**中文博士论文**

> 原稿　依据不确定性融合各窗口的退化信息。
>
> 改稿　各时间窗内换热系数的估计精度不同。本章根据各窗的估计方差，对换热系数估计值加权，进而估计换热系数随服役时间的变化趋势。

这个改法以方法节明确给出换热系数、估计方差和加权拟合为前提。只给原句时，不自行指定变量。

**英文期刊论文**

> 原稿　It can be seen from Table 4 that the proposed method effectively improves prediction performance.
>
> 改稿　Across the pooled test windows, the correction reduced the root mean square error from 2.0 °C to 1.6 °C, although the error for unit B rose from 1.0 °C to 1.1 °C (Table 4).

此处假定作者授权依据表 4 改正笼统判断，表中数据与下文的虚构示例一致。查看[同一份材料怎样分别写进章首、案例分析和 SCI 摘要](references/examples.md)。

## 六轮审校

全文依次检查冗余表述、主语与动词、句段和章节结构、术语、数字与引文，最后回到摘要。只改一个段落或一张图时，按需要选择相应步骤。详见[审校流程](references/workflow.md)。

## 图表怎么审

先看每张图表回答了什么问题，再核对图文、数据和版式。框架图讲清信息流，结果图展示差异，表格给出可核对的数值。博士论文和期刊稿分别按各自模板检查。详见[图表要求](references/figures-tables.md)。

## 在 Codex 中使用

将完整的 `phm-academic-writing-skill` 文件夹放入本机 Codex 的技能目录，确保该目录下直接可见 `SKILL.md`。如已有同名技能，先保留旧版。重新打开会话后可直接点名使用。

```text
$phm-academic-writing-skill 这是我定稿的章引言和待改的 2.1.2。
请对照上节的两个问题，写清研究目标与内容。不要把求解过程提前写进来。
只给 2.1.2 替换文字。
```

```text
$phm-academic-writing-skill 按 A 版摘要的写法润色 B 版英文稿。
事实用 B 版，保留反例，新增的敏感性分析放在合适的位置。限 180 词。
```

```text
$phm-academic-writing-skill 先不改文件。对照原图和表格，指出哪一项实验
还不能支持对应的结论，给我段落位置、理由和最小改法。
```

| 需要处理的事 | 入口 |
| --- | --- |
| 轻改、改段落、只读审校、冻结范围与交叉引用 | [编辑流程](references/workflow.md) |
| 区分问题、目标、框架、方法与验证 | [博士论文](references/dissertation.md) |
| 题目、摘要、引言、结果与转投 | [SCI 论文](references/sci.md) |
| 重构与预测、可解释性与因果、区间与维修收益 | [PHM 证据判断](references/phm-evidence.md) |
| 框架图、机理图、结果图、三线表和图文编排 | [图表指南](references/figures-tables.md) |
| 查看实际技能指令 | [SKILL.md](SKILL.md) |

本包可独立使用。全部示例为虚构，未打包会话记录、私人稿件或实验数据。技能沿用原稿的轻改、段落、摘要和一致性核对范围。
