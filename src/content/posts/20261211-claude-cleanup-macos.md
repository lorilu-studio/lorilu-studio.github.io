---
title: "聊聊怎么在 Mac 上彻底卸载 Claude Code"
pubDatetime: 2026-12-11T00:00:00-08:00
description: "从 Claude Code 换到 Codex，怎么卸载程序、清理会话和配置，又不误删其他工具共用的 Skills？分享我在 Mac 上的清理过程，文末附 Codex 提示词。"
tags:
  - 工具教程
  - Claude Code
  - macOS
---

最近把自己电脑上的 Claude Code 给清理了，后面打算主要用 Codex。

当初装 Claude Code，一行命令就搞定了。等到想把它卸载干净，才发现要看的地方还挺多。除了程序本身，还有配置文件、历史会话、Skills、插件、环境变量，以及之前给各个项目单独配的东西。

想着应该也有小伙伴有类似的需求，索性把这次清理的过程整理了出来。嫌麻烦的话，直接把文章最后的提示词扔给 Codex，让它先帮你看看电脑里还留了些什么。

## 01　Claude Code 在电脑里留下了什么

打开终端，先跑两条命令。

```bash
type -a claude
printenv CLAUDE_CONFIG_DIR
```

第一条会列出当前终端能找到的 `claude` 命令和别名。假如有两条路径，可能是以前用 npm 装过，后来又用 Homebrew 装了一次，也可能两个入口指向同一个文件。如果是软链接，用 `ls -l` 加上对应的路径，就能看到它指向哪里。

第二条用来检查有没有自定义配置目录。没有输出就先看下面的默认位置。有输出的话，把这个路径也记下来。后面检查 `~/.claude/` 里的文件时，记得去这个目录里也看一眼。

| 位置 | 主要内容 | 清理建议 |
| --- | --- | --- |
| `~/.local/bin/claude` | 官方原生安装的命令入口 | 核对安装方式后移除 |
| `~/.local/share/claude/` | 原生安装的版本文件 | 随原生安装一起清理 |
| `~/.claude/` | 用户设置、插件、会话等 | 先检查需要保留的内容 |
| `~/.claude/CLAUDE.md` | 自己写的全局指令 | 建议留一份副本 |
| `~/.claude/skills/` | 用户级 Skills | 区分独立文件和软链接 |
| `~/.claude/projects/` | 各项目的本地会话记录等 | 需要回看时先备份 |
| `~/.claude.json` | 账号信息、MCP 配置、项目状态等 | 确认不再需要后清理 |

