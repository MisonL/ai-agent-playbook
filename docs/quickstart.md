# 30 分钟落地清单

不用读完 31 节。这一页只做一件事：把这份手册变成今天就能用的东西。

前提：你已经在用某个 agent 写代码。没装就先装，这一页不教安装。

## 第 0 步：先补四条保命线（10 分钟）

这四条缺任何一条，后面的流程都是空的。正文保命清单里的「核心测试」不在这一步——它超过 10 分钟，放在第 2 步的 CI 闸里做；需要补测试的项目要额外算时间，整页不再保证 30 分钟。

| 线 | 怎么算有了 | 手册位置 |
| --- | --- | --- |
| 版本控制 | 项目在 git 里，主分支不允许直接提交 | [第 13 节](../AGENTS.md#13-github--gitlab-怎么用) |
| 密钥 | 已提交历史和工作区都扫过：`git log --all -p -i --diff-merges=separate -S'api_key' --oneline`（`secret`、`token`、`sk-` 各跑一次；`--all` 覆盖所有分支，`-i` 不分大小写，`--diff-merges=separate` 让只在 merge 解决里出现的密钥也能扫到——默认 pickaxe 不看 merge 的 diff；缺一个就会漏），再跑一遍 `git log --all -p -i --diff-merges=separate --text -G'api[_-]?key' --oneline`（`secret`、`token`、`sk-` 同跑；`-G` 按改动的行匹配——占位值被换成真实密钥时出现次数不变，`-S` 看不到、`-G` 能；`--text` 让二进制文件的补丁也参与匹配——不带它 `-G` 默认跳过二进制补丁，二进制里的值被换掉就漏了，输出也可能带出二进制内容，输出保护见本条末尾；两条历史扫描都各跑两遍：原样一遍搜 textconv 转换后的内容（配置了过滤器时默认走转换，可能报 `unable to read files to diff`，按未完成处理），加 `--no-textconv` 一遍搜原始二进制内容——两种内容互补，夹具验证 gzip 里的密钥只有原样扫描能搜到、原始内容只有加 `--no-textconv` 能搜到），以及（在仓库根目录）`rg -uu -i -a -L -e 'api[_-]?key' -e 'secret' -e 'token' -e 'sk-' .`（两条 `git log` 扫描同样看退出码：非 0 就是没扫成，按未完成处理）（`-i` 不分大小写、`-a` 连二进制一起看、`-L` 跟软链；`-uu` 会连 `.git`、依赖和构建目录一起扫，大仓库慢——这是故意不漏，嫌慢按第 4 节缩小范围另扫，别省这步；`-L` 跟随软链，先确认没有指向仓库外的链接，有就排除后再扫——否则会读仓库外的私人文件还可能卡很久），再扫暂存区（同样在仓库根目录）`git grep --cached -a -n -i -E -e 'api[_-]?key' -e 'secret' -e 'token' -e 'sk-'`（`git grep` 默认基本正则，`?` 不生效，要 `-E`；`-a` 让暂存的二进制文件给出匹配行——不加只打印 `Binary file … matches`，工作区已回退时没法核实暂存内容；退出码 0 是命中、1 是没命中、2 及以上按未完成处理；对象读取失败等错误可能只出现在 stderr、rc 仍是 1——stderr 不为空也按未完成处理）（暂存后把工作区改回去，工作区和历史两次扫描都看不到索引里的内容），搜不到、或命中项逐一核实确认都不是真密钥，才算过（`rg` 退出码 1 才是没有命中，2 及以上表示扫描出错——软链环、权限、路径问题——按未完成处理）；这仍是初筛，这几种扫法都不保证扫全；命中时 `git log` 会打印含密钥的补丁，`git grep`/`rg` 会打印含密钥的匹配行——在不记录输出的终端跑，或先脱敏再进日志/transcript，命中再人工判断 | [第 7 节](../AGENTS.md#7-安全这根线) |
| 备份 | 数据库有真正恢复过一次的备份，不是「配了但没试过」 | [第 8 节](../AGENTS.md#8-防删库)、[第 9 节](../AGENTS.md#9-数据库和数据) |
| 日志 | 关键路径有日志，错误带请求 ID，不记密码和明文手机号 | [第 16 节](../AGENTS.md#16-日志和监控) |

## 第 1 步：装进工具（5 分钟）

所有工具都从同一份源文件出发：全局使用就先把本手册放到 `~/.agents/AGENTS.md`（已有自己的全局指令就合并，别整份覆盖）；单项目使用则把要采用的条目合并进项目 `AGENTS.md`。导入这一步不做（全局或单项目任选一种），下面哪条都落空。

| 工具 | 做法 |
| --- | --- |
| Claude Code | 在 `~/.claude/CLAUDE.md` 里写一行 `@~/.agents/AGENTS.md`（也可写进 `~/.claude/rules/` 下不带 `paths` 的 `.md` 规则文件，同样生效；推荐写在 `CLAUDE.md`）。用户级会读 `~/.claude/CLAUDE.md` 和 `~/.claude/rules/` 下的规则文件，但 `.agents/` 目录下的东西不会自动读，不做这个导入就不生效（Cowork 桌面会话会跳过解析到会话工作目录外的导入，`~/.agents/` 通常在其外）。项目级另说：同目录和上层都没有 `CLAUDE.md`、`.claude/CLAUDE.md`、`CLAUDE.local.md` 时才会直接读 `AGENTS.md`（用户级的 `~/.claude/CLAUDE.md` 和托管策略不算；建议 v2.1.281+；2.1.277–2.1.280 在 Bedrock 或关遥测的会话里可能仍不读）；有其中任一个时默认只读它；要两者都读，把 Project instructions 设为 `claude-md-and-agents-md`——除非那份 `CLAUDE.md` 自己写了导入，那就默认两份都读（根目录 `CLAUDE.md` 写 `@AGENTS.md`；`.claude/CLAUDE.md` 要写 `@../AGENTS.md`，见下行） |
| Codex | 全局文件是 `~/.codex/AGENTS.md`（设了 `CODEX_HOME` 就是 `$CODEX_HOME/AGENTS.md`），不是 `~/.agents/`。注意：这个全局目录里若有 `AGENTS.override.md` 且去掉空白后仍有内容，Codex 只读它、完全不读 `AGENTS.md`；空文件、只有空格或换行都算空，回退到 `AGENTS.md`（0.173.0 实测 + 源码 `contents.trim()` 判空），先确认没有它再软链。按环境变量建目录再软链：`d="${CODEX_HOME:-$HOME/.codex}"; mkdir -p "$d" && ln -s ~/.agents/AGENTS.md "$d/AGENTS.md"`。目标已存在时 `ln -s` 不一定报错：是普通文件会报 `File exists`（exit 1），是目录则在它下面再建一层 `AGENTS.md/AGENTS.md`（exit 0，链接是废的）。两种情况都先合并或先删 |
| 单个项目 | 把要采用的部分合并进项目根的 `AGENTS.md`；已经有一份就对照着合，别整份覆盖。项目里已有 `CLAUDE.md`（或 `.claude/CLAUDE.md`、`CLAUDE.local.md`）时 Claude Code 默认不读 `AGENTS.md`（判定条件见 Claude Code 行）：要在已有的那份里写导入——根目录的 `CLAUDE.md`/`CLAUDE.local.md` 用 `@AGENTS.md`，`.claude/CLAUDE.md` 用 `@../AGENTS.md`（导入按所在文件目录解析：`@AGENTS.md` 在 `.claude/` 下只指 `.claude/AGENTS.md`，没有该文件就不加载，不会回退到项目根）——或把 Project instructions 设为 `claude-md-and-agents-md`，否则合并进去的规则不生效 |

手册开头新增了「stele：跨 Agent 记忆」一节：开工先 `stele ls`，相关的 `stele cat <id>` 读原文，列表为空就直接干活（只通过 `stele` CLI 读写，见[正文](../AGENTS.md#stele跨-agent-记忆)）；环境里没有 `stele` 就跳过本节。

## 第 2 步：设三道闸（10 分钟）

1. **默认拒绝的命令**：把[第 8 节](../AGENTS.md#8-防删库)那份默认拒绝清单变成工具配置，别指望提示词。仓库里的 [`examples/claude-code-deny.json`](../examples/claude-code-deny.json) 是一个起点，[说明写在它旁边](../examples/README.md)：能挡什么、挡不住什么、加规则时要注意什么。
2. **CI 必须过才能合**：项目里有哪几样就设哪几样——测试、类型检查、lint，失败就是红，不靠重跑变绿。核心路径还没有测试的，先补测试再把它接进 CI 闸；纯文档项目没有 typecheck，别硬凑一个空的。
3. **评审分级**：P0~P3，提 PR 前 P0~P3 清零。小项目单路评审加核心自测就够，多人协作、对外发布、高风险改动再加路数（[第 13 节](../AGENTS.md#多代理评审和分级)）。

## 第 3 步：拿一个真改动走一遍（5 分钟）

挑一个真实的小改动，从头走：开分支 → 改 → 自测 → 独立评审、修复并复评直到 P0~P3 清零 → 提 PR → PR 审查与 CI → 合并。评审在提 PR 之前、复评到清零，跟正文第 13 节一致。

走完记下卡在哪：卡在测试就补测试，卡在评审就把范围写清楚，卡在合并就补 CI。**如果卡在流程本身（要求项目里没有的 CI 检查、强制走没人能做的评审），按第 2 步的口径降到项目实际能承担的级别**——手册自己说规则是菜单，按风险往上加；真实的测试或构建失败先按正文查根因修好，别当流程问题砍掉。

## 这一页故意没做的

- 没有 31 节的摘要。要看哪节，回 [AGENTS.md 的目录](../AGENTS.md#目录)。
- 没有多代理评审编排。那是团队规模和风险上来之后的事。
- 没有配套的门禁脚本。第 6 节明确禁止为文档单独搭守卫（仓库已有要求就跟着走），脚本按你自己项目的情况写。
