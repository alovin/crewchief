# Crew Chief（简体中文说明）

> 英文原文见 [README.md](README.md)。本文件是社区补充的简体中文说明，内容与上游 README 对应；如有出入，以英文原文为准。原作者 Vikram Menon，许可证 MIT，见 [LICENSE](LICENSE)。

Crew Chief 是 Claude Code 的一个插件：先做计划，停下来等你点头；然后由主会话（Manager，经理）把每一块工作交给能胜任它的最便宜模型层级，并在采信任何报告之前先复核。

对非琐碎任务，Claude 会先写一份计划：谁做什么、每个 agent 能碰哪些文件、「完成」长什么样。然后停住——你不说 OK，就不改文件、不删文件、不启动 agent。之后，Haiku 层 agent 做查找，Sonnet 层 agent 做构建与写作，Opus 层 agent 处理设计决策与疑难 bug。Manager 会读每份报告、抽查后再往下传。

它由 11 个 agent、一个 playbook skill 和几个小 hook 组成。作者的出发点是：Claude Code 经常在方案还没谈妥时就开始改文件，所以把「停」写进了流程。

## 安装

在 Claude Code 会话内：

```
/plugin marketplace add VikramMenon09/crewchief
/plugin install crewchief@crewchief
```

装完开一个新会话让规则加载（`/reload-plugins` 能拾取文件变化，但会话规则可能要到下个会话才加载）。

也可以从 shell 安装并顺带设选项（shell 命令不会弹交互询问）：

```bash
claude plugin marketplace add VikramMenon09/crewchief
claude plugin install crewchief@crewchief --config reminder=off
```

Claude Code 2.1.275 或更高版本可一步完成：`/plugin install crewchief --marketplace VikramMenon09/crewchief`。

更新：`/plugin marketplace update crewchief`，或在 `/plugin` 里为该 marketplace 打开自动更新（默认关闭）。

## 一个任务的流程

1. **分类**：构建、调试、研究、写作、设计或提问，并分琐碎、小、大三档。
2. **计划**：大于琐碎的任务，Claude 先贴计划表——每个 agent 一行：任务、能碰的文件、不能碰的文件、判定完成的检查；并说明每项为什么分到这一层、相对成本（低/中/高），表上方还有一行「不碰什么」。然后停住，这就是闸门（gate）。
3. **你说 OK**，或改计划。琐碎工作（一句话回答、一次小改动）跳过闸门。
4. **路由**：Manager 把每块交给能胜任的最便宜层级；相互独立的块并行跑，两个 agent 不改同一个文件；难或高风险的块可派两到三次独立尝试。
5. **复核**：Manager 读每份报告、抽查 diff、重跑关键命令，失败就升一层。子 agent 不再向下委派。某类任务不得不升层时，Manager 记进项目里的 `.claude/crewchief-routing.md`，下次先读它。
6. **汇报**：先说结果，再说改了什么、验证了什么、没验证什么。

完整闭环共七步（编号 0–6），文本在 `crewchief:playbook` skill 里，按需加载。

## 团队成员

| Agent | 层级 | 职责 |
|---|---|---|
| `crewchief:scout` | Haiku | 只读查找：定位文件、符号、调用点，返回 `file:line`；可选快速/中等/很彻底三档广度 |
| `crewchief:fact-checker` | Haiku | 逐条核对说法、数字、引用与出处，一条一个结论 |
| `crewchief:researcher` | Sonnet | 多来源网络研究，每条结论带引用与日期，只读 |
| `crewchief:builder` | Sonnet | 在指定文件里按明确规格实现 |
| `crewchief:frontend` | Sonnet | 做 UI，并在桌面与 375px 宽度下用浏览器检查 |
| `crewchief:tester` | Sonnet | 写并跑测试、把 bug 复现成失败测试，只改测试文件 |
| `crewchief:reviewer` | Sonnet | 只读 diff 审查，只报置信度 ≥80 的发现 |
| `crewchief:writer` | Sonnet | 写作；装了语音与去 AI 味 skill 时会用上 |
| `crewchief:architect` | Opus | 只读：权衡 2–3 个方案，给推荐并写实现规格 |
| `crewchief:debugger` | Opus | 先找根因，再做最小修复加一条回归测试 |
| `crewchief:specialist` | Opus | 仅升级时用：别人失败过的活、高风险或安全敏感改动 |

规则原文大意：「短名指 `crewchief:` agent；传 `subagent_type` 时始终用完整 id。」典型流水线：写代码走 scout → architect（仅真有设计决策时）→ builder 与 frontend 并行 → tester → reviewer → Manager 端到端复核；查 bug 走 scout → debugger → reviewer；研究走 researcher → fact-checker。

## 选项

三个选项，安装时或之后用 `/plugin configure crewchief@crewchief`（2.1.269+ 也可用 `/config`）设置。

| 选项 | 取值 | 默认 | 作用 |
|---|---|---|---|
| `reminder` | `full`、`short`、`off` | `short` | 每条提示重复多少规则。完整规则始终在会话开始与压缩后加载 |
| `gate` | `true`、`false` | `true` | Claude 是否在计划后停下来等你 OK |

