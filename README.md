# Factual Writing · 事实驱动写作

**正式版：0.8.6。** 将准确、论证、连贯和结构要求用于 AI 文字输出。起草时区分事实、推断、建议和假设；编辑时保留原意；审查时指出问题、依据和已检查范围。

0.8.6 精简共有规则并补齐窗口反馈、跨消息一致性、当前任务和文件修改权限约束。已有文档可以是证据或背景；用户要求继续分析时，应完成新的分析，不得擅自改写或移动原文档。三层规范与五个场景保持。

## 安装与默认规范

下载[当前源码](https://github.com/airpot/factual-writing/tree/main)，把包含 `SKILL.md`、`references/` 和 `scripts/` 的完整目录命名为 `factual-writing`，放入宿主实际使用的技能目录。在 Codex 中可使用 `%USERPROFILE%\.agents\skills\`。更新已有安装时，先将旧目录备份到技能发现目录之外。若旧入口是符号链接，请先核对它指向的位置。

可显式调用 `$factual-writing`，提供任务、材料与所需形式。希望每次会话默认采用此规范时，再更新全局配置。

1. 找到 Codex 配置目录：未设置 `CODEX_HOME` 时使用 `~/.codex`。已有非空的 `AGENTS.override.md` 时，编辑该文件；否则使用 `AGENTS.md`。备份要编辑的现有文件。[OpenAI 官方说明](https://learn.chatgpt.com/docs/agent-configuration/agents-md)
2. 将 `references/default-policy.md` 的完整正文写入该文件。用 `<!-- factual-writing-default:0.8.6 -->` 和 `<!-- /factual-writing-default -->` 标记起止，各占一行。若已有 `factual-academic-writing-default` 区块，请在原位置替换正文和两个标记，保留其他设置。
3. 启动新会话，确认收到完整规范，再显式调用 `$factual-writing` 验证安装入口。若指令被截断，请核对用户配置的 `project_doc_max_bytes`。

## 资料与验证范围

见 [技能入口](SKILL.md)、[三层规范与正反例](references/response-layers.md)、[五类写作场景](references/writing-scenes.md)、[模板确认](references/manuscript-format.md)、[英文审校](references/english-review.md)、[标点审查](references/punctuation-review.md)、[表文数值核验](references/meaning-preservation.md#verify-table-numbers-before-delivery)和 [变更记录](CHANGELOG.md)。可选扫描器只依赖 Python 标准库：`python scripts/scan_ai_patterns.py manuscript.txt`。扫描器只提示部分宣传用语和修辞模式。引文归属和证据支持由正文审校核对；网址检查器只比对地址。扫描结果不能核实事实或判断作者身份。

2026-12-03 起，当前技能名为 `factual-writing`。规则正文沿用 0.8.6。历史 [v0.8.6 发布包](https://github.com/airpot/factual-writing/releases/tag/v0.8.6) 仍使用旧名称，适合回溯原版。
