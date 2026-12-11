# AI Agent Playbook

一份给人看、也给 agent 读的 AI 开发协作手册：怎么接活、怎么改代码、怎么评审、怎么发布、怎么不把库删了。

[![Format](https://img.shields.io/badge/format-Markdown-000000)](AGENTS.md)
[![Language](https://img.shields.io/badge/language-%E4%B8%AD%E6%96%87-D97757)](AGENTS.md)
[![Status](https://img.shields.io/badge/status-v1.2.11-2ea44f)](CHANGELOG.md)
[![License](https://img.shields.io/badge/license-MIT-2ea44f)](LICENSE)

![AI Agent Playbook：和 AI agent 一起干活的工程协作手册](assets/social-preview.png)

> [!NOTE]
> 当前版本：v1.2.11 · 2026-12-09。正文共 31 节，约 1050 行。
>
> **给谁看**：用 Claude Code、Codex、dsh-tui、Orca 写代码的人，以及要给团队定 AI 底线的人。不适合谁见[文末](#不适合谁)。**第一步**：不用读完。先走一遍 [30 分钟落地清单](docs/quickstart.md)，走通了再按节查。
>
> 这是通用基线，不是一次性全上的流程。小项目先保命，流程按团队、风险、用户量逐步加。

<details>
<summary>目录</summary>

- [为什么有这份东西](#为什么有这份东西)
- [里面有什么](#里面有什么)
- [怎么用](#怎么用)
- [推荐搭配](#推荐搭配)
  - [开发范式](#开发范式)
    - [推广](#推广)
  - [Skill](#skill)
  - [CLI 工具](#cli-工具)
  - [软件](#软件)
- [适合谁](#适合谁)
- [不适合谁](#不适合谁)
- [设计参考](#设计参考)
- [参与](#参与)
- [License](#license)

</details>

> 直接分享某一节：在页面地址后加锚点，例如 `https://github.com/MisonL/ai-agent-playbook#开发范式`。

## 为什么有这份东西

AI agent 很快，但缺判断。真正的事故往往不是“不会写代码”，而是：

- 在错误的环境里跑了正确的命令；
- 为了过测试、过检查，顺手加了 `--force`；
- 把生产凭据带到了开发机；
- 清理时把 `$HOME` 当成了临时目录。

这份手册把这些教训写成能直接照做的动作和检查点，覆盖从动手到上线、从代码到文档、从本机到三端 H5。它故意不配套脚本：门禁和守卫按项目风险自建（别为文档本身单独搭门禁脚本，仓库已有要求就跟着走，见正文第 6 节），手册只负责说清什么算过、什么算红。

## 里面有什么

```mermaid
flowchart LR
  A[总则与做事方式] --> B[安全与数据]
  B --> C[工程与交付]
  C --> D[协作与资源]
  D --> E[工具与环境]
  E --> F[运行与收尾]
```

| 部分 | 你会读到 |
| --- | --- |
| 一、总则与做事方式 | 态度、沟通与证据、动手前、找文件、改什么、怎么算做完 |
| 二、安全与数据 | 安全底线、应用安全、云凭据、防删库、数据库 |
| 三、工程与交付 | 技术选型与架构、设计评审、设计审美、GitHub/GitLab、发布、环境链路、日志、文档 |
| 四、协作与资源 | 和人协作、worker/subagent、长任务、常驻会话与清理 |
| 五、工具与环境 | 装工具/换源、跨平台、SSH、Docker、Orca、ego-browser、联网搜索、Skills/MCP |
| 六、运行与收尾 | 生产/共享主机、常见坑、维护 |

正文在 [AGENTS.md](AGENTS.md)，文件开头有完整目录和阅读路径。

## 怎么用

| 场景 | 做法 |
| --- | --- |
| 全局使用 | 放到 `~/.agents/AGENTS.md`，再在 `~/.claude/CLAUDE.md` 里写一行 `@~/.agents/AGENTS.md`（推荐写法；也可写进 `~/.claude/rules/` 下不带 `paths` 的 `.md` 规则文件，同样生效）——Claude Code 用户级会读 `~/.claude/CLAUDE.md` 和 `~/.claude/rules/` 下的规则文件，但不会自动读 `.agents/`，不做这个导入就不生效（Cowork 桌面会话会跳过解析到会话工作目录外的导入，`~/.agents/` 通常在其外）；Codex 用软链（命令见 quickstart 第 1 步）；dsh 按其 profile 配置读取 `~/.agents/AGENTS.md`（是否注入全文看 profile，可能只提示文件存在，见正文开头）。已有自己的全局指令时，挑要采用的条目合并进去，别整份替换 |
| 单项目使用 | 项目里已有 `AGENTS.md` 就先备份对照着合并，别直接盖 |
| 团队使用 | 先对齐，再补项目特例；项目流程放项目 `AGENTS.md` 或项目级 skill |

```bash
DEST="$HOME/.agents/AGENTS.md"
mkdir -p "$(dirname "$DEST")"
if [ -e "$DEST" ] || [ -L "$DEST" ]; then
  echo "$DEST 已存在：先自己备份，再对照着挑要采用的条目，别整份覆盖。"
else
  cp -n AGENTS.md "$DEST" && echo "已放到 $DEST；装完用 shasum -a 256 对一下两边的哈希，确认复制完整。"
fi
```

成功时打印目标路径和哈希核对提示；目标已存在则打印提示、不改动（`cp -n` 不覆盖已有文件）。复制被中断可能留下不完整的文件——重跑前先核对或删掉它，装完一律用 `shasum -a 256` 比两边哈希。全局装完再在 `~/.claude/CLAUDE.md` 写一行 `@~/.agents/AGENTS.md`（见上表）。

> [!WARNING]
> 上面这条装的是全局 `~/.agents/AGENTS.md`。**项目级不要整份复制**：Codex 项目级指令链默认共享 32 KiB 预算（`project_doc_max_bytes` 可调；多层项目文件共用，整份约 100 KB 会超限截断并提示），Claude Code 项目级默认读 `CLAUDE.md`（读 `AGENTS.md` 的条件和例外见 [quickstart](docs/quickstart.md) 第 1 步）——按上表挑要采用的条目合并。目标已存在（文件、目录或软链都算）就停下，不碰它。备份和合并由你自己做。

> [!TIP]
> 不要整份照搬。先读「总则与做事方式」和「安全与数据」，其余按任务查。

## 推荐搭配

工具是搭配建议，不是硬依赖。按项目现有栈来，不要为了这份清单换工具。

下面这份清单截至 **2026-12-07**（链接可达性与 skill 名已重核；模型 ID 和工具版本随账号/渠道变化，用之前自己核当前版本）。表里的链接是项目或产品主页，不是该 skill 的安装页——内置 skill 随对应工具提供，第三方的按名字去它仓库的 skills 目录找。

### 开发范式

| 场景 | 推荐 |
| --- | --- |
| 主力开发 | Claude Code / dsh-tui |
| 代码评审、研究 | Codex |
| Claude Code / dsh-tui 模型 | `deepseek-v4.1-flash`；1M context，800k 自动压缩；开视觉 |
| Codex 模型 | `gpt-6.1-sol` / `gpt-6.2-sol` |
| Orca 移动端用得多 | Claude Code 主力；dsh-tui 兼容性不够好 |

主力开发需要长上下文和稳定的工具调用；Codex 的强项是审查和研究，不要让它长期占着主开发位。模型和上下文按账号/渠道能力来，1M context 和视觉不是所有套餐都稳定，先确认可用再开。

#### 推广

> 推广链接：[StraitAPI](https://straitapi.com/sign-up?aff=IPPT&utm_source=github&utm_medium=readme&utm_campaign=ai-agent-playbook&utm_content=model-section) — API 中转站，主打 `deepseek-v4.1-flash`。「缓存命中率 99.97%+」不是服务商宣传口径，是作者自己账号的实测值：2026-12-03 的 `deepseek-v4.1-flash` 请求，逐次缓存命中率在 99%–100%，多数是 100%。

![StraitAPI 用量面板：2026-12-03 的 deepseek-v4.1-flash 请求逐次缓存命中 99%–100%](assets/straitapi-usage-cache.jpg)

*图：StraitAPI 用量面板，作者自己账号 2026-12-03 的记录；每行右侧「缓存↓」是该次请求的命中量与本行 Token 之比。*

### Skill

| 任务 | 推荐 skill |
| --- | --- |
| 需求/方案 | [`superpowers:brainstorming`](https://github.com/obra/superpowers)、[`superpowers:writing-plans`](https://github.com/obra/superpowers) |
| 隔离开发 | [`superpowers:using-git-worktrees`](https://github.com/obra/superpowers) |
| 核心测试 | [`superpowers:test-driven-development`](https://github.com/obra/superpowers) |
| 排查 bug | [`superpowers:systematic-debugging`](https://github.com/obra/superpowers) |
| 交付前 | [`superpowers:verification-before-completion`](https://github.com/obra/superpowers) |
| 代码评审 | [`superpowers:requesting-code-review`](https://github.com/obra/superpowers)、[`code-review`](https://docs.coderabbit.ai/cli)、[`security-review`](https://code.claude.com/docs/en/commands)（Claude Code 内置命令） |
| Orca 多代理 | [`orca-cli`](https://github.com/stablyai/orca)、[`orchestration`](https://github.com/stablyai/orca) |
| 前端/设计 | [`modern-web-guidance`](https://github.com/GoogleChrome/modern-web-guidance)、[`make-interfaces-feel-better`](https://github.com/jakubkrehel/make-interfaces-feel-better)、[`dataviz`](https://claude.com/claude-code)（内置）、[`web-perf`](https://claude.com/claude-code)（内置） |
| 浏览器 | [`ego-browser`](https://github.com/citrolabs/ego-lite) |
| 文档/知识库 | [`convert-documents-to-markdown`](https://claude.com/claude-code)（随环境提供）、`weknora-kb-format`（作者自建 skill，未公开发布，没有安装入口） |
| 联网检索 | [`keenable-cli`](https://github.com/keenableai/keenable-cli)、[`tavily-research`](https://github.com/tavily-ai/skills)、[`firecrawl`](https://github.com/firecrawl/firecrawl) |
| 项目级 skill | [`skill-creator`](https://github.com/anthropics/skills/tree/main/skills/skill-creator)、[`superpowers:writing-skills`](https://github.com/obra/superpowers) |

### CLI 工具

只列专用 CLI；`git`、`curl`、`docker`、`ssh`、`tmux`、`npm` 这些系统/基础命令不在这里重复。

| 工具 | 用途 | 搭配 skill |
| --- | --- | --- |
| [`orca`](https://github.com/stablyai/orca) | 工作区、终端、worker、automation | [`orca-cli`](https://github.com/stablyai/orca)、[`orchestration`](https://github.com/stablyai/orca) |
| [`gh`](https://cli.github.com) / [`glab`](https://gitlab.com/gitlab-org/cli) | GitHub / GitLab | — |
| [`keenable`](https://github.com/keenableai/keenable-cli) | 搜索、单页抓取 | [`keenable-cli`](https://github.com/keenableai/keenable-cli) |
| [`tvly`](https://github.com/tavily-ai/cli) | 深度研究、多源检索 | [`tavily-research`](https://github.com/tavily-ai/skills) |
| [`firecrawl`](https://github.com/firecrawl/firecrawl) | 抓站、爬站、结构化抽取 | [`firecrawl`](https://github.com/firecrawl/firecrawl) |
| [`ego-browser`](https://github.com/citrolabs/ego-lite) | 真实浏览器操作 | [`ego-browser`](https://github.com/citrolabs/ego-lite) |

### 软件

| 软件 | 用途 | 搭配 skill |
| --- | --- | --- |
| [Claude Code](https://claude.com/claude-code) / [Codex](https://github.com/openai/codex) / [dsh-tui](https://github.com/ccch1mneyyy/dsh-TUI) | 跑 agent | [`superpowers:*`](https://github.com/obra/superpowers)、[Anthropic skills](https://github.com/anthropics/skills) |
| [Orca](https://github.com/stablyai/orca) | 多工作区、多 agent 编排 | [`orca-cli`](https://github.com/stablyai/orca)、[`orchestration`](https://github.com/stablyai/orca) |
| [Windows Terminal](https://github.com/microsoft/terminal) | Windows 终端 | — |
| [Git Bash](https://git-scm.com/downloads) | Windows 下的 Unix shell | — |
| [PowerShell 7+](https://github.com/PowerShell/PowerShell) | Windows 脚本 | — |
| [Kiri](https://github.com/libracoder/kiri) | macOS/Windows 办公电脑容器，替代 Docker Desktop | — |
| [Docker CE](https://docs.docker.com/engine/install/) | Linux 服务器/开发机容器 | — |

> 办公电脑不推荐 Docker Desktop（dddd）；macOS/Windows 用 Kiri，Linux 用 Docker CE。

## 适合谁

- 用 Claude Code、Codex、dsh-tui、Orca 等工具写代码的人。
- 需要给团队起草 AI 开发底线的 tech lead——当素材和起点用，不是现成的治理流程：角色、例外流程、复核节奏、审计证据都得自己补。
- 被 agent 的“我修好了”坑过的人。

## 不适合谁

- 想要一套一键配置、开箱即用的框架。
- 想要替代项目自己的架构文档、API 文档和 runbook。
- 小项目想一上来就上完整流程。

## 设计参考

见正文[第 12 节「设计审美与体验」](AGENTS.md#12-设计审美与体验)：Claude 的暖白/珊瑚体系，加 Linear、Vercel、Stripe、Raycast、Apple HIG 的排版原则。只学原则，不抄皮。

## 参与

- 发现规则不通用、过时或互相矛盾，开 issue。
- PR 请保持“一条规则一个场景”，能落到动作上。
- 项目特例不要回填全局；放项目自己的 `AGENTS.md` 或项目级 skill。
- 不要提交密钥、客户数据或内部地址。
- 提交用 GitHub noreply 邮箱，别暴露真实邮箱。
- 发布与同步口径：本仓库是作者全局指令的**发布物**。改动先并入作者真源，再同步到这里并打 tag；外部 PR 经评审后由作者并入真源再发版，不会因为 PR 被合并就直接改变他本机 agent 的行为。
- 版本号、tag 与 [CHANGELOG](CHANGELOG.md) 三处保持一致；删规则或改口径要在 CHANGELOG 单独写清影响谁、怎么迁移。
- 版本号写法：本仓库从 `v1.1.1` 起一律三段式 `vMAJOR.MINOR.PATCH`。更早的 `v1.0`、`v1.1` 是两段式，已发布的 tag 不移动，也不拿它们当后来的写法范例。

## License

MIT. See [LICENSE](LICENSE).