`block`（`true`/`false`，默认 `false`）把「停」变成真拦截：hook 会拒绝 Edit、Write、NotebookEdit 与 agent 启动，直到你的回复以 OK 类词开头（ok、yes、go、approved、lgtm、proceed）；任何其他新消息会重新上锁，小改动也要等。OK 必须打成一条消息——通过问题卡或 plan mode 批准不解锁。只读 scout 仍可运行。Shell 命令与 MCP 工具不被拦截，所以它不是沙箱。定时提示若以 OK 类词开头也会解锁。

某个你信得过的任务上闸门碍事时，可以关掉 gate，路由与复核规则保留。

## 把 Manager 放到 Opus 上

插件没法替你设主模型，得你自己来。主会话是 Manager，在 Opus 层效果最好：单会话用 `/model opus`，或在 settings 里固定：

```json
{ "model": "opus" }
```

用其他模型时规则照常适用，设计、疑难 bug 与升级仍交给 Opus 层 agent。

## Token 成本

以下为约每 token 4 字符的估算，不是实测。

| 内容 | 时机 | 估算 |
|---|---|---|
| 规则（SessionStart hook） | 每会话一次，压缩后再来一次 | 约 1,300–1,800 tokens，视 gate 设置 |
| 短提醒（默认） | 每条提示 | 约 100 tokens |
| 完整提醒 | 每条提示 | 约 300 tokens |
| Agent 与 skill 描述 | 每会话 | 约 1,500 tokens（来自 `claude plugin details`） |

每个 agent/skill 运行时还占其全文：每 agent 约 540–780 tokens，playbook skill 约 4,600（据 1.0.0 的 `claude plugin details`）。该命令把两个 hook 列为「无模型上下文成本」，但它们确实往上下文加文本，所以把前三行加到它的数字上。旧 claude-stack 的每提示 hook 约重复 750 tokens（估算）。

作者的赌注是：一份计划的成本低于它拦下的那次错误改动，一次 Haiku 查找的成本低于 Opus。作者没做基准测试，不报节省数字。

## 可选插件

同在该 marketplace，均可选：

```
/plugin install crewchief-extras@crewchief
/plugin install agent-board@crewchief
```

- **`crewchief-extras`**：三个 skill——`web-research`（用 Scrapling 做实时研究，边跑边播报）、`anti-ai-writing`（修 AI 文风形状的改稿）、`write-like-me`（留给你填自己文风的空模板）。见 [plugins/crewchief-extras](plugins/crewchief-extras/README.md)。
- **`agent-board`**：一个 mod，实时面板列出项目里正在跑的子 agent。实验性（0.2.0），且以你的权限运行代码，装前先读。见 [plugins/agent-board](plugins/agent-board/README.md)。

## 诚实边界

- **默认闸门是指令，不是拦截。** 上下文里的规则可以被无视；打开 `block` 才有 hook 在你 OK 前拒绝改动与 agent 启动。即便如此，shell 与 MCP 仍能写文件，那部分靠 Claude Code 的权限设置。
- **它设不了你的模型**，见上文。
- **它不替代内置 Explore agent。** 插件 agent 带命名空间（`crewchief:scout`），只有用户/项目级同名 `Explore` 才能替代内置；规则改为把代码搜索派给 `crewchief:scout`。
- **architect、debugger、specialist 在 Opus 层。** 不想用 Opus 就改这些 agent 文件里的 `model:`，或让 Manager 绕开它们路由。
- **`web-research` 需要 Scrapling**（`uv tool install "scrapling[ai]"` 后 `scrapling install`）；没有它时回退到 WebSearch 与 WebFetch。
- **hook 是 bash。** Windows 需要 Git Bash，作者未测 Windows。
- **版本下限**：核心插件需 Claude Code 2.1.275+；mod 需 CLI 2.1.287、Desktop 2.1.286 或 VS Code 2.1.299，且不在 Desktop 的 WSL/SSH 会话里运行；`agent-board` 声明 2.1.299。
- **在 Claude Code 2.1.339 上测过，CI 跑 2.1.337**，其他版本未测。
- **没有基准数据**，作者不编造「更快更便宜」的数字。

## 卸载

```bash
claude plugin uninstall crewchief@crewchief
```

## 从 claude-stack 迁移

Crew Chief 是 claude-stack 改名重建的插件版。若跑过旧 `install.sh`，它把文件拷进了 `~/.claude`，会与插件冲突。在仓库克隆里运行 `bash scripts/uninstall-legacy.sh` 是 dry run（只打印会改什么），加 `--apply` 才执行并先备份；它从不删除任何东西、不碰你的 `CLAUDE.md`，改 `settings.json` 前也会在同一备份目录存一份。细节见英文 README 的 Migrating 一节。运行任何脚本前请先自行阅读其内容。

## 参与贡献

Bug 报告与表现不佳的 agent 提示最有用；开发循环见 [CONTRIBUTING.md](CONTRIBUTING.md)。

## 许可证

MIT，见 [LICENSE](LICENSE)。
