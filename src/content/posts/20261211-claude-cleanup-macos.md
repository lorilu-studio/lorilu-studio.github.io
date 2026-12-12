---
title: "Claude Code 环境清理指南"
pubDatetime: 2026-12-11T00:00:00-08:00
description: "在 macOS 上退出旧账号，清理 Claude Code 的凭据、环境变量、会话和备份。需要完整卸载时，按原生安装、Homebrew 或 npm 分别处理。"
tags:
  - 工具教程
  - Claude Code
  - macOS
---

卸载了 Claude Code，重新安装后，原来的项目记录怎么还在？明明已经退出账号，新开的终端为什么还能调用 API？

在 Mac 上，`claude` 命令、登录凭据和会话记录分开存放。卸载命令行工具后，用户目录里的历史记录可能还在。退出登录后，终端也可能继续从环境变量里读取 API Key。

如果只想换个账号，先在 Claude Code 里输入 `/logout`，重新启动后按提示登录，用 `/status` 核对当前账号。还想清掉旧账号留下的本地数据，就在登录新账号前按下面的步骤检查。打算完整卸载的，记得在清理配置前先移除软件。[Claude Code 身份验证说明](https://code.claude.com/docs/en/authentication)

## 先查清楚，平时用的是哪一套环境

打开平时运行 Claude Code 的终端，执行下面两条命令。

```sh
type -a claude
printf '配置目录：%s\n' "${CLAUDE_CONFIG_DIR:-$HOME/.claude}"
```

第一条会列出当前终端能找到的 `claude` 命令。假如同时看到 `~/.local/bin/claude` 和 `/opt/homebrew/bin/claude`，先记下两条路径，再分别确认它们指向哪里。两条路径有可能指向同一份程序，也可能是先后用不同方式装了两次。

第二条显示当前终端使用的配置目录。默认是 `~/.claude`。如果你用 `CLAUDE_CONFIG_DIR` 给工作账号和个人账号分了目录，就在各自的终端里都查一次。**清理时只处理旧账号对应的目录**，下面的路径以默认配置为例。[Claude Code 配置说明](https://code.claude.com/docs/en/settings)

## 退出旧账号，检查还有哪些凭据在生效

先在 Claude Code 里用 `/status` 看当前使用的登录方式。确认是要清理的账号后，输入 `/logout`，正常退出其他 Claude Code 会话。桌面端如果也登录了旧账号，先在应用里登出，再退出 Claude Desktop。编辑器里正在运行的 Claude 会话也要关掉。

在 macOS 的「钥匙串访问」里搜索 `Claude Code-credentials`，检查退出后对应条目是否还在。自定义配置目录可能对应另一条钥匙串记录。还要看看实际配置目录里有没有备用凭据文件 `.credentials.json`。只核对归属和是否存在，确认属于旧账号的残留再移除，无需显示密码或打开凭据文件。[凭据存储说明](https://code.claude.com/docs/en/authentication)

如果退出后还能发请求，回到终端查一下环境变量。下面的命令只打印已设置的变量名，密钥值不会出现在输出里。

```sh
for name in ANTHROPIC_API_KEY ANTHROPIC_AUTH_TOKEN CLAUDE_CODE_OAUTH_TOKEN
do
  if printenv "$name" >/dev/null; then
    printf '%s\n' "$name"
  fi
done
```

比如输出了 `ANTHROPIC_API_KEY`，可以先在当前终端运行 `unset ANTHROPIC_API_KEY`。再开一个终端复查。变量又出现了，就去找给它赋值的地方，例如 `~/.zshrc`、`~/.zprofile` 或项目的环境配置。只移除旧账号专用的设置，团队共用的密钥单独核对。若在 Claude Code 的 `settings.json` 里配过 `env` 或 `apiKeyHelper`，也要检查这两处。

## 要完整卸载，按安装方式移除软件

准备换账号继续用的，直接跳到下一节。要卸载的，先对照第一步记下的路径查安装来源。用过 Homebrew，可以查 `brew list --cask`。用过 npm，可以查 `npm ls -g --depth=0 @anthropic-ai/claude-code`。

| 安装方式 | 怎么卸载 |
| --- | --- |
| 官方原生安装 | 在 Finder 里按 `⌘⇧G`，分别前往 `~/.local/bin/` 和 `~/.local/share/`。确认归属后，把前者里的 `claude` 启动文件和后者里的 `claude` 版本目录移入废纸篓。 |
| Homebrew | 按实际安装的名称执行 `brew uninstall --cask claude-code` 或 `brew uninstall --cask claude-code@latest`。 |
| npm 全局安装 | 在安装它的 Node.js 环境中执行 `npm uninstall -g @anthropic-ai/claude-code`。 |

如果启动文件是符号链接，移除链接本身。链接指向的文件要单独确认归属，尤其是包管理器维护的目录。[官方卸载说明](https://code.claude.com/docs/en/setup#uninstall-claude-code)

接着检查编辑器。比如在 VS Code 里，可以用 `code --list-extensions` 查看扩展 ID。确认安装了 `anthropic.claude-code` 后，运行 `code --uninstall-extension anthropic.claude-code`。用过其他编辑器，也要在各自的扩展或插件列表里检查。

装过 Claude Desktop 的，先检查 `~/Library/Application Support/Claude/`。里面可能还有 *No folder* 工作区写下的文件、Cowork 会话和虚拟机镜像。把要留的文件另存好，再用 Mole 预览卸载清单。

```sh
mo uninstall --dry-run Claude
```

确认清单里的应用和关联文件都可以移除，再运行 `mo uninstall Claude`。在最终确认界面核对勾选的个人数据。Mole 默认把移除的文件送进废纸篓，稍后还要检查这些副本。[Mole 卸载说明](https://github.com/tw93/Mole#uninstall)

## 清理会话和本地配置，哪些文件该留？

在 Finder 里按 `⌘⇧G`，输入第一步查到的配置目录。先看看 `projects/`，尤其是几个账号都用过的项目。同一目录里，除了想清掉的 `.jsonl` 对话，还可能有要带到新账号继续用的图片、附件和项目记忆。

| 默认位置 | 存了什么，怎么处理 |
| --- | --- |
| `~/.claude/projects/`、`~/.claude/sessions/` | 按项目核对会话和附件，只移走确认属于旧账号的内容。 |
| `~/.claude/history.jsonl`、`~/.claude/file-history/`、`~/.claude/plans/` | 分别检查输入记录、文件历史和计划。多个账号混用过时，整份删除会连其他账号的记录一起清掉。 |
| `~/.claude.json` | 这个文件在主目录下，和 `~/.claude/` 同级。它可能同时保存账号信息、MCP 配置和项目信任记录。要重置整份文件，先确认哪些配置还要用。 |
| `~/.claude/backups/` | 查看旧版 `.claude.json` 的备份。原件里的账号信息移除后，旧版本里可能还有。 |
| `~/.claude/settings.json`、`~/.claude/skills/`、`~/.claude/CLAUDE.md` | 核对个人设置、Hooks、技能和指令。换账号后还要用的可以留下。 |

如果这套环境只给旧账号用过，确认所有软件都已卸载、要留的资料也已另存，就可以把专用配置目录和对应的身份文件移入废纸篓。项目仓库里的 `.claude/`、`.mcp.json` 和 `CLAUDE.md` 可能由整个团队维护，别把它们和主目录里的个人配置一起删掉。[配置文件与作用范围](https://code.claude.com/docs/en/settings)

## 怎么知道清理完成了？

换账号继续用，打开新终端，重新登录后用 `/status` 核对账号和认证来源，再打开一个熟悉的项目，看看要保留的 Skills、Hooks 和项目指令是否还在。

完整卸载后，在新终端再跑一次 `type -a claude`。如果还能找到命令，就拿这条路径和清理前的记录对照，看看是否漏了一份安装或一个别名。再检查桌面应用、编辑器扩展列表和各自的数据目录。

两种情况都要回查旧凭据和文件副本。用过 `claude-cleanup` 的话，尤其要检查 `~/ClaudeBackups/`。脚本写入前会备份 `~/.claude/`，还会把现存的 `~/.claude.json` 复制成备份目录里的 `claude.json`。这次刚生成的备份里，就可能有你想清掉的旧身份记录。[清理脚本](https://github.com/suyuan2022/suyuan-skill/blob/main/claude-cleanup/scripts/claude_cleanup.py)

废纸篓里的文件仍可恢复。确认需要保留的资料都能打开后，再对已核实的旧副本逐项执行「立即删除」。遇到没有权限查看的目录，就在清单里记为「未核验」。

## 附录：交给 Codex 执行的完整提示词

想让 Codex 帮忙盘点，可以直接复制下面这段。它会用到 [claude-cleanup](https://github.com/suyuan2022/suyuan-skill/blob/main/claude-cleanup/SKILL.md) 附带的脚本。选 A 保留软件，选 B 完整卸载。

如果想先自己看审计结果，可以在下载好的 `claude-cleanup/` 目录里执行 `python3 scripts/claude_cleanup.py --audit`。脚本默认检查 `~/.claude/`，自定义目录要另外核对。写入前，先对照终端里的最终清单，再亲自输入 `CONFIRM`。

```text
请读取 claude-cleanup 技能说明，结合本机 macOS 上的 Mole CLI（mo），帮我清除旧 Claude 账号留在这台 Mac 上的数据。完成标准以可核验的本机文件、凭据和安装状态为准。

技能说明：https://github.com/suyuan2022/suyuan-skill/blob/main/claude-cleanup/SKILL.md

### 1. 确认是否保留软件

两个模式都要清理旧账号数据。如果我已经选定模式，直接沿用；否则让我选择：

A. 清除旧账号数据，保留 Claude Desktop、Claude Code 和编辑器扩展，以便继续使用。
B. 清除旧账号数据并完整卸载。移除 Claude Desktop、Claude Code 和相关编辑器扩展，同时清除旧账号的钥匙串凭据、桌面登录态、账号缓存、本地身份记录及相关备份。

未确定范围前，只做只读审计，不修改 Claude 数据或终止进程。工具自身可能生成运行日志。

### 2. 盘点实际数据和凭据

运行 claude-cleanup 附带脚本的 --audit，核对配置目录、安装方式和活跃进程。选 B 时，再运行 mo uninstall --dry-run Claude。逐项检查：

- 钥匙串。检查 Claude Code-credentials，以及能明确归属于 Claude 的其他登录条目。报告服务名、是否存在和删除影响，不读取或输出密码、令牌值。
- Claude Code。检查 ~/.claude.json、本地身份字段、账号缓存、会话和输入历史、文件历史、计划、项目附件、内部备份及实际使用的自定义配置目录。
- Claude Desktop。检查登录态、Code 会话、无文件夹工作区、Cowork 数据及虚拟机镜像。说明整目录重置会一并影响哪些内容。
- 数据副本。检查已有全量备份、废纸篓中的 Claude 清理批次，以及本次操作可能新生成的备份。

区分「能确认属于旧账号」「多个账号或项目共用」「归属不明」。尤其注意 ~/.claude/projects/ 除了 .jsonl 会话，还可能有图片、附件、文本和项目记忆。权限不足时标为「未核验」。

### 3. 给出清单，等我确认

列出每个目标的准确路径或钥匙串服务名、包含什么、拟执行的动作，以及处理后能否恢复。允许我一次确认多个明确目标，也允许指定保留项。

选 B 时，旧登录凭据和本地身份记录是必查项。把实际找到的钥匙串条目、身份文件及其备份列入清除清单。共享凭据、共享 Skills、Hooks、CLAUDE.md 和项目源文件单独列明。处理符号链接时，只移除链接本身。

永久删除只针对我明确确认的对象。已经移入废纸篓的对象，按它在废纸篓里的实际位置列项。若工具最终显示的清单超出已确认范围，取消该轮并说明差异。

### 4. 按模式执行

优先用 claude-cleanup 处理脚本支持的目标。如果当前执行者是 Claude Code，只做审计，提示我切换到 Codex 或普通终端。需要退出 Claude 时，由我正常退出后复检。

运行技能的写入流程时，先展示最终清单，由我在真实终端亲自输入 CONFIRM。随后脚本先完整备份并校验 ~/.claude，同时备份现存的 ~/.claude.json，再执行所选操作。记录新备份的位置；如果其中含有待清除的旧数据，取得我对该备份的删除确认后再处理。技能保护的会话、设置等数据，按另行确认的路径处理。

- 选 A：清除确认范围内的旧登录态、凭据和数据，保留软件及指定的共享配置。按我指定的目标调整 Claude Code 遥测设置；如果我尚未说明开启还是关闭，只问一次。
- 选 B：用 Mole 定向卸载桌面应用，按实际安装方式卸载 Claude Code，用对应编辑器 CLI 卸载扩展，并清理确认的残留。删除已确认的 Claude 专属钥匙串条目、登录态、本地身份文件和相关副本。卸载后不再创建新设备 ID、凭据或遥测配置。

保持当前系统时区。不要运行全盘清理、重置整个系统钥匙串或清空整个废纸篓。

### 5. 逐项验收

选 A 时，核验应用、CLI 和扩展仍在，已确认的旧凭据及数据已清除，遥测设置符合我的选择。

选 B 时，分别核验桌面应用、PATH 中的 claude 命令、编辑器扩展及其残留文件。再次查询每个已确认的钥匙串条目，并回查本地身份记录、桌面登录数据、内部备份、全量备份和已知废纸篓副本。

最后用简表列出「目标、实际动作、最终状态、核验依据」。明确区分原本不存在、已卸载、已永久删除、仍可恢复、按要求保留和未核验。只有已确认的原件和已知副本都完成回查，才报告该范围清理完成。
```
