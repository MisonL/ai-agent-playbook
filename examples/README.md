# Claude Code 的默认拒绝清单

`claude-code-deny.json` 是正文第 8 节「默认拒绝的命令」在 Claude Code 里的起点。说明写在这里，不写在 JSON 里——配置文件里的注释键没有意义：2.1.335 实测多一个自定义顶层键仍能加载、deny 照样生效，但这不是承诺的行为，别把注释当配置的一部分。**只把 `permissions` 这一段合并进去。**

## 怎么用

把 `claude-code-deny.json` 里的 `permissions` 合并进 `~/.claude/settings.json`（全局）或项目里的 `.claude/settings.json`。已经有 `permissions` 的，把 `deny` 数组并进去，别整个覆盖。

## 规则怎么匹配

`Bash(规则)` 里的 `*` 匹配任意文本，**包括空格**，所以一个规则能覆盖一族命令；不带 `*` 就是精确匹配一条命令。匹配是在 Claude Code 把复合命令拆开、去掉包装之后做的（2.1.335 实测：`true && rm -rf X` 与 `timeout 10 rm -rf X` 都会被 `Bash(rm -rf X)` 拦下），所以 `cd /tmp && git push --force` 里的子命令照样会被 deny 规则命中。

`git push` 的 `--force` 分三种位置写了规则（开头、中间、结尾），用带空格的写法避开 `--force-with-lease`——第 13 节允许在自己的功能分支上用后者。

## 挡不住的

**这份清单是绊线，不是边界。** 下面每一条按官方匹配规则逐条核过都能绕过（不是推测），所以别把「配上了」当成「挡住了」：

- **参数换个位置或换个写法**：`rm --recursive --force`、`rm -r -f`、`git clean --force -d -x`、`docker compose down --volumes`、`kubectl delete ns`。`redis-cli -h host FLUSHALL` 这类前置连接参数已由 `Bash(redis-cli -* FLUSHALL*)` 覆盖（实测 `-h` 放在子命令前是合法调用、能绕过只匹配 `redis-cli FLUSHALL` 的规则），但同一类写法只挑了常见几种，换个命令或换个选项顺序仍可能绕过。
- **换个名字调用**：`/bin/rm -rf`、`sh -c '...'`、`git -C repo clean -fdx`。
- **脚本内部**：`bash deploy.sh` 里做什么，这里看不到。
- **SQL 语句**：`DROP`/`TRUNCATE`、无 `WHERE` 的 `DELETE`/`UPDATE` 不是命令，配不进这里。
- **PowerShell**：它是独立的权限工具，`Bash(...)` 规则管不到；这份清单另写了几条 `PowerShell(Remove-Item ...)`，同样只是绊线。
- **前置参数**：`git -C repo push --force` 这类把参数插在命令和子命令之间的写法只覆盖了常见几种。

**反过来也会误伤预览**：`kubectl delete namespace x --dry-run=server`、`helm uninstall x --dry-run`、`git clean -fd --dry-run` 这些只预览不执行的写法同样命中规则。命令的**任何参数**以 `FLUSHALL` 开头（读的键名、`SET` 的值、`SADD` 的成员等，恰好等于或以它开头都算）且命令带选项时（`redis-cli -h host GET FLUSHALL`、`redis-cli -h host SET status FLUSHALL`），仍会被 `Bash(redis-cli -* FLUSHALL*)` 命中；不带选项的命令不受影响——文本匹配分不出子命令和参数，这类误伤按绊线的代价接受。`Bash(docker system prune*)` 连 `docker system prune --help` 也命中；`Bash(aws rds delete-db-instance *)`、`Bash(aws s3 rb *)` 比第 8 节点名的选项更宽，是整个子命令族。要在预览层面兜住：用 `kubectl get`/`helm get` 确认目标，真正的 dry-run 由人在自己的终端里跑，或由人临时移除对应规则——`kubectl diff` 比的是「应用清单会改成什么」，不是删除预览，替代不了。别为了放行 dry-run 弱化整族规则。

所以第 8 节的人工确认资源名、备份分离、最小权限、沙箱，一层都省不掉。Claude Code 自己的文档也把 Bash 规则定位成「覆盖 Claude 通常写出的那种调用」，明确说它不是围绕某个程序的安全边界。

## 改的时候

加规则先问三件事：这个命令真的没有正当用法吗、它在不同位置（前置/后置参数）能不能被绕过、写完之后 `--force-with-lease` 这类**允许**的写法会不会被误伤。
