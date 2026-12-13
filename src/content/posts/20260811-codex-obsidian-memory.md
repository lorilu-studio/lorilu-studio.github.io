---
title: "用 Obsidian 给 Codex 留下项目记忆的三种方法"
pubDatetime: 2026-08-11T00:00:00+08:00
description: "用 Obsidian 查看 Codex 的原生记忆，用 Basic Memory 让多个 Agent 共用笔记，或者用 SessionStart Hook 在会话开始时载入项目简报。"
tags:
  - Codex
  - Obsidian
  - AI Agent
---

和 Codex 定好了接口的缓存方案，换个会话接着做。你只想让它补一条测试，它又开始比较 Redis 和数据库。旧聊天里有结论，但每次开新会话都得翻一遍，久了还容易翻到已经改掉的版本。

试着把「第一版用数据库做缓存，拿到压测数据后再评估 Redis」写进一条 Markdown 笔记，再补一句当时为什么这么选。Obsidian 能直接打开这批笔记所在的文件夹，也就是 Vault。接下来只剩一个问题，Codex 在新会话里怎么找到这条记录？[Obsidian 的 Vault 文档](https://obsidian.md/help/vault)

这篇文章根据 ShilpaMitra 在 r/WebAfterAI 分享的三种做法改写，配置示例于 2026 年 12 月 13 日按官方文档核对。下面以本地 Codex CLI 为例。[Reddit 原帖](https://www.reddit.com/r/WebAfterAI/comments/1tngu8m/how_to_set_up_persistent_memory_for_codex_using/)

## 选一种做法

如果只是想让 Codex 每次改接口后都跑同一套测试，写到项目的 `AGENTS.md` 就够了。像缓存方案和压测进度这种会变化的信息，适合记成带日期的项目笔记。下面三种方法分别解决怎么查看会话摘要、怎么查笔记，以及怎么让新会话一开始就拿到交接信息。[Codex 的 `AGENTS.md` 文档](https://learn.chatgpt.com/docs/agent-configuration/agents-md)

| 想解决的问题                        | 做法                              | Codex 怎么拿到信息                          |
| ----------------------------------- | --------------------------------- | ------------------------------------------- |
| 看看 Codex 自动记住了什么           | 原生记忆 + Obsidian               | Codex 自己维护记忆，Obsidian 打开生成的目录 |
| 让几个 Agent 都能查找和更新项目笔记 | Basic Memory + MCP                | Agent 通过 MCP 工具查找、读取和写入笔记     |
| 新会话一开就带上当前目标和笔记索引  | `AGENTS.md` + `SessionStart` Hook | 启动时运行命令，把指定文件的内容带进会话    |

## 方法一：在 Obsidian 查看 Codex 的原生记忆

Codex 可以在后台从符合条件的会话提取信息，供以后的会话参考。桌面应用可以在设置的「个性化」里开启 Codex 记忆。用 CLI 的话，在用户配置 `~/.codex/config.toml` 加入下面的设置。已有 `[features]` 就把 `memories = true` 加到那一段。如果自定义过 `CODEX_HOME`，配置和记忆目录都在对应位置。[Codex 记忆配置](https://learn.chatgpt.com/docs/customization/memories#configure-local-memories)

```toml
[features]
memories = true
```

照常做一轮项目任务。等后台生成摘要后，检查 `~/.codex/memories/` 和 `~/.codex/memories_v2/`，打开实际生成了 Markdown 的目录。两处都存在时，可以比较最近更新的文件。会话结束后摘要可能要等一阵才出现，也有会话不会生成记忆。[Codex 的本地记忆存储说明](https://learn.chatgpt.com/docs/customization/memories#local-memory-storage)

在 Obsidian 的库切换器里用「打开文件夹作为库」选中对应的记忆目录。搜一下近期聊过的项目名，打开命中的笔记，看看哪些信息进了摘要。如果一直看不到新文件，可以回到 Codex 用 `/memories` 检查当前会话是否允许生成记忆。[Obsidian 打开已有目录](https://obsidian.md/help/vault) · [Codex 会话级记忆设置](https://learn.chatgpt.com/docs/customization/memories#control-local-memories-per-chat)

把这个 Vault 当作浏览窗口就好。记忆文件由 Codex 生成和维护。想长期保留一条决定，可以把它整理到自己的项目笔记。准备同步或分享这些摘要前，先看一遍里面有没有私密信息。[Codex 的记忆管理说明](https://learn.chatgpt.com/docs/customization/memories#review-local-memories)

## 方法二：用 Basic Memory 让多个 Agent 共用笔记

如果你平时在 Codex 和其他支持 MCP 的客户端之间切换，可以让它们查同一份项目笔记。Basic Memory 负责索引和提供读写工具，Obsidian 负责浏览和编辑。两边都用同一个本地文件夹里的 Markdown。[Basic Memory 的 Obsidian 集成文档](https://docs.basicmemory.com/integrations/obsidian/)

先装好 `uv`，确认终端能运行 `uvx`。下面用 `~/codex-project-notes` 做一个小 Vault，并给它注册一个同名的 Basic Memory 项目。已有项目库也可以用，把命令里的路径换成那个 Vault。如果 Codex 已经配置了一个叫 `basic-memory` 的服务器，先给下面的 MCP 配置取个新名字，方便保留现有连接。[uv 安装文档](https://docs.astral.sh/uv/getting-started/installation/) · [Basic Memory 的 Codex 接入文档](https://docs.basicmemory.com/integrations/codex/)

```bash
mkdir -p ~/codex-project-notes
uvx basic-memory project add codex-project-notes ~/codex-project-notes
codex mcp add basic-memory -- uvx basic-memory mcp --project codex-project-notes
codex mcp list
```

`codex mcp list` 里出现 `basic-memory`，就可以开一个新会话，用 `/mcp` 检查工具是否加载。接着用 Obsidian 打开 `~/codex-project-notes`，做一次双向检查。[Codex MCP 文档](https://learn.chatgpt.com/docs/extend/mcp?surface=cli)

1. 请 Codex 用 Basic Memory 在 `codex-project-notes` 项目新建 `decisions/cache-strategy.md`，标题写「缓存方案」，正文写「第一版使用数据库缓存」。在 Obsidian 打开这条笔记，核对文字是否写进去了。
2. 在 Obsidian 里补一句「拿到压测数据后再评估 Redis」。另开一个 Codex 会话，请它用 Basic Memory 读取刚才的笔记。它应该能给出同一条路径，并复述新补的那句话。

如果列表里有服务器，但查不到刚补的那句话，先确认 Obsidian 打开的路径与 Basic Memory 注册的路径一致，再确认 Codex 这次用了 Basic Memory 工具。要从另一台设备访问，可以考虑 Basic Memory Cloud。云端笔记和本地 Vault 的同步需要单独设置。[Basic Memory 云同步文档](https://docs.basicmemory.com/cloud/cloud-sync)

## 方法三：新会话自动载入 Vault 的项目简报

如果每次开工都要先看这周的目标和最新交接，可以让 `SessionStart` 在会话启动时读取这两页。下面从 Vault 根目录启动 Codex。平时如果在代码仓库里启动 Codex，就在那个仓库配置项目级 Hook，并把命令里的笔记路径指向 Vault。这样开工目录和笔记目录可以各用各的。[Codex Hooks 文档](https://learn.chatgpt.com/docs/hooks#where-codex-looks-for-hooks)

### 先建两页简报

准备一个 Vault，例如 `~/codex-vault`。初次配置用下面几个文件就能跑通。已有 Vault 的话，把示例里的目录名换成你正在用的。

```text
codex-vault/
├── AGENTS.md
├── .codex/
│   └── hooks.json
├── memory/
│   ├── goals.md
│   └── index.md
└── decisions/
    └── cache-strategy.md
```

在 `memory/goals.md` 写「先补数据库缓存的失效测试，再收集压测数据」，在 `memory/index.md` 写 `缓存方案见 [[cache-strategy]]（decisions/cache-strategy.md）`。链接便于在 Obsidian 里点开，后面的路径方便 Codex 直接找到文件。把完整决定和理由写进 `decisions/cache-strategy.md`。根目录的 `AGENTS.md` 可以这样写。

```markdown
# Vault 使用约定

- 当前目标见 `memory/goals.md`，笔记入口见 `memory/index.md`。
- 设计决定保存在 `decisions/`，注明日期、决定和原因。
- 新增设计决定后，在 `memory/index.md` 补上对应链接。
```

### 配置并检查 Hook

在 Vault 根目录下新建 `.codex/hooks.json`。已有这个文件的话，把下面的条目并入现有的 `hooks.SessionStart` 列表。这个示例适用于 macOS 或 Linux 的终端。`cat` 输出的两页文字会进入会话上下文，文件路径以 Codex 的启动目录为准。[Hook 配置与运行目录](https://learn.chatgpt.com/docs/hooks#config-shape)

```json
{
  "hooks": {
    "SessionStart": [
      {
        "matcher": "startup|resume",
        "hooks": [
          {
            "type": "command",
            "command": "cat memory/goals.md memory/index.md",
            "timeout": 10,
            "statusMessage": "Loading vault briefing"
          }
        ]
      }
    ]
  }
}
```

```bash
cd ~/codex-vault && codex
```

首次启动时，如果 Codex 询问是否信任项目，确认目录之后再选择信任。在 CLI 里输入 `/hooks`，核对 `SessionStart` 的来源和命令，确认是刚写的那条，再将它设为可信。[Codex 的 Hook 信任机制](https://learn.chatgpt.com/docs/hooks#review-and-trust-hooks)

验证时，先往 `memory/goals.md` 加一行临时文字，比如 `本周先验证缓存键里有没有租户 ID`，然后开个新会话。请 Codex 直接根据启动简报说出这一行和缓存方案的文件路径。看一眼它有没有另外读取文件，两项内容都来自启动简报才算验证通过。完成后删掉临时文字。如果答不上来，先看 `/hooks` 的信任状态，再从启动目录运行 `cat memory/goals.md memory/index.md`，看实际会送入什么文字。[SessionStart 的输出规则](https://learn.chatgpt.com/docs/hooks#sessionstart)

## 给明天的会话留三句话

如果下次还要接着做，可以在项目笔记里给团队留一段具体的交接。以上面的缓存例子来说，三行就够开始。

```text
决定：第一版使用数据库缓存。
原因：先沿用现有数据库，压测有结果了再评估引入 Redis 的成本和收益。
下一步：补缓存失效测试，记录压测时的命中率和响应时间。
```

第二天先问 Codex「上次为什么这么定？今天从哪一步接着做？」让它把用到的笔记路径也带上。等压测数字出来，就回到那条决定里补上结果。