有个小地方容易漏掉。`~/.claude.json` 和 `~/.claude/` 都在用户主目录下，删掉后者，前面那个文件还在。[Claude Code 配置说明](https://code.claude.com/docs/en/settings)

## 02　哪些可以清理，哪些值得留下来

如果只是想换一种方式安装 Claude Code，可以直接跳到第 03 节，卸载原来的命令行工具，保留配置和历史记录。要是跟我一样，打算连本地使用记录也清掉，先看看下面几个地方。

```bash
du -sh ~/.claude ~/.claude.json
ls -la ~/.claude
ls -la ~/.claude/skills
```

第一条看占用空间，后两条看里面有哪些文件。某个路径提示不存在，跳过就好。

### 共享的 Skills

我这次清理完 Claude Code，给 Codex 安装自己写的 `write` 技能时，碰到了一个挺有意思的问题。旧的 `write` 文件已经找不到了，安装工具却一直提示同名冲突。

查了一下，之前装过 Waza 的同名技能，安装记录还在。Continue 下面也留了个失效的软链接，指向 `~/.agents/skills/write`。

以后再往这个位置装一个同名技能，旧链接又能用了，Continue 读到的就成了新装的那一份。

所以现在清理 Skills，我会多看一眼链接的两端。比如运行 `ls -la ~/.claude/skills`，看到这样一行。

```text
write -> /Users/yourname/.agents/skills/write
```

只清理 Claude Code 时，移走左边的入口就够了。右边的文件还可能给 Codex 用。至于安装记录，遇到冲突再核对具体技能和来源，别把整份记录删了。

### 项目文件和其他工具

| 项目 | 建议 |
| --- | --- |
| 项目里的 `.claude/`、`CLAUDE.md`、`.mcp.json` | 默认保留，里面可能有团队共同维护的规则 |
| `~/.agents/skills/` | 保留其他工具仍在使用的技能 |
| Claude 桌面端、VS Code 扩展、JetBrains 插件 | 还要用就保留相关配置，确定都不用了再分别卸载 |
| 终端里的 API 密钥和代理地址 | 先检查其他脚本是否也在用 |

如果删掉 `~/.claude/` 后，过两天发现它又回来了，可以先看看最近有没有打开过 Claude 桌面端或编辑器插件。它们启动时也可能重新创建这个目录。[官方清理说明](https://code.claude.com/docs/en/setup#remove-configuration-files)

## 03　按安装方式卸载，再清理本地配置

### 退出登录

准备连登录状态一起清掉的话，趁 `claude` 命令还能用，在平时使用这个账号的终端里执行下面这条命令。

```bash
claude auth logout
```

也可以在 Claude Code 会话里输入 `/logout`，然后退出正在运行的会话。macOS 通常把登录凭据保存在钥匙串里。之前已经卸载程序的，可以打开「钥匙串访问」核对相关条目。用过多个配置目录的，注意区分对应的登录凭据。[官方身份验证说明](https://code.claude.com/docs/en/authentication)

### 卸载命令行工具

如果用的是 Homebrew 或 npm，先对照下面的表格确认包名。装过多份就逐份处理。

| 安装方式 | 如何确认 | 如何卸载 |
| --- | --- | --- |
| Homebrew | 用 `brew list --cask` 查看包名 | `brew uninstall --cask claude-code` |
| Homebrew 的 latest 版本 | 列表里显示 `claude-code@latest` | `brew uninstall --cask claude-code@latest` |
| npm | `npm list -g --depth=0 @anthropic-ai/claude-code` | `npm uninstall -g @anthropic-ai/claude-code` |

用 nvm 管理多个 Node.js 版本的朋友，记得对照第一步查到的路径，切到安装 Claude Code 时用的 Node.js 版本再卸载。

如果当时用的是官方原生安装脚本，先检查这两个位置。

```bash
ls -ld ~/.local/bin/claude ~/.local/share/claude
```

确认归属后，可以在 Finder 里按 `Command + Shift + G`，分别进入 `~/.local/bin/` 和 `~/.local/share/`，把对应的 `claude` 移到废纸篓。

习惯用终端的也可以用下面的官方命令。它们会直接删除文件，和 Finder 的做法选一种即可。[官方卸载指南](https://code.claude.com/docs/en/setup#uninstall-claude-code)

```bash
rm -f ~/.local/bin/claude
rm -rf ~/.local/share/claude
```

### 清理用户配置和终端启动项

动手前，先备份好想留下的内容，退出 Claude 桌面端，关掉编辑器里的 Claude 会话。

在 Finder 里按 `Command + Shift + G`，输入 `~/` 回车，再按 `Command + Shift + .` 显示隐藏文件。找到 `.claude` 和 `.claude.json`，确认其他工具也用不到它们了，再移到废纸篓。要是还有共用的配置，就只移走已经确认不用的那几项。

如果设置过 `CLAUDE_CONFIG_DIR`，单独打开之前记下来的路径，核对内容后再处理。自定义目录可能还有其他用途。

再看看以前配置终端时写过哪些启动项。

```bash
grep -ilE 'claude|anthropic' ~/.zshrc ~/.zprofile ~/.bashrc ~/.bash_profile ~/.profile 2>/dev/null
```

这里加了个 `-l`，只显示匹配的文件名，避免把整行 API Key 打印出来。打开查到的文件，备份后移除只给 Claude Code 用的别名、路径和环境变量。假如你当初为了装它把 `~/.local/bin` 加进了 PATH，先看一眼这个目录里还有哪些命令，其他程序可能也靠它启动。

## 04　怎么知道清理干净了

新开一个终端窗口，让刚才改过的启动文件重新生效，再跑一遍下面的命令。

```bash
type -a claude
printenv CLAUDE_CONFIG_DIR
ls -ld ~/.claude ~/.claude.json ~/.local/bin/claude ~/.local/share/claude
```

| 检查项 | 完整清理后的预期结果 |
| --- | --- |
| 命令入口 | 找不到 `claude`，也没有遗留别名 |
| 自定义配置 | 已移除的变量没有输出，之前记下来的目录已单独核对 |
| 默认路径 | 已删除的文件和目录提示不存在 |
| 登录凭据 | 在「钥匙串访问」里复查，确认要移除的旧账号条目已经找不到了 |
| 其他开发工具 | 原来需要保留的命令和 Skills 仍然能用 |

如果第一条还能找到 `claude`，看一下这次出现的路径。之前有两份安装的话，卸掉排在前面的那份，后面那份就露出来了。

如果你跟我一样还要用 Codex，可以挑一个原来共用的 Skill，看看在 Codex 里还能不能正常打开它的 `SKILL.md`。

最后别忘了，移到废纸篓里的文件还能恢复，也还占着磁盘空间。确认备份能用，再单独删除废纸篓里这次移进去的文件就好。

## 05　让 Codex 帮你清理

如果不想逐项手动检查，可以把下面这段提示词交给 Codex，让它根据你电脑上的实际安装情况生成清理方案，确认后再执行。

```text
请帮我检查并清理当前 Mac 上的 Claude Code 环境。我希望卸载命令行工具，移除不再需要的本地数据，同时保留 Codex 和其他开发工具。

第一步，只读检查。暂时不要修改文件、退出登录或卸载程序。

1. 检查 claude 的全部命令入口、别名和软链接，识别官方原生安装、Homebrew、npm 和不同 Node.js 版本中的重复安装。
2. 检查 ~/.claude/、~/.claude.json、CLAUDE_CONFIG_DIR 指向的目录，以及历史会话、插件、缓存、日志和登录状态。仅核对钥匙串条目的归属，不提取凭据。
3. 检查终端启动文件里的相关别名、路径和环境变量。只显示文件名和变量名，隐藏密钥、令牌、私人会话和配置中的敏感值。
4. 核对桌面端、编辑器扩展、Skills、MCP、Hooks 和技能安装记录。区分独立文件、共享目录、软链接及其目标。项目级文件默认保留。
5. 按“建议清理、建议保留、需要我判断”列出实际路径、用途、占用空间、影响、恢复办法和准备执行的命令。无法确认归属的先保留。

第二步，停下来等我确认清单。只处理我明确同意的项目。

需要退出登录时，在卸载前处理。按实际来源卸载程序，个人配置和历史数据优先移到废纸篓或其他可恢复的位置。保留仍在使用的 API 密钥、共享技能、软链接目标和项目文件。不要整份删除技能安装记录，不要仅凭文件名包含 claude 就批量删除。桌面端和编辑器插件单独列出，等我明确选择。

第三步，验收。

从新终端环境复查命令入口、配置路径和残留项，验证 Codex 的共享技能仍可读取。报告已清理、已保留、未能验证的项目及恢复办法。区分移入废纸篓的数据量和实际释放的磁盘空间，无法可靠测量时直接说明。
```
