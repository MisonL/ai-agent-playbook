# 30 分钟落地清单

不用读完 31 节。这一页只做一件事：把这份手册变成今天就能用的东西。

前提：你已经在用某个 agent 写代码。没装就先装，这一页不教安装。

## 第 0 步：先补四条保命线（10 分钟）

这四条缺任何一条，后面的流程都是空的。

| 线 | 怎么算有了 | 手册位置 |
| --- | --- | --- |
| 版本控制 | 项目在 git 里，主分支不允许直接提交 | [第 13 节](../AGENTS.md#13-github--gitlab-怎么用) |
| 密钥 | 已提交历史和工作区都扫过：`git log --all -p -i --diff-merges=separate -S'api_key' --oneline`（`secret`、`token`、`sk-` 各跑一次；`--all` 覆盖所有分支，`-i` 不分大小写，`--diff-merges=separate` 让只在 merge 解决里出现的密钥也能扫到——默认 pickaxe 不看 merge 的 diff；缺一个就会漏），再跑一遍 `git log --all -p -i --diff-merges=separate -G'api[_-]?key' --oneline`（`secret`、`token`、`sk-` 同跑；`-G` 按改动的行匹配——占位值被换成真实密钥时出现次数不变，`-S` 看不到、`-G` 能），以及 `rg -uu -i -a -L -e 'api[_-]?key' -e 'secret' -e 'token' -e 'sk-' .`（`-i` 不分大小写、`-a` 连二进制一起看、`-L` 跟软链），搜不到、或命中项逐一核实确认都不是真密钥，才算过；这仍是初筛，两种扫法都不保证扫全；命中时 git 会打印含密钥的补丁、rg 会打印含密钥的整行——在不记录输出的终端跑，或先脱敏再进日志/transcript，命中再人工判断 | [第 7 节](../AGENTS.md#7-安全这根线) |
| 备份 | 数据库有真正恢复过一次的备份，不是「配了但没试过」 | [第 8 节](../AGENTS.md#8-防删库)、[第 9 节](../AGENTS.md#9-数据库和数据) |
| 日志 | 关键路径有日志，错误带请求 ID，不记密码和明文手机号 | [第 16 节](../AGENTS.md#16-日志和监控) |

## 第 1 步：装进工具（5 分钟）

所有工具都从同一份源文件出发：先把本手册放到 `~/.agents/AGENTS.md`（已有自己的全局指令就合并，别整份覆盖）。这一步不做，下面哪条都落空。

| 工具 | 做法 |
| --- | --- |
| Claude Code | 在 `~/.claude/CLAUDE.md` 里写一行 `@~/.agents/AGENTS.md`（也可写进 `~/.claude/rules/` 下不带 `paths` 的 `.md` 规则文件，同样生效；推荐写在 `CLAUDE.md`）。用户级会读 `~/.claude/CLAUDE.md` 和 `~/.claude/rules/` 下的规则文件，但 `.agents/` 目录下的东西不会自动读，不做这个导入就不生效（Cowork 桌面会话会跳过解析到会话工作目录外的导入，`~/.agents/` 通常在其外）。项目级另说：同目录和上层都没有 `CLAUDE.md`、`.claude/CLAUDE.md`、`CLAUDE.local.md` 时才会直接读 `AGENTS.md`（用户级的 `~/.claude/CLAUDE.md` 和托管策略不算；建议 v2.1.281+；2.1.277–2.1.280 在 Bedrock 或关遥测的会话里可能仍不读）；有其中任一个时默认只读它；要两者都读，把 Project instructions 设为 `claude-md-and-agents-md`——除非那份 `CLAUDE.md` 自己写了 `@AGENTS.md` 导入，那就默认两份都读 |
| Codex | 全局文件是 `~/.codex/AGENTS.md`（设了 `CODEX_HOME` 就是 `$CODEX_HOME/AGENTS.md`），不是 `~/.agents/`。注意：这个全局目录里若有非空的 `AGENTS.override.md`，Codex 只读它、完全不读 `AGENTS.md`，空文件则回退（0.173.0 实测），先确认没有它再软链。按环境变量建目录再软链：`d="${CODEX_HOME:-$HOME/.codex}"; mkdir -p "$d" && ln -s ~/.agents/AGENTS.md "$d/AGENTS.md"`。目标已存在时 `ln -s` 不一定报错：是普通文件会报 `File exists`（exit 1），是目录则在它下面再建一层 `AGENTS.md/AGENTS.md`（exit 0，链接是废的）。两种情况都先合并或先删 |
| 单个项目 | 把要采用的部分合并进项目根的 `AGENTS.md`；已经有一份就对照着合，别整份覆盖 |

## 第 2 步：设三道闸（10 分钟）

1. **默认拒绝的命令**：把[第 8 节](../AGENTS.md#8-防删库)那份默认拒绝清单变成工具配置，别指望提示词。仓库里的 [`examples/claude-code-deny.json`](../examples/claude-code-deny.json) 是一个起点，[说明写在它旁边](../examples/README.md)：能挡什么、挡不住什么、加规则时要注意什么。
2. **CI 必须过才能合**：项目里有哪几样就设哪几样——测试、类型检查、lint，失败就是红，不靠重跑变绿。纯文档项目没有 typecheck，别硬凑一个空的。
3. **评审分级**：P0~P3，提 PR 前 P0~P2 清零。小项目单路评审加核心自测就够，多人协作、对外发布、高风险改动再加路数（[第 13 节](../AGENTS.md#多代理评审和分级)）。

## 第 3 步：拿一个真改动走一遍（5 分钟）

挑一个真实的小改动，从头走：开分支 → 改 → 自测 → 独立评审并清掉 P0~P2 → 提 PR → 复审 → 合并。评审在提 PR 之前，跟正文第 13 节一致。

走完记下卡在哪：卡在测试就补测试，卡在评审就把范围写清楚，卡在合并就补 CI。**第一次走不通，说明流程对现在的项目太重，砍到能走通为止**——手册自己说规则是菜单，按风险往上加。

## 这一页故意没做的

- 没有 31 节的摘要。要看哪节，回 [README 的目录](../README.md)。
- 没有多代理评审编排。那是团队规模和风险上来之后的事。
- 没有配套的门禁脚本。第 6 节明确禁止为文档搭守卫，脚本按你自己项目的情况写。
