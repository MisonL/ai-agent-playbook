# Changelog

本文件记录对外可见的变更。分类用 Keep a Changelog，版本号遵循 SemVer。

## [Unreleased]

## [v1.4.0] - 2026-12-24

> PR：[#63](https://github.com/MisonL/ai-agent-playbook/pull/63)、[#64](https://github.com/MisonL/ai-agent-playbook/pull/64)、[#65](https://github.com/MisonL/ai-agent-playbook/pull/65)、[#66](https://github.com/MisonL/ai-agent-playbook/pull/66)

### Added
- 第 13 节「多代理评审和分级」补一段非代码产出的评审门槛：调研报告、方案对比、选型结论、可行性判断同样先评审再交付，循环到 P0、P1、P2、P3 全部清零，并给出这类产出的分级对应（结论或数据错 P0、关键依据站不住或漏决定性约束 P1、前提边界与对比维度缺失 P2、结构措辞与指向失效 P3），出处缺失按 P1/P2 处理、推断与未覆盖分开标。此前正文只覆盖代码（§13）和设计稿（§11），调研类交付没有任何评审条目，P3 在这类产出上等于没被要求过。第 18 节加同口径的收口句、第 30 节速查表加「调研/方案评审」一行；§17 的本仓库体积口径改为约 110 KB、README 的行数改为约 1100 行，随正文同步。
- 第 13 节「多代理评审和分级」补两条评审执行细则：评审 agent 默认 Codex，渠道不可用（额度用尽、403、5xx、长上下文报错、同一轮反复中断）时改用 Claude Code 或 dsh 顶上，换人的那一轮要在评审记录里写明用的哪个 agent；有 CodeRabbit CLI 时再挂一路机器评审（`coderabbit review --agent --base-commit <比较基线提交号> --fresh --committed`，`--base-commit` 是官方文档写明的比较提交参数、CLI 0.9.9 起可用它比只存在于本地的提交、`coderabbit review --help` 也列该参数，不带 `--fresh` 会拿到 `reused:true` 的缓存假 0 条；评审失败或没覆盖全部文件时即便已打印 findings 也以退出码 1 结束、`complete` 事件可带 `outcome: failed` 或正整数 `unreviewedFileCount`，退出码非 0 或未覆盖全部文件不能当完整评审：先解决失败原因重跑评审，报告列出的未审文件再补审），并写明它审的是与比较基线的 diff、未加入 Git 的新文件会被跳过（保持 `--committed` 冻结口径就把文件 add 并提交；要连未跟踪一起审得另跑一次、先去掉 `--committed` 再加 `--include-untracked`，按工作区范围审不能当冻结提交号审，且 `--include-untracked` 不能与 `--committed` 同用会被拒；`--include-untracked` 只收非 ignored 的未跟踪文件，被 `.gitignore` 忽略的要 `git add -f` 提交后按冻结提交号审）、额度按滚动窗口计可用 `coderabbit --usage` 查剩余与回满、一轮修完跑一次、额度用尽就跳过并如实记录、临近回满挂定时任务补跑、finding 仍要自己核过再采纳；另补两条边界——`--base` 会写进仓库 git 配置（`coderabbit.basebranch`）导致后续不带该参数的评审比错基线（改用固定提交就传 `--base-commit`，不写这条配置），以及这是云端评审、代码会外发给 CodeRabbit 及其模型服务商，受限仓库或客户代码要先确认允许外送；并写明送审范围——未提交的跟踪改动默认也在 diff 内（`--committed` 只审已提交改动，但对象是当前 HEAD、不钉在记录的提交上：按冻结提交号审要到该提交号的隔离检出里跑并跑前 `git rev-parse HEAD` 核对——Orca 用 `orca worktree create --repo <选择器> --base-branch <提交号> --name <名称>`，其他环境用 `git worktree add --detach <路径> <提交号>`——别让轮次中未提交的改动或前移的 HEAD 混进报告），跑前按实际参数核对送审内容（`--committed` 只含已提交改动，但按整份被改文件核——文档只写读快照里被审文件的内容、没写只上传 diff 行，diff 之外的未改动内容也可能随文件发出；不带时已提交、已暂存、未暂存的跟踪改动都算；`--include-untracked`（只能配不带 `--committed` 的范围）另加未跟踪文件；`--context` 发工作区原文含未提交改动、`--config` 从文件系统读、不传 `--config` 时 CLI 还会自动找仓里的配置文件（按 `.coderabbit.yaml`/`.coderabbit.yml`/`coderabbit.yaml`/`coderabbit.yml`/`.coderabbit.config.ts` 逐个查，每个先 review 目录、再仓库根，找到第一个即停，`--committed` 读快照）；其中 `.coderabbit.yaml`/`.coderabbit.yml`/`.coderabbit.config.ts` 会被应用并发送，若先找到 `coderabbit.yaml`/`coderabbit.yml` 则只按组织设置、不发仓库文件（即使另有 `.coderabbit.config.ts` 也不发），也要逐一看；用这两项做冻结提交号评审时它们也属于送审内容，要各复制成不可变副本、把副本路径传给 CLI 并记录副本的内容哈希，不能只记可写原文件的哈希）里没有凭据和客户数据。此前 §11 与 §13 各写了一次「默认 Codex」，但没说渠道挂了怎么替补，也没有机器评审这一路的跑法。

- 按 2026-12-23 总结的本机 Agent 使用经验补齐五处开发规则（PR #65）：
  1. §13「多代理评审和分级」新增评审轮次纪律——轮次派出后被评稿提交号即冻结；送审前把要审的改动都提交，记录以该提交号为准，不拿未提交工作区当被评稿；比较基线也记提交号（全量轮次记 `git merge-base <基线分支> <被评稿提交号>`——根提交没有父时 merge-base 返回被评稿本身、diff 为空，改与空树（`git hash-object -t tree /dev/null`）比较或全量评审——delta 轮次记上一轮冻结提交号），别只记会移动的分支名，CodeRabbit 用 `--base-commit <该提交号>`；不在 Git 仓库里的交付每轮用一份新的不可变副本加内容哈希（如 sha256）作为该轮基线——首轮没有上一轮副本，直接对当前冻结副本做全量评审（没有比较基线）；改稿另存新副本不覆盖旧副本、delta 轮次以上一轮那份副本为比较基线——记录副本路径与哈希，评审者直接读这份副本并用哈希标识；轮次中要改稿先把旧轮次标成仅对旧基线有效并在评审记录里开新轮次，改动攒到该轮全部报告回来再一次性落稿（Git 交付提交成新提交，非 Git 交付另存一份新副本），再登记新轮次的基线（提交号，或副本路径与哈希）和行数；每轮登记被评稿提交号与行数（非 Git 交付登记副本路径、哈希与行数），引用位置用「小节号 + 原文短句」、裸行号必须带提交号（非 Git 交付带该轮副本的哈希）、不许只写「vN」；中途换过基线的轮次不算 P0~P3 清零依据，须补一次小范围 delta 复核（核改动过的节及受影响的调用方或契约，改了接口定义时未改动的调用方也要核），优先找原评审者、不可用或中断时按本节替代规则找独立评审者并记录换人，逐条给「成立 / 已过时 / 新引入」三态；有提交号的 Git 交付，评审者（subagent 与 worker）在按该提交号建的隔离检出里读稿（Orca 里用 `orca worktree create --repo <选择器> --base-branch <提交号> --name <名称>`，不手工 `git worktree add`；其他环境用 `git worktree add --detach <路径> <提交号>` 或独立克隆），不共用可写工作区；Orca 建工作区按仓库 setup 策略决定是否跑 setup 钩子（`--setup run|skip|inherit`），跳过会改被评文件的 setup（`--setup skip`），或等 setup 结束再开评前核对 HEAD 等于该提交号、`git status --porcelain` 为空、索引没有 assume-unchanged/skip-worktree 标记（`git ls-files -v`）、且 `git hash-object -- "$f"` 与 `git rev-parse "HEAD:$f"` 逐项一致（路径要引用；符号链接改核 `git cat-file -p "HEAD:$f"` 与 `readlink "$f"`，提交删除的文件按应不存在核对、旧内容从基线读，子模块 gitlink 按提交记录的提交号核，`ident` 这类 checkout 属性改核工作区字节与干净检出逐字节比对）后再开评，评审期间被评文件不变——setup 打了 assume-unchanged 标记又改文件时 status/`git diff HEAD` 都为空、HEAD 仍是记录提交号但读到的内容已变；delta 复核的前提是上一轮冻结提交仍是当前被评提交的祖先，rebase 过就按共同祖先重跑全量轮次。
  2. §13 循环上限句补「单条交付累计超过 5 轮还不收敛，先停下报轮次台账（每轮基线提交号、新增和已关闭问题数）由人定」；原来的「并行 worker 按机器和额度控制」改为可执行判据——起之前看一次内存/swap/负载（macOS `vm_stat` / `sysctl vm.swapusage` / `uptime`，Linux `free` / `uptime`，Windows `Get-CimInstance Win32_OperatingSystem | Select-Object TotalVisibleMemorySize,FreePhysicalMemory,SizeStoredInPagingFiles,FreeSpaceInPagingFiles` / `Get-CimInstance Win32_Processor | Select-Object DeviceID,LoadPercentage`，对照第 22 节），资源紧就先 `orca orchestration worker-release --dispatch <dispatch_id>` 收回自己已结束的 worker、退出闲置会话再起新活，多路评审以 2~4 路为度、不叠着重活。
  3. §13 评审对象段把文档类交付（README、教程、发布说明、设计/方案文档）并入评审门槛，补文档类分级（与代码或实测不一致、旧口径残留：影响行为/安全/发布 P0，其余关键但可局部修正 P1；悬空指向、无落点承诺 P2；结构措辞 P3）与改写必备的「旧内容回查」（旧文切句查落点，作废口径或敏感内容的删除要写理由）、同步迁移仓库已有反查守卫。
  4. §28 子代理/worker 报告段补「完成声明同理」：报「已提交 / 已推送 / 门禁全绿 / 已修复 N 条」，采信或转述前自己跑命令核——本地提交看 `git rev-parse HEAD` / `git show <sha>`、推送用 `git ls-remote <remote> <ref>` 比对 SHA（先 `git remote get-url --push --all <remote>` 确认推送地址，与 fetch 地址不同时按每个推送地址各自比对；查不到记未核实）、PR head 用 `gh pr view <n> --json headRefOid`、门禁日志逐项核每个门禁的退出码和结果、有没有被跳过（失败或跳过也可能打出结束标记，不能只看结束标记）、修复条数对冻结评审/复评报告原文；给 worker 下修复指令前先读复评报告原文。
  5. §25 起 worker 段补默认分支同步（`new-child` 显式带 `--base-branch <记录的基线提交号>` 与 `--name <名称>`——旧版服务端仍要求 new-child 带 `--name`（不带会被拒），新版不带给默认名，带上各版本都能起——并核对新工作区 HEAD 等于记录的基线——传提交号不传会移动的分支名（记录基线后分支前移会让 worker 从新位置起，启动后核对虽能发现、worker 可能已执行任务）；Orca 仓库可配默认 base ref（`orca repo set-base-ref`，`orca repo list --json` 的 `baseRef`），不带会从那个 ref 切；本地有远端时先 `git fetch <远端> refs/heads/<默认分支>:refs/remotes/<远端>/<默认分支>`（显式 refspec 不管远端 fetch refspec 怎么配都会更新 `<远端>/<默认分支>`；默认 clone 的 refspec 下裸 `git fetch <远端> <默认分支>` 也会更新它，但远端 fetch refspec 不含默认分支时，只跑 `git fetch <远端>` 不更新它、裸 `git fetch <远端> <默认分支>` 只写 FETCH_HEAD；fetch 失败就停下），`<远端>` 指正式仓库那个、用 `git remote -v` 确认，fork 场景是 `upstream` 不是 fork 的 `origin`；基线按任务依赖选：独立新活取默认分支，修功能分支上已提交的改动或做依赖它的活就记该功能分支的提交号并传给 `--base-branch`（从默认分支切的新工作区没有这些改动）；取默认分支基线时记下取回的提交号 `TARGET=$(git rev-parse refs/remotes/<远端>/<默认分支>)`，核对与合并只用 `$TARGET`。切分支、快进前先做忽略文件冲突核对（`git status --porcelain` 为空挡不住被忽略的同名本地文件被静默覆盖）：在要操作的工作树根目录跑（子目录下两条命令路径口径错位）；被忽略文件用 `git ls-files --others --ignored --exclude-standard -z`、受跟踪文件用 `git diff --name-only -z <基>..<目标>`（两侧 NUL 分隔裸路径，别拿 `--porcelain` 文本比）；`git switch <默认分支>` 前查 `HEAD..refs/heads/<默认分支>`、快进默认分支前查 `refs/heads/<默认分支>..$TARGET`、从 `$TARGET` 直接切新分支（回退路径）前查 `HEAD..$TARGET`；同路径、父子关系与仅大小写不同（大小写不敏感文件系统上被忽略的 `Config.env` 会被目标提交的 `config.env` 静默覆盖，实测 merge 返回 0）都算冲突，别只凭 `git config core.ignorecase` 决定折叠（可被手工改写，设 false 仍覆盖），大小写不敏感平台不管该值都先折叠比对；macOS 上 NFC/NFD 也是同一物理文件（`core.precomposeUnicode=false` 时被忽略的 NFD 路径与目标 NFC 路径裸字节不同，实测 merge 仍返回 0 并覆盖），比对前统一按 NFC 规范化；有冲突先挪走/备份或改用按 `$TARGET` 建的独立干净工作树。然后在自己检出的默认分支干净工作树里 `git merge --ff-only "$TARGET"`（`git -C <该工作树> merge --ff-only "$TARGET"`，别 `git pull` 重新 fetch），或默认分支没被别处占用时先 `git switch <默认分支>`（切前先核对再 `git status --porcelain` 确认干净——`git switch` 不要求干净，未提交改动可能被带过去，会覆盖则中止）再同样的 merge，没得到同意别在别人的工作树里更新；合并后 `git rev-parse refs/heads/<默认分支>` 应等于 `$TARGET`，不一致停下问人、别从它切基线；默认分支被别人的工作树检出、或那个工作树有未提交改动（没有可安全 pull 的工作树，Git 也不允许同一分支在两个工作树同时检出）时就别动那个工作树，先 `git fetch <远端> refs/heads/<默认分支>:refs/remotes/<远端>/<默认分支>`（失败就停下）并记下 `TARGET`，按从 `$TARGET` 切新分支的口径（核对 `HEAD..$TARGET`、`git status --porcelain` 确认干净）再拿 `$TARGET` 当基线；`git merge --ff-only` 只更新当前分支，别在功能分支上合并默认分支，别用 push 代替；没有远端如纯本地仓库就跳过这步，直接用本地默认分支并把它当时的提交号记成基线）（`--base-branch main` 吃本地分支，落后会从旧基线切出冲突 PR 且 worker 把旧基线事实当真；报告和评审记录写清基线提交号）；§13「从最新的默认分支切功能分支」补同口径（同样限定「自己检出的干净工作树」，默认分支被别人的工作树检出或有未提交改动时直接改用刚 fetch 的远端追踪提交号）；§20 闲置会话句补关闭判据（做完无待办就退出关终端；长时间占 CPU 先用 `ps`、`sample <pid>`（macOS）或 §22 的替代命令看是否空转，是就关掉）；§18 公开地方脱敏句扩为具体占位符清单（银行/产品名、内部映射名、主机名、设备 ID、USB vendor:product 等厂商标识、真实路径与工单号）。
  体积口径随正文增长同步：§17 发布物仓库条与 README WARNING 改为约 133 KB、文首改为「十三万字节左右」（现 136,135 字节 / 1103 行）；§22 速查表同步把「看内存和 swap」改为看内存、swap 和负载（补 macOS/Linux `uptime`、Windows `LoadPercentage`）并新增「看进程是否空转（采样）」一行，该行与 §20 都写明两次采样的 CPU 差值只是当前负载、不是进度，判是否空转还要看任务输出/线程栈/等待状态，别只凭 CPU 增量关会话。


### Changed
- 第 11 节「设计稿评审」与第 13 节「多代理评审和分级」的循环句补充阻塞项落地要求：确实修不了的，写成明确的阻塞项和负责人，由人决定，并记进 issue 或决策记录（§13 另带「只写在对话里会随会话结束丢失」的理由句）。这是 v1.3.0 发布前 PR #61 的 CodeRabbit 评审（第 3 轮）提的 §13 minor（阻塞项没有落地记录的地方），当时因真源不可改登记为遗留建议；§11 的同款缺口由 PR #63 的独立评审指出，已由真源作者补齐，本次随真源同步并入仓库。
- 文档自述的体积口径随正文增长更新：文件开头「怎么用这份文档」的「十万字节左右」改为「十一万字节左右」（现 113,144 字节），README WARNING 里「整份约 107 KB」改为约 110 KB。前者是 PR #64 之前就已存在的漂移（超出自述约 10 KB），一并修正。

## [v1.3.0] - 2026-12-17

> PR：[#54](https://github.com/MisonL/ai-agent-playbook/pull/54)、[#56](https://github.com/MisonL/ai-agent-playbook/pull/56)、[#57](https://github.com/MisonL/ai-agent-playbook/pull/57)、[#58](https://github.com/MisonL/ai-agent-playbook/pull/58)、[#59](https://github.com/MisonL/ai-agent-playbook/pull/59)、[#60](https://github.com/MisonL/ai-agent-playbook/pull/60)、[#61](https://github.com/MisonL/ai-agent-playbook/pull/61)、[#62](https://github.com/MisonL/ai-agent-playbook/pull/62)

### Added
- 第 17 节新增「给 Agent 的指引：怎样写项目 AGENTS.md」：把项目 `AGENTS.md` 当作会加载它的工具里的常驻上下文来写（未信任的项目和 `project_doc_max_bytes = 0` 不加载；Claude Code 项目级默认读 `CLAUDE.md`）——`project_doc_max_bytes`（默认 32 KiB）只限项目文档链，全局文件全文注入但不占这份预算，`Combined user instructions` 只是总量提示，`Loaded only N of M bytes`（当前文件截断）与 `Skipped project instructions`（下层文件被整份跳过）才是真丢失（codex-cli 0.177.4 实测）；正文只放契约、不变量、模块职责与修改边界、验证命令、门禁清单，历史记录、一次性教程和过程记录外移，重复工作流提炼成项目级 skill；防止把“当前基线”写成“逐版历史堆叠”；文档瘦身同步迁移反查守卫；`AGENTS.override.md` 的两个正当场景（发布物仓库挡重复装载、超大文档仓库放本地指引并先保留安全边界与不变量，均写进本地排除文件、不入库，排除路径先用 `git check-ignore` 确认命中再创建 override；排除文件用 `git rev-parse --git-path info/exclude` 定位以兼容 linked worktree）与项目层空文件静默顶掉同目录 `AGENTS.md` 的差异；用 `codex debug prompt-input` 验证实际注入。README 的行数与体积口径同步更新（约 1080 行 / 约 106 KB）。
- 文件开头新增「stele：跨 Agent 记忆」小节（`<!-- stele:start -->` / `<!-- stele:end -->` 包裹）：`~/.stele/` 下的纯 Markdown 跨 Agent 记忆，`project` 作用域本仓库、`global` 跨项目；只通过 `stele` CLI 读写、不直接编辑文件（会绕过 etag 和密钥检查）；开工先 `stele ls`，相关的 `stele cat <id>` 读原文，上下文压缩后重跑，列表为空就直接干活；长期约定、偏好、纠错当场用 `stele add` 写入（多行用 `--stdin`，跨项目加 `--scope global`），改或删先 `stele cat <id>` 拿 etag 再 `stele edit` / `stele rm`；不记代码或 `git log` 能查到的、一次性要求、任何密钥；环境里没有 `stele`（`stele ls` 报 command not found）就跳过本节直接干活，不构成前置依赖。README 的行数与体积口径同步更新（约 1091 行 / 约 107 KB）；quickstart 第 1 步工具表后补一句 stele 开工提示（`stele ls`，只通过 CLI 读写）。

### Changed
- 评审门槛由「P0~P2 清零」收紧为「P0~P3 清零」，共 19 处：§11 设计稿评审（门槛句、P3 定级句、循环句、进开发前句）、§12 末尾「评审」小节（设计稿评审流程句）、§13 评审和分级（分级句、P3 定级句、循环句、提 PR 前句、循环上限句）、§14 大版本 checklist（收尾条、go/no-go 条）、§15 预生产/晋级门槛两小节（预生产句、晋级门槛句）、§18 和人协作（2 处）、§30 常见坑表（大版本发布、评审门槛、设计稿评审三行）；P3 也必须在进开发前/合并前/发布前清零，确实修不了的写成明确的阻塞项和负责人由人决定，不能当作可遗留的小问题。`docs/quickstart.md` 第 2 步「提 PR 前 P0~P2 清零」与第 3 步「复评直到 P0~P2 清零」同步改为 P0~P3。§17「发布物仓库」条的本仓库体积口径由「约 106 KB」更正为「约 107 KB」（109,628 字节 = 107.06 KiB），与 README WARNING 一致。

### Fixed
- 第 26/27 节单页抓取路由冲突：§26 原写「单页或少量页面的抓取走浏览器」，§27 又写 `firecrawl scrape` 抓单页、已知 URL 用 `WebFetch`/`keenable fetch`。§26 改为按场景分三类——需要登录态/点击交互的走浏览器（Orca 内嵌入式优先）、只读已知 URL 正文用 `WebFetch`/`keenable fetch`、批量/爬站/结构化抽取用 `firecrawl`；§27 的交互单页改指第 26 节优先级；§30 常见坑表同步改为按第 26 节分流（原写「单页走浏览器」）。
- `docs/quickstart.md` 密钥扫描通过标准补退出码判据：`rg` 退出码 1 才是没有命中，2 及以上表示扫描本身出错（软链环、权限、路径），按未完成处理（夹具：软链环时 stdout 有命中行、rc=2）。
- 第 27 节「监控网页变化」拆开写：固定 URL/页面变化用 `firecrawl monitor create`，示例补上必填的 `--name` 与 `--schedule`/`--cron`（安装版源码 `buildCreateBody` 校验，只给 `--page` 直接报错）；按主题盯新闻/新页面用 `keenable monitors create '<topic>'`（Keenable 0.9.0 `monitors --help` 只接受主题、无 `--page`）。
- 第 25 节 worker 重试的放置说明按 Orca 1.4.299 `worker-start --help` 修正：`--retry-of` 同机默认复用被重试 Dispatch 的工作区（不带 `--worktree`/`--terminal`，工作区没了会失败）；需要钉住同机具体工作区时显式给 `--worktree` 指定原工作区（新建工作区再加对的 `--repo`）；跨机重试时 `--worktree` 选目标机上的工作区、`--on` 指向目标机，从别处发起要回到原机器带同一个 `--on`；旧版本不一定支持复用：1.4.205 上重试会落到调用者自己的工作区、主检出下会落到 main（上游 issue #21442；修复 PR 2026-12-05 合并，issue 12-07 关闭）。原「放置不会继承」与当前帮助相反。
- `docs/quickstart.md`「第一次走不通，说明流程对现在的项目太重」限定为流程本身卡住（要求项目里没有的 CI 检查、强制走没人能做的评审），并按第 2 步口径降到项目实际能承担的级别；真实的测试/构建失败要先按正文查根因修好，不能当流程问题砍掉。
- `docs/quickstart.md` 第 1 步「这一步不做，下面哪条都落空」限定为导入这一步（全局或单项目任选一种），并把「先把手册放到 `~/.agents/AGENTS.md`」限定为全局使用——单项目直接合并进项目 `AGENTS.md`，不再把全局文件说成唯一前提。
- `docs/quickstart.md`「要看哪节，回 README 的目录」改指 `AGENTS.md#目录`：完整 31 节目录在 AGENTS.md，README 只有六部分概览。
- `docs/quickstart.md` 第 6 节守卫措辞补「单独」与既有要求例外（仓库已有要求就跟着走），与正文原意一致。
- `README.md` 复制示例改为 `if/else`（目标不存在才 `cp`），避免原示例在已有目标时 `exit 1` 退出用户当前 shell（夹具复现）；提示从「只做检测」改为「先检测再复制」，不再漏述新路径会复制。
- 第 26 节已知 URL 的抓取补 JS 重页面例外：JS 重的页面按第 27 节用 `firecrawl scrape`，与第 27 节「JS 重页面用 `firecrawl`」对齐，消除单页已知 URL 的路由歧义。
- `README.md` 复制示例补期望结果说明：成功时打印目标路径和哈希核对提示，目标已存在则打印提示、不改动（按本仓库「快速开始要给一行期望输出」的口径）。
- 提交与密钥初筛补暂存区：第 6 节提交前检查改为 `git status` + `git diff --cached --name-only`/`git diff --cached`（`git diff` 是工作区相对暂存区的差异，不是待提交内容；第 13 节同类一句同步改为 `git diff --cached`；`git commit -a` 和带路径的提交从工作区取内容，要显式暂存再复核）；`docs/quickstart.md` 密钥初筛补 `git grep --cached -E` 索引扫描（`git grep` 默认基本正则，`?` 不生效；工作区和暂存区两条扫描都要在仓库根目录跑（历史扫描与目录无关，子目录下 `git grep` 只搜当前目录；`git grep` 退出码 0 命中、1 没命中、2 及以上按未完成；两条 `git log` 扫描非 0 退出也按未完成，对象读取失败等错误只在 stderr、rc 可能仍是 1，stderr 非空也按未完成；`-L` 跟随软链前先确认不越出仓库），并注明 `-uu` 会连 `.git`、依赖和构建目录一起扫（故意不漏，嫌慢按第 4 节缩小范围另扫，别省这步）。
- 第 8 节 dry-run 补两处：terraform 预览按执行模式区分——普通 apply 用普通计划（计划里也可能有删除和替换），`terraform plan -destroy` 只在销毁模式（`terraform destroy` 或 `terraform apply -destroy`）用（它预览的是销毁整个工作区当前管理的全部资源，带 `-target` 时预览也带同样的目标，不是单次 apply 的变更）；SQL 事务演练只对支持事务的语句有效——MySQL 的 DDL（`DROP DATABASE/TABLE`、`TRUNCATE TABLE` 等）会隐式提交、回滚不掉，改用可恢复副本演练。同节 `kubectl delete namespace/pvc` 分写为 `kubectl delete namespace <名字>` 与 `kubectl delete pvc <名字>`（`namespace/pvc` 会被解析成名叫 pvc 的 namespace）。
- 第 6 节 `Test-NetConnection` 注明没有超时参数（自动化在外层限时）；第 23 节 SSH 超时说明补总时限：`ConnectTimeout` 只管建连、`ServerAlive*` 只防死连接，服务器一直有响应时远程命令仍能无限挂着，要总时限就在外层套 `timeout`/`gtimeout`：`timeout 60 ssh …`（只限本地进程，远端要限时在远端也套 `timeout -k 5 60 …`，`-k` 只覆盖受管命令及其进程组；受管命令先退出时同组子进程也可能残留，逃逸的和同组的一起核对）。
- 第 14 节两段式版本限定为 git tag 或展示别名（如 `v1.1`），包和注册表里的 SemVer 值要写全 `1.1.0`（解析器不接受两段式；包/注册表版本一律三段；tag 用三段式，选两段式 tag 的仓库只在 PATCH 为 0 时写 `v1.1`，PATCH 不为 0 仍是三段（`v1.1.1`））；npm 发布后核对预发布用 `npm view <pkg>@next version`（`npm view <pkg> version` 默认看 `latest`）。
- 第 20 节收尾措辞：已结束的 worker 用 `worker-release` 释放终端，`worker-stop` 用于仍运行的 worker；第 24 节 `env_file` 注明不会替你收紧权限（源文件权限要自己设）、值仍进容器环境且 `docker inspect` 可见（不再把 env_file 列为密钥方案；要避开 inspect 用 secret 文件或其它不把值写进容器环境配置的方式）；第 22 节补 PowerShell 5.1 非 ASCII `.ps1` 的 UTF-8 BOM 例外，并注明 `Write-Host` 写信息流、可用 `6>&1` 重定向。
- 第 27/30 节已知 URL 路由补 JS 重页面例外（与第 26 节对齐：JS 重用 `firecrawl scrape`）；第 27 节 `keenable monitors create '<topic>'` 主例补 `--every 1d`，注明不带 `--every`/`--cron` 不会按计划重复跑（`--once` 只能约一次）、手动补跑用 `keenable monitors trigger <monitor-id>`。
- 第 28 节 MCP 工具列表说明更新：未配置或未认证的服务器工具不可调用；已配置但仍在连接且当前请求需要其工具时 Claude 会等待（交互会话可用 `/mcp` 重连）；已连接且声明 `capabilities.tools.listChanged: true` 的服务器可以随 `list_changed` 热更新工具列表（子进程代调的用法保留）。
- 第 18/30 节中断重开指回第 25 节的 `--task` + `--retry-of`（直接新开 spec 是新任务、原任务不结算）；第 5/20 节「迁移类改动只改配置」限定为配置搬迁和靠重启加载的运行配置（数据/表结构迁移按第 9、15 节）；第 31 节 `[Unreleased]` 表述改为「已完成、还没发布的对外可见变更」。
- `docs/quickstart.md` 第 3 步改为「独立评审、修复并复评直到 P0~P2 清零 → 提 PR → PR 审查与 CI」，复评在提 PR 前、与第 13 节一致。
- `README.md` 安装示例改为全局安装（`~/.agents/AGENTS.md` + `@` 导入说明），并注明项目级不要整份复制（Codex 项目级指令链默认共享 32 KiB，`project_doc_max_bytes` 可调，整份约 100 KB 会超限截断并提示；Claude Code 项目级默认读 `CLAUDE.md`，读 `AGENTS.md` 的条件和例外见 quickstart 第 1 步）；安装示例改为 `cp -n`（不覆盖已有文件）+ 成功后打印目标路径与 `shasum` 核对提示；中断可能留下不完整文件，说明里要求重跑前核对或删除；移除与 Orca 无关的 `workers-best-practices` 链接（三处）。
- `docs/quickstart.md` 单项目安装行补 Claude Code 读取条件：项目里已有 `CLAUDE.md`（或 `.claude/CLAUDE.md`、`CLAUDE.local.md`）时 Claude Code 默认不读 `AGENTS.md`，要在已有的那份里写导入或把 Project instructions 设为 `claude-md-and-agents-md`，否则合并进去的规则不生效；导入路径按所在文件目录解析——根目录 `CLAUDE.md`/`CLAUDE.local.md` 用 `@AGENTS.md`，`.claude/CLAUDE.md` 用 `@../AGENTS.md`（2.1.335 无工具探针实测：`@AGENTS.md` 在 `.claude/CLAUDE.md` 里只解析到 `.claude/AGENTS.md`，没有该文件就不加载、不回退项目根；`@../AGENTS.md` 才读到根文件。早前带 Read 工具的探针会被模型自己读文件误导，不算数）。
- `docs/quickstart.md` 暂存区扫描加 `-a`：暂存的二进制文件不加 `-a` 只打印 `Binary file … matches`、看不到匹配行，工作区已回退时无法核实暂存内容（夹具：无 `-a` 仅文件级提示，加 `-a` 打出 `b.dat:1:api_key = …`）。
- `docs/quickstart.md` `-G` 历史扫描加 `--text`：不带它 `-G` 默认跳过二进制补丁，二进制里的值被换掉（`-S` 计数不变）就漏了（夹具：二进制文件里占位值换成真实密钥，无 `--text` 的 `-G` 0 条命中，加 `--text` 两条都选中）；`--text` 输出可能带出二进制内容，输出保护沿用本条原有说明。
- 第七轮复核（内部一致性）：AGENTS.md 开头「会自动加载」改为「按安装位置加载」（全局导入或项目根，条件见 quickstart 第 1 步）；§6/§13 的 `git diff --cached` 检查补输出保护（命中密钥就是明文，按第 7 节在不记录输出的终端跑或先脱敏）；§11/§13 多路评审里的 Orca 改为「有 Orca 时」的执行方式、不再写成必选；§14 go/no-go 与 §30 常见坑的发布门槛由 P0/P1 对齐到 P0~P2（与 §15 生产门槛一致），§13「中断不算清零」与 §15 测试阶段门槛的 P0/P1 表述也统一为 P0~P2；§25 `orca automations` 限定为跨轮次/定时/事件触发，当前会话里等终端退出/空闲用 `orca terminal wait`；README NOTE 合并两段，把 201 行压回 200 行内。
- 第七轮复核（命令与外部事实）：§28 `--mcp-config` 只读文件顶层的 `mcpServers`；§6/§22 查端口示例加 `-z`：macOS `nc -G <秒数> -z`、Linux 按实现 `nc -w <秒数> -z`，并注明 `-G`/`-w` 只限建连或空闲、连上后无 `-z` 仍可能等 I/O（夹具：接受连接但不说话的服务下，无 `-z` 卡到外层超时，`-z` 0.07 秒返回）；`claude mcp add` 默认 local 作用域的服务在 `~/.claude.json` 项目条目下，改用只含所需服务的专用配置文件；§27 keenable 不带 `--every`/`--cron` 不会按计划重复跑（`--once` 只能约一次）；quickstart 输出说明区分 `git log` 打印补丁与 `git grep`/`rg` 打印匹配行；examples 的 Redis 误伤条件改为「参数以 `FLUSHALL` 开头」，并补 `docker system prune*`、aws 整族规则比 §8 点名的选项更宽的说明；`[Unreleased]` 的 PR 行补 #56，§25 worker 重试条目拆分同机钉工作区与跨机选目标机工作区，并注明跨机从目标机工作区现有状态开始（原机器未提交改动不跟过去、目标机已有改动原样参与），重试前在目标机把工作区准备干净（在要用的提交上、无无关未提交改动；换到没人在用的工作区或新建），原任务依赖的未提交内容先自行转移；对已有目标工作区没有切提交参数（新建可用 `--base-branch`），任务里写 commit 不会自动检出。
- 体积口径随正文增长更新：AGENTS.md 开头「九万多字节」改为「十万字节左右」（现为十万字节出头 / 1055 行）；README 项目级警告「整份约 95 KB」改为「整份约 100 KB」（Codex 项目级默认 32 KiB 预算不变）。
- `docs/quickstart.md` Codex override 判空口径精确化：`AGENTS.override.md` 去掉空白后仍有内容才生效，空文件、只有空格或换行都回退到 `AGENTS.md`（0.173.0 源码 `contents.trim()` 判空）。
- 第八轮复核：quickstart 两条历史密钥扫描改为原样与 `--no-textconv` 各跑一遍（配置 textconv 时原样搜转换后的内容、可能报 `unable to read files to diff` 按未完成处理，`--no-textconv` 搜原始二进制内容；夹具验证 gzip 里的密钥只有原样能搜到、原始内容只有关掉过滤器能搜到，两种互补）；quickstart 第 0 步注明补核心测试要额外算时间（整页不再保证 30 分钟）；AGENTS.md override 口径与 quickstart 统一为「去掉空白后仍有内容」；§15 的 `P0-P2` 统一为 `P0~P2`；§26/§27 的 JS 重页面指针去环（§27 用本节 `firecrawl scrape`）；§17 徽章改为「这类信息，4 到 6 个就够」；§30 的 `P0-P3` 统一为 `P0~P3`；README 的 dsh 软链限定为 Codex（dsh 按 profile 配置）、门禁表述对齐 §6；§24 端口映射改为显式 `127.0.0.1` 绑定的要求（未指定主机 IP 的 `-p 8080:80` 会发布到所有地址；Docker Engine 28.0.0 之前绑 localhost 的端口仍可能被同二层网段访问，旧版加防火墙或升级）；quickstart 第 2 步要求核心路径缺测试的项目先补测试再接进 CI；quickstart 第 0 步注明核心测试在第 2 步 CI 闸补。

## [v1.2.11] - 2026-12-09

> PR：[#53](https://github.com/MisonL/ai-agent-playbook/pull/53)

### Fixed
- 第 8 节 dry-run 的 `docker compose config --quiet` 原写「只做校验、不输出」会让人以为输出可直接记录：改为「只压 stdout、不压 stderr，校验错误仍可能带出插值后的值；不带 `--quiet` 还会在 stdout 展开 `.env` 和凭据明文」，输出按 kubectl prune 同样的规则处理；同句「§16 要求记录输出」引用改正——记录命令输出在第 8 节「代理和沙箱」，§16 管的是日志脱敏。
- `docs/quickstart.md` 工作区密钥扫描漏 `token`：历史扫描按 `api_key`/`secret`/`token`/`sk-` 四个词跑，`rg` 工作区扫描只有前两者和 `sk-`；含 `NPM_TOKEN=` 的文件用原命令 rc=1、0 命中，补 `-e 'token'`。
- 第 26 节 ego-browser 回退成环：§26 开头说 Orca 里嵌入式浏览器优先、`ego-browser` 是它不可用时的替代，同节运行时检查又写 `ego-browser` 失败「直接改用 Orca 嵌入式浏览器」，可能绕回一个同样不可用的替代；改为先确认嵌入式这次可用再改用，两者都不可用就说明失败并按运行环境排查。
- 第 25 节 bot 转发的 `--type` 说明按 Orca 1.4.299 `--help` 修正：同机 `--to bot:<name>` 必须显式给 `--type`（缺省直接报错），带 `--on`/`--on-client` 的远端才默认发 status。
- 文件开头「八万多字节」改为「九万多字节」（现为 94,855 字节）；同处删去「官方文档写的是整条链合计，与实测不符」的错误判断：`rust-v0.173.0` 源码 `codex-rs/core/src/agents_md.rs` 对各层文件依次扣减同一预算、超限截断到剩余字节，与官方「整条链合计」一致；保留单文件边界 32,768 完整、32,769 截断的实测。
- `docs/quickstart.md` 把第 8 节「那张表」改为「那份默认拒绝清单」（第 8 节实际是分组列表，不是表格）。
- `docs/quickstart.md` 密钥扫描的「命中会打印含密钥的补丁」只说对了 git：`rg` 打印的是含密钥的整行（夹具 `./a.txt:NPM_TOKEN=fixture-abc123`）；改为分别写明，两种输出都需脱敏。同句通过标准「都搜不到才算过」与新加的 `token` 模式冲突（普通 `token` 变量也会命中，且与末尾「命中再人工判断」矛盾），改为「搜不到、或命中项逐一核实确认都不是真密钥，才算过」。
- 勘误：v1.2.4 条目「第 14 节的字节边界」实为文件开头「怎么用这份文档」（`AGENTS.md:14`，不是第 14 节）；v1.2.0 条目「第 17 节恰恰禁止为文档搭门禁守卫脚本」实为第 6 节（`AGENTS.md:139`）。已发布的 tag 不移动，在此更正。

## [v1.2.10] - 2026-12-09

> PR：[#51](https://github.com/MisonL/ai-agent-playbook/pull/51)

### Fixed
- 第 8 节 dry-run 清单与第 24 节的 `docker compose config` 会展开 `.env` 和环境变量，带凭据的值以明文进输出（夹具实测：`API_KEY: fixture-secret-9f2c`，Docker Compose v5.8.1）——§8 改为「只做校验用 `docker compose config --quiet`」，§24 改为 `docker compose config --quiet`；`--quiet` 只压 stdout，校验错误仍可能把插值后的值写进 stderr（夹具：`mem_limit: ${PW}` 报 `invalid size: 'fixture-secret-9f2c'`），两处都注明任何输出按 kubectl prune 同样的规则处理（不记录的终端或先脱敏）。
- 第 21 节验证清单里的 `pip config list`、`go env GOPROXY` 会原样回显配置值：源 URL 里嵌入凭据时明文进输出（夹具实测 `https://user:fixture-secret-…@…` 完整打印）——补一句「别贴进日志/transcript，先脱敏再记录」。
- 第 20 节遗留项清理命令缺必填参数：`orca worktree rm`、`orca orchestration worker-stop`/`worker-release` 裸跑分别报 `Missing required --worktree` / `Missing required --dispatch`（Orca 1.4.296 实测），补上 `--worktree <selector>` 与 `--dispatch <dispatch_id>`；`orca terminal close` 裸用在用户终端可用，不改。
- 第 24 节 `docker logs --tail` 缺参数：裸跑报 `flag needs an argument: --tail`（Docker 29.10.1 实测），改为 `docker logs --tail <行数> <容器>`。
- `README.md:52` 与 `docs/quickstart.md:44` 把「不搭文档门禁/守卫」的出处指到第 17 节：该规则实际在正文第 6 节「怎么算做完了」（`AGENTS.md:139`「别为文档单独搭门禁/守卫脚本」）。两处引用改指第 6 节。
- `docs/quickstart.md` 与 `README.md` 的 Claude Code 用户级加载说明只提了 `~/.claude/CLAUDE.md`：用户级还会加载 `~/.claude/rules/` 下的规则文件（官方 memory 文档「User-level rules」：personal rules in `~/.claude/rules/` apply to every project；同页把 `~/.claude/CLAUDE.md` 与 `~/.claude/rules/` 并称 user-scope memory files），两处改为写清这两个来源，并按目录表述（不写死 `*.md` 通配）；导入写进 `~/.claude/rules/` 下不带 `paths` 的 `.md` 规则文件同样生效，两处注明 `CLAUDE.md` 是推荐写法；并补 Cowork 桌面会话会跳过解析到会话工作目录外的导入（`~/.agents/` 通常在其外）。`.agents/` 不会自动读、必须显式 `@` 导入的结论不变。

## [v1.2.9] - 2026-12-08

> PR：[#46](https://github.com/MisonL/ai-agent-playbook/pull/46)

### Fixed
- 第 19 节与 §30 表格的进程状态写法是 BSD 口径：`ps` 里不可中断等待 Linux 是 **D**、macOS 才是 **U**（两台真机 man ps 核对：Linux 侧 D 的描述是「usually IO」，完整字母表另有 T/t/W/Z/X 等，没有 U；macOS 15 用 U）。改成「R/S/D/U/Z」并分别注明；D 补充「可能不是 I/O，先查等待点（Linux 看 `/proc/<pid>/wchan`，macOS 没有 `/proc`、用 `sample`）；TASK_KILLABLE 例外可被 SIGKILL（内核 sched.h）」，Linux 读者不会再去找不到的 U 状态。
- 第 22 节「在 7.3+ 开 `$PSNativeCommandUseErrorActionPreference = $true`」不完整：单独开它、`$ErrorActionPreference` 仍为默认 Continue 时，原生命令失败只记一条错误、**不会 throw**（try/catch 抓不到），要同时设 `$ErrorActionPreference = 'Stop'`；且该偏好在 7.3 是实验特性（特性名 `PSNativeCommandErrorActionPreference`，与变量名不同），须先 `Enable-ExperimentalFeature PSNativeCommandErrorActionPreference` 并重开会话（7.4 起转正；官方 7.3 what's-new 原文），版本前提改为 7.4+。Windows 10 真机实测（pwsh 7.5.4）+ 官方 7.3/7.4 文档。
- 第 22 节补 robocopy 一类例外：原生命令并非一律以非零码表示失败——robocopy 返回 1 表示已成功复制文件（真机实测：有复制 1、无变化 0）。照原文全局开 `$PSNativeCommandUseErrorActionPreference` + `$ErrorActionPreference='Stop'` 会让成功路径抛终止性错误；这类命令按自身退出码规则判断，必要时局部把该偏好设回 `$false`。
- 第 22 节的 CRLF 报错只引了老措辞：`bad interpreter: /bin/bash^M` 是 macOS zsh 5.9 的表现；bash 5.2 一度报 `cannot execute: required file not found`（Ubuntu 24.04 的 5.2.21 实测），bash 5.3 起又恢复 `bad interpreter`（bash CHANGES 5.3-alpha）。两种都列出，并注明 `dos2unix` 可能要另装（Ubuntu 24.04 默认没有；apt 装好后 `dos2unix` 转换即修复，实测后已卸载清场）。
- 第 21 节补一个验证陷阱：卸载或替换命令后，bash 的 `command -v`/`type` 会命中哈希缓存，对已删命令照样打印旧路径（Ubuntu 24.04 实测：`command -v` 仍出旧路径、`type` 显示 hashed，`hash -r` 后才消失）；要先 `hash -r` 或开新 shell 再验。
- 第 8 节「默认拒绝的命令」有三个名字敲不出来：`django flush`、`redis FLUSHALL`、`mongo dropDatabase` 改成可直接照抄的 `python manage.py flush`、`redis-cli FLUSHALL`、`mongosh --eval 'db.dropDatabase()'`（裸写 `mongosh db.dropDatabase()` 在 bash/zsh 里是语法错，实测；`--eval` 见 MongoDB 官方 shell 选项文档）。按客户端真名核对（Redis 7.4.12 的 `redis-cli COMMAND INFO flushall` 实测返回该命令、Django 官方管理命令 `flush`），并与 `examples/claude-code-deny.json` 已有拦截项对齐——正文写 `redis` 时，照抄出来的 deny 清单拦不到真正的 `redis-cli FLUSHALL`；`Bash(mongosh *dropDatabase*)` 按官方通配语义（`*` 可出现在规则任意位置、代表任意文本）能覆盖 `--eval` 形式。examples 同时补 `Bash(redis-cli -* FLUSHALL*)`：`redis-cli -h host FLUSHALL` 实测是合法调用（选项在子命令前）且能绕过只匹配 `redis-cli FLUSHALL` 的规则；规则收窄为「选项后跟 FLUSHALL」后，裸读 `redis-cli GET FLUSHALL` 不再误伤，只有「带选项且参数里出现 FLUSHALL」（读的键名、`SET` 的值等，如 `redis-cli -h host GET FLUSHALL`、`redis-cli -h host SET status FLUSHALL`）仍会命中——文本匹配分不出子命令和参数，这类残余误伤按绊线代价接受并写进 examples/README 的误伤段——`redis-cli -h host FLUSHALL` 那条则从「挡不住」移入已覆盖，同类写法仍标为绊线。
- 第 25 节两条 Orca 命令缺必填参数、第 23 节一条写法不完整，照抄会直接报错：`orca orchestration send` 的 `--subject` 在 Usage 里是必填（`send --to dispatch:<id>`、`send --to bot:<name>` 裸跑都报 `Missing required --subject`，本机 1.4.293 实测），两处都补 `--subject`，转交 bot 另给 `--body` 与显式 `--type`（后按源码收紧为 `--type handoff`/`--type question`，见下文）；`worker-start` 补全 `orca orchestration` 前缀并说明 `--on`（占位符最终为 `<saved-environment>`，见下文；裸跑报 `Missing --task or --spec`，1.4.293 实测），不再让读者把它当成完整命令。
- 同轮补审核出同类缺口并修（4 条）：§25 `worker-read` 补必填 `--dispatch <dispatch_id>`（裸跑报 `Missing required --dispatch`）；§25 `worker-start` 动作句补最小参数 `--spec '…' --agent <agent>`，新建独立工作区加 `--worktree new-child --repo id:<repo-id>`（裸跑报 `Missing --task or --spec`）；§23 `rsync --dry-run` 补成 `rsync -av --dry-run -- <源> <目标>`（裸跑只回 usage，补全后本机实测能列出待传清单）；§25 `bot reply` 标明载荷 `--text`/`--file`/`--note`（裸跑报「Give --text, --file, --card-file or --react」）。均为本机 Orca 1.4.293 / rsync 实测。
- 第 25 节 `bot reply` 的载荷说明按 Orca 源码（v1.4.293 `src/cli/specs/bot.ts`）补平台差异：PR 上每条 `--note` 作为行内评审发出、`--text` 是评审正文，且**最终消息不再发出**——结论必须写进同一次调用的 `--text`，只留在最终消息里会到不了 PR；`--file` 只在唤醒你的 Slack 线程可用（GitHub/Linear 不收附件，给链接）。
- 第 23/25 节两处占位符按 CLI 契约收紧：`worker-start --on` 的占位符改为 `<saved-environment>`（`--help` Usage 与 Notes：值是 saved environment selector，取值来自 `orca environment list`，不是 host/server 名）；`--type` 的两种取值分开写成 `--type question` 或 `--type handoff`，不再给 `question|handoff`——裸 `|` 在 shell 里是管道，整行照抄会被拆成两条命令。
- 第 25 节两处按 Orca 1.4.293 源码/指南修正：`worker-start` 的 `--repo` 必须是精确仓库选择器（`id:`/`name:`/`path:`，源码 `src/cli/specs/orchestration-worker-specs.ts`：「Use exact --repo on the selected server; project/host convenience routing remains on worktree create」），同项目就地起可省；转交 bot 时 `--type` 不能省——不带默认发 `status`，对方不会被唤醒（`skill-guides/orca-cli.md`：「Without --type the mail is status, an update that needs no answer」），`--type handoff` 为默认写法、要答案用 `--type question`。
- 第 23/25 节两处引用补到可照抄：隧道写明 `ssh -L <本地端口>:<主机>:<主机端口> <用户@目标机>` / `ssh -R <远程端口>:<主机>:<主机端口> <用户@目标机>`（`ssh -L` 裸跑报 option requires an argument）；插件调试补全为 `orca plugin dev load <目录>`/`reload`，恢复时先 `orca plugin dev unload <目录>` 再 `orca plugin dev load <生产目录>`（1.4.293 实测：`load` 缺 dir、`unload` 缺 target 均报错；`unload` 接受目录或 plugin key，源码示例 `orca plugin dev unload ./notes-editor`）。
- 第 25 节中断恢复与第 23 节远端放置补准：已停的 worker 直接拿原 spec 重开是一个**新任务**，原任务不结算、依赖会卡住——应确认退出且失败原因已变化后，用 `orca orchestration worker-start --task <task_id> --retry-of <dispatch_id> --worktree <placement> --agent <agent>` 重试原任务（`recovery-and-cleanup.md` 原文：Placement is not inherited——远端重试加 `--on <saved-environment>`、本地重试加 `--environment local`、新建工作区再加对的 `--repo`），原因不变（如主机不可达）就报告别重试（`skill-guides/orchestration/references/recovery-and-cleanup.md`）；`--on` 远端放置不能留在默认 `current`（源码 Notes：Remote current is invalid），要给已有远端工作区或 `--worktree new-child --repo id:<远端仓库-id>`。
- 第 8 节 dry-run 清单把 `kubectl diff` 与删除预览混在一起：`kubectl diff` 比的是 apply/update 会改成什么，不是删除预览（examples/README 已有同一说明）——改为「apply/update 前用 `kubectl diff`，删除预览用 `kubectl delete --dry-run=server`」。（旧写法 `kubectl diff --dry-run=server` 实测 rc=2 `unknown flag: --dry-run`；`kubectl delete --help` 有 `--dry-run`。）另按 Kubernetes 语义补两点：`apply --prune` 时 `kubectl diff` 要带同样的 prune 选项（`--prune`、`--prune-allowlist`、selector；`kubectl diff --help` 均有），否则被 prune 的资源不在 diff 里；`kubectl delete --dry-run=server` 只预览删除请求、不模拟级联回收，依赖对象（如 Deployment 的 ReplicaSet/Pod）要单独确认。（`--applyset` 在 kubectl v1.36.1 的 `apply`/`diff` 均为 `unknown flag`，实测含 `KUBECTL_APPLYSET=1`；不写该限制。）另补安全边界：`kubectl diff --prune` 把 pruned 对象直接打印（源码 `diff.go` 的 Secret 脱敏只在 `Differ.Diff` 路径），将被删的 Secret 会以原文出现在输出里——这类预览要在不记录输出的终端里由人跑，或先脱敏再进日志/transcript（§16 要求记录输出，事后别贴不够）。另：源码对列举 prune 资源失败只打 `pruning failed and could not be evaluated` 警告后继续返回 diff，看到警告要停下、取得完整预览前别 apply（diff 成功退出码不代表预览完整）；prune 删除同样会级联删掉依赖对象（ReplicaSet/Pod 等），预览不含这些，apply 前先单独确认。
- `docs/quickstart.md` 的密钥历史扫描漏 merge 提交：`git log --all -p -i -S'api_key'` 默认不看 merge 的 diff——隔离夹具里「密钥只在 merge 解决时加入」时该命令输出 0 行，加 `--diff-merges=separate` 才找到；命令与说明已补该参数。另补 `-G` 变更行扫描：`-S` 只对出现次数变化敏感，占位值被换成真实密钥时看不到（夹具：同一历史 `-S` 命中 1 个提交、`-G` 命中 2 个）；两种扫法都注明只是初筛、不保证扫全；命中会打印含密钥的补丁——在不记录输出的终端跑，或先脱敏再进日志/transcript。
- 第 6 节「`curl --connect-timeout`、`--max-time` 两边都能用」在 Windows PowerShell 5.1 不成立——5.1 的 `curl` 是 `Invoke-WebRequest` 别名、会把这些当未知参数；补「Windows PowerShell 5.1 要写 `curl.exe`（见 §22）」，与 §22 的既有说明一致。
- README「全局使用」补 dsh 边界：「dsh 用软链」只保证文件在该路径，dsh 是否注入全文看 profile、可能只提示文件存在（与正文开头一致）。
- 第 11/13/18 节三处 `worker-start` 动作句补最小参数 `--spec '…' --agent <agent>`（与 §25 一致；裸跑报 `Missing --task or --spec`，1.4.293 实测），读者不再把它当无参命令照抄。

## [v1.2.8] - 2026-12-07

> PR：[#34](https://github.com/MisonL/ai-agent-playbook/pull/34)

### Changed
- README「推荐搭配」清单重核（原标注「截至 2026-12-03，本版未重核」）：全部外链返回 200、15 个 GitHub 仓库存在、skill 名与本机环境一致；时效标注改为 2026-12-07，并写明重核范围只到链接与 skill 名，模型 ID 和工具版本仍要自己核。

### Fixed
- 第 25 节说 `orca worktree` 能「切换」：该命令组的子命令是 list/show/activate/current/create/set/rm/ps，没有 switch（`worktree switch` 实测 Unknown command，1.4.291）。改为 `list`、`create`、`activate`、`rm` 等，并注明切终端标签是 `orca terminal switch`。同节其余命令逐条核过均存在（`terminal` read/wait/send、`agent` list/show/read/send/wait、`project list`、`automations trigger-options`、`worker-stop`/`worker-release`、`host list`、`environment list`；「`bot --help` 不列 `item`」的断言仍成立）。

## [v1.2.7] - 2026-12-07

> PR：[#30](https://github.com/MisonL/ai-agent-playbook/pull/30)

本轮全局标准评审（基线 `66fb66b`，CodeRabbit + 两路 Codex）的 4 条修复，另更正一处发布记录。

### Fixed
- `docs/quickstart.md` 的密钥扫描只看当前分支、区分大小写：`git log -p -S'api_key'` 漏掉其他分支和大小写变体（临时仓库实测：feature 分支的 `api_key` 与主干的 `API_KEY` 都要 `--all -i` 才扫得到）。补成 `git log --all -p -i -S'api_key' --oneline`。
- 第 25 节写了不存在的 `plugin dev approve` 子命令：`orca plugin dev` 只有 watch/load/reload/inspect/emit/hook/request/unload，批准是 `load`/`reload` 的 `--approve <fingerprint>`；改为 `load`/`reload`（包括 `--approve` 批准）。
- 第 27 节把 `firecrawl find-tools` 当成找人找公司的搜索：1.30.0 实测它的位置参数是 URL、只发现工具契约，不执行检索。改为 `firecrawl search`。
- 第 26 节和 §30 表格的运行时检查裸跑 `ego-browser nodejs`：非 TTY 下没有输出、还可能等 stdin（交互终端里是进 REPL）。改为 `ego-browser nodejs -e 'console.log(1)'`，能打印出 `1` 才算可用。
- v1.2.6 的 tag 说明与发布提交写「11 条修复」，与 PR #29、CHANGELOG 记录的 10 条不一致（tvly/firecrawl 两条子命令按一条计）；已发布的 tag 与提交不移动，以 CHANGELOG 为准。

## [v1.2.6] - 2026-12-06

> PR：[#29](https://github.com/MisonL/ai-agent-playbook/pull/29)

### Fixed
- 复评指出上一轮修复自身写错两处：`examples/README.md` 拿 `kubectl diff` 当删除预览的替代（它比的是应用清单的差异，不是删除预览）；第 6 节说 `tail`/`head`「永远是 0」也不对（参数写错会非 0）。都按实测改准。
- 第 27 节给了两个不存在的子命令：`tvly entity`/`tvly list` 在 tavily-cli 1.0.2 里没有，`firecrawl extract` 在 1.30.0 里也没有，读者照抄会直接报错。改成实际存在的子命令（`tvly search`、`firecrawl find-tools`、`firecrawl agent`），监控一栏去掉 tvly。
- 第 6 节「被测命令失败了它照样返回 0」过于绝对：`grep` 无匹配时返回 1，只有匹配到才会把上游失败盖成 0。按 `tail`/`head` 与 `grep` 分开写。
- `docs/quickstart.md` 的密钥扫描命令补 `-i -a -L`：原写法漏掉全大写、二进制文件和软链目录里的内容（临时夹具实测），并声明它只是初筛。
- `examples/README.md` 补一条反向误伤：`kubectl delete ... --dry-run=server`、`helm uninstall --dry-run`、`git clean --dry-run` 这些预览写法同样被规则拦截，给出替代做法。
- 正文开头「Claude Code、Codex、dsh 这些工具都读这一份」把 dsh 说满了：dsh 的 profile 默认不一定注入全文，只在会话里提示文件存在、由模型按需读取（本机 liangshen preset 明写 Instruction FILES are NOT injected）。改成按工具分别说明。
- `docs/quickstart.md` 的「第 8、9 节」只链到第 8 节，第 9 节「数据库和数据」到不了；拆成两个链接。
- `examples/README.md` 的两处说法按实测改准：删掉「settings.json 不认自定义顶层键、加 `_说明` 可能让整份配置无效」——2.1.335 实测加自定义键后 deny 照样生效，原说法站不住；「复合命令拆开、去掉包装」补上实测证据（`true && rm -rf X`、`timeout 10 rm -rf X` 均被拦）。
- `examples/claude-code-deny.json` 补齐第 8 节点名、但清单里没有的命令形态规则 10 条：`prisma db push --force-reset`（含 `npx`）、`drizzle-kit push --force`、`rails db:drop`（含 `bin/rails`）、`manage.py flush`（含 `python` 前缀与 `django-admin`）、`mongosh`/`mongo` 的 `dropDatabase`。此前 §8 列了它们，JSON 却没配，按 JSON 装的人以为都挡住了。
- 正文开头的「八万八千字节」改成「八万多字节」：正文已经涨到 89 KB，写死数字会一直过期。

## [v1.2.5] - 2026-12-06

> PR：[#20](https://github.com/MisonL/ai-agent-playbook/pull/20)

### Added
- 正文第 14 行的工具加载说明补一条 Codex 的坑：`$CODEX_HOME`（默认 `~/.codex`）里若有非空的 `AGENTS.override.md`，Codex 只读它、完全不读 `AGENTS.md`，本文件会静默失效；空文件则回退（codex-cli 0.173.0 实测）。

### Fixed
- `docs/quickstart.md` 的 Codex 安装说明（v1.2.4 复评后连修三处）：软链命令改为按 `${CODEX_HOME:-$HOME/.codex}` 取目录；目标已存在时写明两种实测结果——普通文件报 `File exists`（exit 1），目录则静默建出 `AGENTS.md/AGENTS.md` 废链接（exit 0）；补 `AGENTS.override.md` 非空时完全替代 `AGENTS.md`、空文件回退（codex-cli 0.173.0 实测，文案只覆盖全局目录）。
- `docs/quickstart.md` 的 Claude Code 项目级说明（复评后连修四处）：默认 `claude-md-or-agents-md` 下，同目录或上层有 `CLAUDE.md`、`.claude/CLAUDE.md`、`CLAUDE.local.md` 时只读 CLAUDE 文件，用户级 `~/.claude/CLAUDE.md` 与托管策略不计入；自读 `AGENTS.md` 建议 v2.1.281+（2.1.277–2.1.280 的 Bedrock 或关遥测会话可能仍不读）；两者都读可设 `claude-md-and-agents-md`，或让 `CLAUDE.md` 自己 `@AGENTS.md` 导入。
- `examples/README.md` 的绕过示例：换掉 `git clean -xdf`、`xargs -n1 rm -rf`、`docker compose -p x down -v` 三条已被 v1.2.4 新增规则命中的写法，措辞从「实测能绕过」改为「按官方匹配规则逐条核过」。

## [v1.2.4] - 2026-12-05

> PR：[#15](https://github.com/MisonL/ai-agent-playbook/pull/15)

第二轮多路评审（CodeRabbit + 两路 Codex）在 `9c3e970..e2d8b84` 上的结论。7 条成立，1 条经核不成立。

### Fixed

- **第 14 节的字节边界差了一位**。实测拿长度可控的文件探边界：**32,768 字节完整，32,769 才截断**。v1.2.3 写的 32,767 是错的，已改。
- **`docs/quickstart.md` 的密钥自查命令跑不了**。`rg -uu` 没给搜索模式，实跑 exit 2：`ripgrep requires at least one pattern`。改成能直接复制的两条命令。
- **`docs/quickstart.md` 的 Codex 软链缺前提**。`~/.codex` 目录不存在时 `ln -s` exit 1；源文件不存在时 `ln -s` 静默成功、生成悬空链接，Codex 什么也读不到。现在把「先把文件放到 `~/.agents/AGENTS.md`」提到表格之前作为共同前提，Codex 行补上 `mkdir -p ~/.codex` 和目标已存在的处理。
- **`docs/quickstart.md` 对 Claude Code 的说明说绝对了**。用户级只读 `~/.claude/CLAUDE.md`（官方明确「`.agents/` 目录下的文件不自动读」），但**项目级**会直接读仓库根的 `AGENTS.md`（v2.1.277+）。现在两种情形分开写。
- **示例配置补了 PowerShell**。`PowerShell(...)` 和 `Bash(...)` 是两套规则，原来 36 条全是 `Bash(...)`，第 8 节点名的 `Remove-Item -Recurse -Force` 完全没有覆盖。
- **示例配置补了几个实测能绕过的形态**：`git clean -xdf`、`git clean -fd`、`xargs -n1 rm -rf`。
- **`examples/README.md` 把「挡不住的四类」改成「绊线不是边界」**，逐条列出实测能绕过的写法（参数换位、换名字调用、脚本内部、SQL、PowerShell、前置参数），并说明别把「配上了」当「挡住了」。
- CHANGELOG v1.2.3 里那组 88,650 字节 / 43,148 字符是**实测当时的快照**，v1.2.3 定稿后文件已是 88,840 / 43,220。原文没标注，这里补上。

### 未采纳

- 一条 P2 说 `Bash(git push --force *)` 不匹配裸 `git push --force`。判据是 Python `fnmatchcase` 的模拟，不是 Claude Code 的实际匹配器；官方文档写明「尾部 `*` 前有空格时也匹配裸命令」。该报告自己也写了「实际匹配器未能核实」。不改。

## [v1.2.3] - 2026-12-05

> PR：[#14](https://github.com/MisonL/ai-agent-playbook/pull/14)

文件开头那段关于「注入多少」的说法是错的，实测后改写。

### Fixed

- 原文说 Codex「整条链合计受 `project_doc_max_bytes` 限制，装成全局或项目级都会被截断」。实测 codex-cli 0.173.0：全局 `~/.codex/AGENTS.md` **整份载入**（88,650 字节全进），只有**项目级**那串被截断，且精确截在 32,767 字节——这份 43,148 字符的正文放项目级只进得去 34.4%，第 31 节整段丢失。两者同时存在时也是全局完整、项目级截断。
- 官方文档把限制写成「整条链合计（combined size）」，与实测不符。正文现在按实测写，并标明版本号和「官方文档与实际行为不一致，别假设以后不变」。
- 顺带补上 Claude Code 侧的准确说法：`@` 导入不省上下文（导入的文件和引用它的文件一起进上下文），最多四层。

## [v1.2.2] - 2026-12-05

> PR：[#13](https://github.com/MisonL/ai-agent-playbook/pull/13)

发布后自查 `examples/claude-code-deny.json` 又发现三处，一并修掉。

### Fixed

- `Bash(git push * -f *)` 和 `Bash(git push * -f)` 缺位：`-f` 写在后面对（`git push origin main -f`）原来直接绕过。现在 `--force` 和 `-f` 的开头、中间、结尾三种位置都覆盖，`--force-with-lease` 仍然放行。
- `Bash(rsync --delete*)` 缺位：`--delete` 作为第一个参数时（`rsync --delete -a src dst`）原来不命中。
- `Bash(docker compose * down -v*)` 缺位：`-p` 这类 flag 放在子命令前面时（`docker compose -p x down -v`）原来不命中。
- `claude-code-deny.json` 去掉自定义顶层键 `_说明`，改成纯 `{"permissions": {...}}`。`settings.json` 不认自定义键，整份复制过去可能被判为无效配置。说明搬到新增的 `examples/README.md`，写清匹配语义、挡不住的四类情况、以及加规则前要问的三件事。

## [v1.2.1] - 2026-12-05

> PR：[#12](https://github.com/MisonL/ai-agent-playbook/pull/12)

按项目标准跑的多路评审（CodeRabbit + 两路 Codex）修掉的问题。都在 v1.2.0 新增的内容里，是修正不是新增。

### Fixed

- 第 23 节：`ssh -T git@github.com` 成功时**退出码是 1**，回显还带「does not provide shell access」。原来只写「应该回…」，会让人拿 `$?` 判成失败。现在写明。
- 第 23 节：`core.sshCommand` 和 `GIT_SSH_COMMAND` 两处 `ssh -i` 示例补上 `-o IdentitiesOnly=yes`。只给 `-i` 时 ssh-agent 里已有的其他身份仍会被尝试，多账号会选错。
- 第 28 节：「核不实就直说引用不存在」把三件事混成一件。现在分开：核到了但不符、本地核不到（浅克隆/没拉分支）、确认不存在，核不到只能说「未能核实」。
- 文件开头：「这份文件是整份注入的」写错了。Codex 读的是一条指令链，全局 `~/.codex/AGENTS.md` 加各级项目 `AGENTS.md`，**整条链合计**受 `project_doc_max_bytes` 限制（默认 32 KiB），超出部分到不了模型——这份八万八千字节的正文自己就超了，装成全局或项目级都会被截断。现在按工具分开写：Claude Code 的 `@` 导入是整份，Codex 需要抬高上限或按部分拆。
- `docs/quickstart.md`：「自测 → 提 PR → 评审」与第 13 节「提 PR 前 P0~P2 清零」冲突，改成评审在前、PR 后复审。
- `docs/quickstart.md`：密钥自查只写 `git log -p`，那只覆盖已提交历史。补上扫当前工作区。
- `docs/quickstart.md`：让读者写 `@~/.agents/AGENTS.md`，却没说先把文件放过去；Codex 的全局文件也写错了位置——是 `~/.codex/AGENTS.md`，不是 `~/.agents/`。两处都补上。
- `docs/quickstart.md`：CI 三道闸写成无条件，与正文「按风险加」冲突，纯文档项目也没有 typecheck。改成「项目里有哪几样就设哪几样」。
- `examples/claude-code-deny.json`：`git push --force` 原来只写 `Bash(git push --force:*)`，`--force` 放在 remote 后面的写法直接绕过。现在按开头、中间、结尾三种位置分别覆盖，并用带空格的写法避开 `--force-with-lease`（第 13 节允许）。
- `examples/claude-code-deny.json`：把 `dd`、`chown -R`、`chmod -R 777`、`find -delete` 等列进「写不成前缀」是错的——`*` 匹配任意文本（含空格），这些都能配。改成真实可配，并把真正的空白（SQL 语句、绝对路径调用、脚本内部）写清楚。

## [v1.2.0] - 2026-12-05

> 由 [#8](https://github.com/MisonL/ai-agent-playbook/pull/8)、[#9](https://github.com/MisonL/ai-agent-playbook/pull/9)、[#10](https://github.com/MisonL/ai-agent-playbook/pull/10) 合并重写而成，最终提交 [9c3e970](https://github.com/MisonL/ai-agent-playbook/commit/9c3e970)。同批的 #11（删除推广）在版本收敛时撤销，未进入本版。

把三路独立评审的问题一次清零，并把手册从「只有正文」补成能直接上手的东西。**MINOR**：正文新增五类原来没有的约束，另加两个配套文件；采用本手册的人，agent 行为会跟着变。

### Added

- 第 6 节：验证命令别直接接 `| tail`、`| head`、`| grep` 看退出码——那是管道**末端**命令的退出码，被测命令失败了照样返回 0。要么 `set -o pipefail`，要么先把输出写日志再单独取 `$?`；PowerShell 看 `$LASTEXITCODE`。
- 第 13 节：别用 `git config user.name`/`user.email` 临时换身份。linked worktree 里它写的是**共享**的 `.git/config`，一次「临时」改动会污染之后每一个提交；`--worktree` 又要求先开 `extensions.worktreeConfig`，没开就静默写回共享配置。改用 `GIT_AUTHOR_*`/`GIT_COMMITTER_*` 或 `git -c ... <命令>`；脚本非写配置不可，就跑前跑后各读一次生效身份对比，变了报错退出。
- 第 13 节：同一个文件混着两个主题时，`git add <文件>` 会把两件事一起带进这次提交。首选 `git add -p` 挑块，其次把无关那块挪到临时副本，最后才在提交信息里点名——点名是最后手段，不是首选。
- 第 28 节：子代理和 worker 报告里的「文件:行号」、引号原文、哈希、「共 N 条」这类可核查引用**默认当未验证**，采信或转述前自己 grep/read 一遍；核不实就直说「引用不存在」，别降级保留。同时给写 brief 的人一条：只写当前状态和判据，别写自己的定性或历史争议，那些会被回声成被审对象的结论。
- 文件开头「怎么用这份文档」：说明这份文件是整份注入的，要省上下文就按部分拆——第一、二部分（总则、安全与数据）常开当基线，第五、六部分（工具与环境、运行与收尾）按平台用 import 选装；并写明别把安全那部分拆掉，也别拆得更碎。
- `docs/quickstart.md`：30 分钟落地清单。四条保命线（版本控制 / 密钥 / 备份 / 日志）→ 装进工具 → 三道闸（默认拒绝、CI 必须过、评审分级）→ 拿一个真改动走一遍，走不通就往回砍。不写 31 节摘要、不教多代理编排、不配门禁脚本。
- `examples/claude-code-deny.json`：把第 8 节「默认拒绝的命令」变成 Claude Code 的 `permissions.deny` 起点。文件里明写了哪些条目（`find -delete`、`DROP`/`TRUNCATE`、无 `WHERE` 的 `DELETE`/`UPDATE` 等）写不成命令前缀、配不进去，只能靠人工确认资源名那一层——不然这份样例会被当成完整防线。
- 第 23 节补「Git 走 SSH 的认证」：SSH 与 HTTPS 二选一、22 端口不通时走 443（`ssh.github.com`）、多账号的 Host 别名与 `core.sshCommand`、macOS 的 Keychain、`ssh -vT` 排错、内网走跳板机用 `ProxyJump`。此前这一节只讲 SSH 本身（别名、密钥、免登、隧道），没有一句讲 git 怎么用它认证。第 13 节的平台命令补了一句指针。

### Changed

- 第 8 节「代理和沙箱」补一句受众说明：那一段是写给搭沙箱、批权限的人（运维、平台）的部署约束，不是 agent 读到自己该执行的动作。此前它待在 agent 每次都会读的全局指令里，agent 会当成对自己的约束，实际管不到它。
- 第 17 节「首屏只放四样」原来要求一张真实截图或 GIF，对纯文档和库项目不成立。现在写明：没有界面的项目用示意图或一段真实输出代替，别为了凑格式编一张假的界面图。
- 第 17 节「快速开始必须能复制粘贴」同理补一句：没有「运行」这一步的项目，写「一条命令 + 它会输出什么」，别编不存在的运行步骤。
- README 的目录收进 `<details>`，首屏只留标题、一句话、徽章和图，对齐正文第 17 节「首屏只放四样，别一上来堆目录」。
- README「为什么有这份东西」把「写成可执行的规则」改成「写成能直接照做的动作和检查点」，并写明手册故意不配套脚本。原说法容易被读成承诺了工具，而第 17 节恰恰禁止为文档搭门禁守卫脚本。
- README「全局使用」补上 Claude Code 的写法：在 `~/.claude/CLAUDE.md` 里写一行 `@~/.agents/AGENTS.md`。Claude Code 默认只读 `CLAUDE.md`，光把文件放到 `~/.agents/` 不会生效；原来只写「让 Claude Code 引用」，公开读者照做会失效。
- README 首屏 NOTE 加一行「第一步」直指落地清单。「给谁」在 NOTE 里，「怎么开始」却在一屏之外，10 秒测试过不了。
- README「适合谁」把 tech lead 那条改准：当素材和起点用，不是现成的治理流程；角色、例外流程、复核节奏、审计证据都要自己补。
- README「设计参考」原来与正文第 12 节几乎逐字重复，改成一句指针。
- README「参与」定下版本号写法：从 `v1.1.1` 起一律三段式，更早的 `v1.0`、`v1.1` 两段式 tag 不移动、也不当后来的范例。此前本仓库没写清自己用哪种，而第 14 节要求「仓库自己定用哪种，并写进 changelog」。
- Status 徽章从指向 `AGENTS.md` 改成指向 `CHANGELOG.md`——它显示的是版本号，该跳到版本历史。
- Social preview 图加上了仓库地址，并补全 `https://` 前缀：这张图会离开仓库出现在链接预览、转发和聊天截图里，原来没有任何回去的路径。页脚改成两端对齐，左边 `31 节 · MIT` 用浅灰做次信息，右边 `https://github.com/MisonL/ai-agent-playbook` 用深一档的墨色做主动作；珊瑚色仍只留左上那道短线。模板 `assets/social-preview.html` 同步加了页脚注释。

## [v1.1.3] - 2026-12-04

> PR：[#7](https://github.com/MisonL/ai-agent-playbook/pull/7)

### Fixed

- README 推广块把「缓存命中率 99.97%+」标成了「服务商自述、作者未实测」，这是错的。该数字来自作者自己账号的用量记录，不是服务商宣传口径。现在改成实测表述，并附上 StraitAPI 用量面板截图（`assets/straitapi-usage-cache.jpg`）：2026-12-03 的 `deepseek-v4.1-flash` 请求，逐次缓存命中率在 99%–100%。v1.1 条目里那句错误标注保留原样作为历史记录，不移动已发布的 tag。

## [v1.1.2] - 2026-12-04

> PR：[#6](https://github.com/MisonL/ai-agent-playbook/pull/6)

按三路独立评审（两路 Claude Code 只读、一路 Codex）的结论修正，以口径对齐为主。**不是纯措辞调整**：第 14、27、29 节各补了一条原来没有的判断标准，第 8 节收紧了一处，第 26 节改了标题。

### Fixed

- **评审门槛在五个地方各有说法**。第 13 节允许小项目只做单路评审加核心自测，但同一节的下一段就无条件写「至少两路独立视角」、再往后又无条件写「提 PR 前 P0~P2 必须清零」；第 11 节设计稿评审无条件要两路；第 12、18、30 节各写各的。现在定一个口径贯穿全文：**分级和 P0~P2 清零对所有项目一样，按风险变的只是路数**——小项目单路 + 核心自测，多人协作、对外发布、高风险改动要多路。第 11、12、13、18、30 节同步。
- **第 25、26、27 节的工具默认值互相打架**。第 25 节说在 Orca 里优先用 Orca 嵌入式浏览器，第 26 节说浏览器默认 `ego-browser` 且「别另起一个浏览器」，第 30 节表格也写 `ego-browser`；第 26 节把「抓取、需要登录态的站点」划给 `ego-browser`，第 27 节又划给 `firecrawl`。agent 读到哪节就听哪节。现在第 26 节标题改为「浏览器怎么选」，开头写明优先级（Orca 内用嵌入式浏览器，其他环境默认 `ego-browser`），抓取按任务形状分（单页走浏览器，批量、爬站、结构化抽取走 `firecrawl`），节内其余段落限定为「用 `ego-browser` 时」。第 27、30 节同步。本轮复审又发现本节开头「需要登录态的交互」没有带单页/批量的限定，与第 27 节「需要登录的批量抓取用 `firecrawl interact`」仍会读岔，已收窄为「单页的登录态操作」。
- **第 8 节门禁有参数与命令的歧义**。「执行前的硬检查」在 agent 模式下禁用 `--force`、`--yes`、`--auto-approve` 一类参数；「代理和沙箱」又说默认拒绝的命令经人确认资源名后放行，却没说人确认之后那些参数能不能用。现在写明：人确认的是这条命令和它的目标资源，被禁参数不在放行范围内，**agent 模式下没有例外**，真需要时由人自己执行。
- **第 29 节的 `umount` 没有确认步骤**。同一份文档在第 8 节要求破坏性操作先打印环境、目标和影响行数/文件数再由人确认，轮到 `umount`/`umount -l` 却没有。现在改为按第 8 节的硬检查走：打印这个挂载属于当前哪个沙箱或命名空间、有哪些进程或服务依赖它、卸掉之后怎么装回去，确认无误再跑；共享主机上先拿授权；检查出依赖时先停依赖，`umount -l` 不是绕过这项检查的手段。
- **第 19 节的并发示例会反向拉满机器**。原文举例「限制并发（`go build -p`、`make -j`、`cargo -j`）」，但 `make -j` 不带 N 是无限并发。现在改成按核数和内存取 N 并给例子，明确「别用裸 `make -j`」。
- **第 27 节的联网搜索没有回退路径**。第 26 节写了「环境里确实没有 ego-browser，才用项目已有方案」，第 27 节反而明令「不要回退到自带 `WebSearch`」。现在补上回退，但要求先用 `command -v` 确认确实没装——装了但失败、限流、没 key 都不算「没有」，那种情况继续换 CLI 或直接报错。
- CHANGELOG 的 v1.1.1 条目有两处引号内容是转述而非正文原文，且把 `[Unreleased]` 段的待办说成了「v1.1 条目里」。已发布的 tag 不移动，在此更正：原文分别是「本条在 tag 打好后即失效」和「版本号在所有地方保持一致：`package.json`、lockfile、tag、changelog、文档。」，待办当时在 `[Unreleased]` 段。

### Added

- 第 14 节补上 `PATCH` 为 0 时的写法：可以写成 `vMAJOR.MINOR`（`v1.1` 等同 `v1.1.0`），但同一仓库里要么一直省略、要么一直不省略。此前本节只给三段式，而本仓库的 `v1.0`/`v1.1` 是两段式，属于自己没按自己写的来。
- 第 11 节补上「单路」的定义：一个独立 subagent 或 worker 出报告，作者按「看什么」自己再过一遍；不是作者一个人闷头看完就算。此前只说「单路即可」，没说什么算单路。

### Changed

- README 的说明块补一行「给谁看」，把首屏缺的那一问补上。


## [v1.1.1] - 2026-12-04

> PR：[#4](https://github.com/MisonL/ai-agent-playbook/pull/4)

### Fixed

- 删掉 v1.1 条目里「打完 tag 即失效」的过期待办（tag 已打好），`[Unreleased]` 归空。这次清理原先只有一个 commit、没有版本归属，与正文第 14 节「版本号与 tag、changelog 一致」不符；本 patch 版本把它收进来。

## [v1.1] - 2026-12-04

> PR：[#2](https://github.com/MisonL/ai-agent-playbook/pull/2)

按独立评审结论，修掉「手册自己没遵守自己写的规则」的几处，并补了两条 agent 相关约束（应用安全、代理和沙箱各一条）。

### Added

- 本版本发布打好两个 annotated tag：`v1.0` → `4560a94`（补齐此前 README 对 v1.0 的声称）、`v1.1` → `c95dc66`（本版本的合并 commit）。此前仓库声称 v1.0，却没有 tag 也没有 changelog，版本号、tag 与 changelog 三处对不上——正文第 14 节自己要求这三处一致。
- 正文第 7 节「应用安全」补一条：agent 自己产出的内容也算外部输入，进 SQL、shell、配置文件或工单系统时按同样的参数化、allowlist、转义处理，不因「是模型写的」免检。
- 正文第 8 节「代理和沙箱」补一条：首次给出提级默认口径——默认只开到满足任务的最低一级（只读 / 可写工作区 / 可改版本控制 / 可动生产与外部系统），提级由人按次批；提级只改变谁来批，不豁免该节的全部边界，默认拒绝的命令仍按该节由人确认资源名后放行。
- README「推荐搭配」新增清单时效标注（截至 2026-12-03，本版未重核）和链接性质说明：表内链接是项目或产品主页，不是该 skill 的安装页；内置 skill 随对应工具提供，第三方的按名字去它仓库的 skills 目录找。
- README「参与」新增发布与同步口径：本仓库是作者全局指令的发布物，改动先并入真源再同步发版，外部 PR 不因合并而直接改变作者本机 agent 行为。

### Changed

- README「怎么用」的复制命令改为「检测到已存在就停下」，不再静默覆盖项目已有的 `AGENTS.md`。只做检测、不做备份：目标是文件、目录、软链或断链一律停下，把备份和合并交回给人；示例保持 6 行，边界情况由旁边的提示说明。原命令一条 `cp` 会丢掉项目自己的约定，与正文第 3 节「都是他的现场，别随手回退」（:98）、第 5 节「要改数据、跑迁移、批量更新，先备份或确认能回滚」（:122）直接冲突。
- 正文第 24 节写清 `docker update` 的能力边界：只能改资源限制和重启策略，具体清单交给 `docker update --help`；改环境变量、挂载、端口必须重建。补上两个例外——`--rm` 起的容器改不了重启策略、Windows 容器不支持 `docker update`，并保留「按计划重启」这条替代路径。原句「能热更的配置优先 `docker update`」容易被读成可以热更应用配置。
- 正文第 21 节澄清 `npm i -g <pkg>@latest` 只针对全局 CLI；项目依赖仍须锁版本、看 lockfile，别在 `package.json` 里写 `@latest`。
- README 推广链接标注含返佣（`aff` 参数随点击送达服务商），并把「缓存命中率 99.97%+」标明为服务商自述、作者未实测。

### Removed

- README 中 `weknora-kb-format` 指向 `github.com/Tencent/WeKnora` 的链接：该仓库内不存在同名 skill。核查方式：`gh api "repos/Tencent/WeKnora/git/trees/main?recursive=1" --jq '.tree[].path'` 只列出 `cli/skills/weknora-rag-search`、`cli/skills/weknora-shared`、`examples/skills/pdf-processing` 等，无 `weknora-kb-format`。链接会把人带到产品首页。改为文字说明「作者自建 skill，未公开发布，没有安装入口」。

## [v1.0] - 2026-12-03

> 提交：[4560a94](https://github.com/MisonL/ai-agent-playbook/commit/4560a94)（直接推送，无 PR）

初版。31 节，按六部分组织：总则与做事方式、安全与数据、工程与交付、协作与资源、工具与环境、运行与收尾。此版本为回溯标注：`v1.0` 的 annotated tag 在发布 v1.1 时一并补打，指向 `4560a94`。
