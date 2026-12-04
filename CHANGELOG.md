# Changelog

本文件记录对外可见的变更。分类用 Keep a Changelog，版本号遵循 SemVer。

## [Unreleased]

按独立评审结论，修掉「手册自己没遵守自己写的规则」的几处，并补了两条 agent 相关约束（应用安全、代理和沙箱各一条）。发版（合并并打 tag）时把本段标题改成 `## [v1.1] - <日期>`。

### Added

- 待办（尚未执行，勿当作已完成）：本 PR 合并后打 annotated tag `v1.1` 指向合并 commit；回溯打 `v1.0` 指向 `4560a94`，补齐此前 README 对 v1.0 的声称。
- 正文第 7 节「应用安全」补一条：agent 自己产出的内容也算外部输入，进 SQL、shell、配置文件或工单系统时按同样的参数化、allowlist、转义处理，不因「是模型写的」免检。
- 正文第 8 节「代理和沙箱」补一条：首次给出提级默认口径——默认只开到满足任务的最低一级（只读 / 可写工作区 / 可改版本控制 / 可动生产与外部系统），提级由人按次批；提级只改变谁来批，不豁免该节的全部边界，默认拒绝的命令仍按该节由人确认资源名后放行。
- 本 `CHANGELOG.md`。此前 README 声称 v1.0，但仓库没有任何 tag，也没有 changelog，版本号、tag 与 changelog 三处对不上——正文第 14 节自己要求这三处一致。tag 本身尚未打，见顶部 `[Unreleased]`。
- README「推荐搭配」新增清单时效标注（截至 2026-12-03，本版未重核）和链接性质说明：表内链接是项目或产品主页，不是该 skill 的安装页；内置 skill 随对应工具提供，第三方的按名字去它仓库的 skills 目录找。
- README「参与」新增发布与同步口径：本仓库是作者全局指令的发布物，改动先并入真源再同步发版，外部 PR 不因合并而直接改变作者本机 agent 行为。

### Changed

- README「怎么用」的复制命令改为「存在性检测 + 备份后停下」，不再静默覆盖项目已有的 `AGENTS.md`。检测同时覆盖普通文件、目录、软链和断裂软链；只备份真正的普通文件，其余一律停下、不碰原对象；备份名带时分秒和 PID，同一天或同一秒重复执行都不会覆盖上一份备份。原命令一条 `cp` 会丢掉项目自己的约定，与正文第 5 节「别随手回退别人的现场」、第 9 节「改动前先备份」直接冲突。
- 正文第 24 节写清 `docker update` 的能力边界：只能改资源限制和重启策略，具体清单交给 `docker update --help`；改环境变量、挂载、端口必须重建。补上两个例外——`--rm` 起的容器改不了重启策略、Windows 容器不支持 `docker update`，并保留「按计划重启」这条替代路径。原句「能热更的配置优先 `docker update`」容易被读成可以热更应用配置。
- 正文第 21 节澄清 `npm i -g <pkg>@latest` 只针对全局 CLI；项目依赖仍须锁版本、看 lockfile，别在 `package.json` 里写 `@latest`。
- README 推广链接标注含返佣（`aff` 参数随点击送达服务商），并把「缓存命中率 99.97%+」标明为服务商自述、作者未实测。

### Removed

- README 中 `weknora-kb-format` 指向 `github.com/Tencent/WeKnora` 的链接：该仓库内不存在同名 skill。核查方式：`gh api "repos/Tencent/WeKnora/git/trees/main?recursive=1" --jq '.tree[].path'` 只列出 `cli/skills/weknora-rag-search`、`cli/skills/weknora-shared`、`examples/skills/pdf-processing` 等，无 `weknora-kb-format`。链接会把人带到产品首页。改为文字说明「作者自建 skill，未公开发布，没有安装入口」。

## [v1.0] - 2026-12-03

初版。31 节，按六部分组织：总则与做事方式、安全与数据、工程与交付、协作与资源、工具与环境、运行与收尾。此版本为回溯标注，annotated tag 尚未打，见顶部 `[Unreleased]`。
