# 鼎钰科研工作流

把个人科研方法做成可调用的技能：从真实工程问题开始，按证据组织实验和写作，最后交付能复核的结果。与专门做文字编辑的 PHM Academic Writing Skill 相比，这一版还覆盖选题、实验设计、审稿、返修与结果交付。

- [技能入口](SKILL.md)
- [选题与可复核实验](references/research.md)
- [SCI 与博士毕业论文](references/writing.md)
- [审核与交付](references/delivery.md)
- [验收用例](references/acceptance.md)

在支持 Skills 的 Codex 中，把完整目录放入项目的 `.agents/skills/`，保留 `SKILL.md` 和 `references/`，用 `$dingyu-research-workflow` 调用。示例：`$dingyu-research-workflow 先只读审查第二章。判断工程问题是否成立，列出最小验证，不改母稿。`

技能不包含聊天记录、手稿、企业数据、账号或当前投稿状态。硕博论文版本与具体科研项目设置由当次任务提供。
