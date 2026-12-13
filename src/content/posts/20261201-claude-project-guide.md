---
title: "Claude Projects 上手，先让它做好一件小事"
author: "lorilu studio"
pubDatetime: 2026-12-01T00:00:00-08:00
description: "用一次竞品调研跑通新版 Claude Projects，顺手弄清任务怎么分、云端怎么配、用量怎么看，以及老项目怎么搬。"
tags:
  - Claude
  - 工具教程
---

_作者 lorilu studio_

准备一次黑五活动，写广告文案、找素材、看竞品、修一个 bug，很容易就开了四个对话。四个窗口都得先听一遍品牌背景。等结果出来，你还得挨个翻回去，把有用的东西抄到一处。

Anthropic 在 2026 年 9 月 17 日重做了 Projects，把这部分活交给了一个协调员。你在项目里交代事情，它可以拆成几条 thread 放到云上同时跑，做完再回来汇报。把电脑合上也行，跑在云上的任务会接着做。

这次拿竞品调研举例。先让 Claude 看一个竞品，存一份能用的笔记，再去看这件事花了多少额度。等这一条跑顺了，原指南里那种拆成 40 条 thread 的做法才有参考价值。

## 先找到 Code 里的 Projects

网页打开 claude.ai/code，或者在桌面 App 左边点 **Code**。下面带 **Beta** 的 **Projects** 就是要找的入口，侧栏没看到可以先翻一下 **More**。Chat 和 Cowork 合并后的界面也能看到已有项目。在 Chat 或 Cowork 的 Projects 页点 **New project**，建出来的是经典项目。要用协调员和 thread，从 Code 入口新建。

按原稿 12 月 1 日的记录，Pro、Max、Ultra、Team、Enterprise 都在公测范围内。个人套餐分批开放，More 里也没有入口的话，可以加入官方 waitlist。Team 和 Enterprise 需要组织 Owner 依次打开 **Cloud sessions**、**Chat and Cowork unified**、**Project coordinator**。

出门后也可以在手机 App 打开项目，看到哪条 thread 在等回复就直接回。终端版 Claude Code、VS Code 扩展和 JetBrains 插件当时还没有集成这项功能。

第一次进去就遇到 **Upgrade your projects** 的话，可以先看文末的[旧项目迁移](#旧项目迁移)，处理完再回来建新项目。

## 哪些事值得单独建个项目

选题可以简单一点。下周还要继续做，手头的资料还用得上，顺便有几件能各自开工的活，这种就适合建 Project。比如运营一个广告 App 或 YouTube 频道，或者跟踪一批竞品。黑五活动本身有结束日期，但文案、素材、投放、邮件和竞品调研能同时推进，也适合放在一个项目里。每周一的广告周报可以定时跑，想细看时再点进某条 thread。

| 手头的事                         | 从哪里开始       |
| -------------------------------- | ---------------- |
| 改一张图或一段文案，做一次就结束 | 开个普通对话     |
| 每一步都要用电脑上的文件         | 开本机会话       |
| 到点重复一次，平时很少需要接着聊 | 建单独的定时任务 |
| 有一套共用资料，活会持续冒出来   | 建一个 Project   |

当时的 Project 只属于创建者。项目合并和跨项目移动 thread 都还没开放。

![适合与不适合使用 Project 的场景对照图](/images/20261201-claude-project-guide/04-when-to-use-projects.jpg)

### 协调员和 thread 是怎么分工的

协调员就是项目首页中间那个对话框。它可以自己回答，也可以派一条 thread 去做。原来得你自己开四个对话、交代四遍背景，现在可以跟协调员说「这四件事交给你」，让它安排四条 thread。项目说明、仓库和记忆会跟过去，每条 thread 也有自己的对话和记忆。它跑完会向协调员汇报，你想追问哪一条，可以直接点进去聊。

如果用过 Claude Code 的 subagent，可以这样理解。普通会话由你直接和 Claude 说话，subagent 是那次会话临时叫来做一条支线的，交完总结就结束。Project 的 thread 本身是一场完整的会话，项目还在就可以回去接着聊，也能在里面再用 subagent。

![新版 Project 与旧版的分工方式对照图](/images/20261201-claude-project-guide/01-project-overview.jpg)

## 建一个项目，先看一个竞品

打开 **Projects → New project**。原指南给广告 App 建的项目叫 `Creative OS APP`。名字起得能认出来就好，值得多花一点时间的是 **Goal**。比如写「每周跟踪竞品广告，把值得参考的创意和原链接整理成笔记」，比只写「竞品分析」更容易判断做得怎么样。Goal 也可以直接语音输入。

在 **Context** 点加号，可以加 GitHub 仓库、文件、本机文件夹或 Google Drive 文件夹。放几份大部分任务都会用到的资料就够了，暂时没想好可以先跳过。点 **Create project**，协调员就会打招呼并建议几条 thread。

![New project 表单及 Context 的四种添加方式](/images/20261201-claude-project-guide/05-new-project.jpg)

想试试它能不能接上以前的工作，可以先说「我以前在 Code 里关于这个 App 聊过一个很长的对话，你先去读一下」。原指南里，协调员随即开了一条 thread 去读。也可以先试一个新任务。

> 先看一个竞品最近的广告，挑出一条值得参考的创意。把原链接和你的理由整理成一页笔记，放到这个项目里。

发完先看右边。**Working** 是正在跑，**Waiting on you** 多半有个问题等你处理，下面还能看到已经停下来的。碰到权限提示，点进那条 thread 回。只在协调员那里说「可以」，等待状态可能还在。后面要补说明、记忆、仓库、云端环境或已经接好的 connectors，从右上角齿轮进 **Project settings**。这些项目设置会带到新 thread 里。

![项目首页的协调员对话、侧栏和 thread 区域](/images/20261201-claude-project-guide/06-project-home.jpg)

资料上传有几个具体限制。网页和桌面端单次最多 **1,000 个文件、合计 2 GB**，单个文件最多 **480 MB**。上传的文件夹和 Google Drive 文件夹合计最多 **10 个**。上传的是副本，本机改过后重新上传，同名时选 **Replace**。只做调研或写文档时，项目可以空着仓库，产出照样能在 **Context** 里找到。原指南用 **Library** 指项目里供各条 thread 共用的资料和产出。

原指南的新项目弹过一张启动额度卡，最多 **100 美元**的初始用量（含自动设置）从这笔赠送额度里扣。截图里显示的有效期是 **23 小时**，在 **Usage** 里可以找 **Projects credit** 这一行。

## 有两处设置值得先填

先到 **General** 把 Goal 写成一个做完能检查的结果，再去 **Memory** 写几条项目约定。像「调研结论要附原链接」，每条 thread 都用得上。怎么跑某个仓库的测试，放回那个仓库的 `CLAUDE.md`，下次在同一个仓库开工时也找得到。

**Project instructions** 最多写 **16,000 个字符**，协调员和每条新 thread 都会收到。写清项目要做成什么、做完怎么自查、哪些动作要先问你。原稿里有一句可以直接抄进去。

> If you can't reach something you need, say exactly what's missing in your first message and stop. Don't substitute, mock, or guess.
>
> 缺什么，第一句话就说清楚，然后停下来。别拿别的东西顶替，也别编造或猜测。

新项目刚开时，还可以让它先把计划发过来，确认后最多开 **2–3 条 thread**。发布、发信、花钱、删除和改权限提前问。说明改完以后，新开的 thread 会用上新版本。升级来的老项目会带着原有说明，可以顺手把要达成的结果提炼成 General 里的 Goal。

云端 thread 开工会先读 `MEMORY.md`，需要时再翻别的记忆文件。可以直接说「把这件事记下来」，也可以在 Memory 页编辑、删除。长对话会自动压缩，之后还要用的资料尽量落到记忆里，正式产出存到该去的位置。

![Memory 设置中的项目说明、自动记忆和记忆文件](/images/20261201-claude-project-guide/08-memory-settings.jpg)

### 模型怎么选，任务怎么停

General 里有两组模型和 effort，一组给协调员想方案、派活，一组给 thread 干活。原指南的账号显示协调员是 **Opus 5.5 + Low**，thread 是 **Opus 5.5 + Medium**。原稿引的官方设置参考写的是新项目 thread 默认 **Opus + high effort**，动手前看一下自己的界面。协调员漏掉了你的条件，可以试着把 effort 提到 Medium。只是写文案、查资料时，可以先用低一点的 effort，看看结果和用量。

![General 设置中的 Goal、模型、effort 和项目控制按钮](/images/20261201-claude-project-guide/07-general-settings.jpg)

原指南的按钮在 General，原稿复核的官方设置参考把 **Restart Claude** 和 **Pause** 放在 **Advanced**，把 **Archive** 和 **Delete** 放在侧栏的项目菜单里。几个按钮长得差不多，点之前可以先看这个表。

| 操作                  | 会发生什么                                                            | 怎么接着用               |
| --------------------- | --------------------------------------------------------------------- | ------------------------ |
| Pause project         | 立即打断协调员和正在跑的 thread，暂停期间也会拦住新 thread 和定时任务 | 点 Resume                |
| Restart Claude        | 重启协调员，正在进行的那轮对话会被打断                                | 重启后可以继续聊         |
| Archive project       | 项目从侧栏收起，云端 thread 一起归档，定时任务停下                    | 回 Projects 点 Unarchive |
| Delete（Danger zone） | 删除项目、thread、记忆和文件。已推到 GitHub 的代码和 PR 仍在 GitHub   | 这是永久删除             |

原指南的设置里还有一页 **Debug access**，当时的官方设置表里还没有这一项。如果一个项目出了问题，又想找另一个 Project 里的 Claude 帮忙看，把后者的项目链接从地址栏复制出来，在出问题的项目里填进 **Project link**，点 **Add project**。这样给的是只读访问，覆盖本项目的对话和 thread，默认 **7 天**到期，也可以提前收回。

![Debug access 页中的项目链接、授权期限和 Add project 按钮](/images/20261201-claude-project-guide/10-debug-access.jpg)

## 云上的 thread，怎么拿到手边的东西

能一直跑的前提是 thread 有自己的云端环境。它是在另一台机器上跑，项目需要的依赖、API key 和本机 `.env` 得按云端环境重配。原稿引的官方说明是这句。

> Cloud threads don't pick up anything from the Claude Code setup on your own machine.

先在 **Environment → Project repositories** 点 **Add**，加大多数任务都会用到的一两个仓库。其他仓库等 thread 有需要再加。只做调研和内容的话，这一步可以跳过。

如果要连数据库、生成图片或跑项目脚本，再到 **Cloud environment** 下拉选 **Add cloud environment**。起个名字以后，先看这三项。

| 设置            | 怎么填                                                                                                                                                  |
| --------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Network access  | 默认的 **Trusted** 只开放常用网站。接一两个服务时，加需要的地址就行。原指南的 App 同时要访问 Meta 广告后台、数据库和多个 AI 服务，示例里用了 **Full**。 |
| Network secrets | API key 放这里，保存后值会隐藏，需要时由环境带给 thread。                                                                                               |
| Setup script    | 写新环境启动时要做的事。原指南的 App 只需一行 `npm install` 装依赖。                                                                                    |

![云端环境三项设置示意图](/images/20261201-claude-project-guide/11-cloud-environment-guide.jpg)

编辑环境的页面下面还有一个 **Environment variables**，看起来也能填 key。原指南的团队第一次就填在了这里。使用这个环境的人能读到这些变量，密钥要填进上面的 **Network secrets**。

![Edit cloud environment 表单，展示网络访问、密钥、启动脚本和环境变量](/images/20261201-claude-project-guide/12-edit-cloud-environment.jpg)

账号里启用的 skill、Project 设置里加的插件、仓库 `.claude/skills` 里的 skill 都可以在云端用。只装在本机的 skill，要在云端用就把它放进仓库，或者在账号里启用。

### 几 GB 的素材都在本机，怎么办

原指南用的是 **Environment → Let Claude use your device**，然后在 **Pre-approved folders** 里加素材目录，等 thread 需要时再用这台电脑。原稿复核的官方做法是请协调员把指定的 thread 改到本机，通过 **Remote Control** 接上。这样会带着项目说明，记忆文件留在云端。Team 和 Enterprise 要先让 Owner 打开 Remote Control。

![Environment 设置中的云端环境、本机访问开关及预授权文件夹](/images/20261201-claude-project-guide/13-environment-settings.jpg)

### 配完让它试一次

要用哪些地址、该装什么，拿不准就把你要做的事先交代给协调员。它可以开一条 thread 一步步陪你配，遇到找不到的开关也可以截图追问。下面是原指南的提问模板。

> 我想让这个 Project 在云端也能工作，帮我做图片和视频（会用到 Google 的 API 和 Higgsfield 的 API）。
>
> 但我不知道应该怎么配置环境。
>
> 请一步一步指导我配置完成：Network access 要加哪些网址、哪些 key 放 Network secrets、Setup script 要写什么。
>
> 配好以后，开一条 thread 帮我测试一下环境能不能用。不要把任何 key 的值显示出来。

原指南就是在这一步发现的，数据库返回了 **402**，是流量额度用完了。这正是他们的 App 前几天出问题的原因。团队让协调员把问题记住，另开一条 thread 修完再测，还建了一个 **Routine**，等额度重置后再跑一次。

## 第一条跑完，去 Usage 看一眼

**Usage** 能看到项目总 token、协调员的占比和各条 thread 的占比。协调员读汇报、决定下一步也会花额度。先派一件小事的好处，是你能看清楚一次调研大概用多少，再决定要不要开下一批。原指南提到所有项目每天合计最多新建 **200 条** thread，这个数字在原稿核对的官方文档里没有找到，实际以 Projects 界面的提示为准。

![Usage 页的项目用量、协调员占比和各 thread 用量](/images/20261201-claude-project-guide/09-usage-settings.jpg)

额度用完时，thread 可能显示 **Service is busy**。**Continue threads automatically when usage limits reset** 在原稿查到的 General 设置里默认开启，重置后接着跑，用量算进下一个窗口。想省下下一轮额度，可以在那条 thread 点 **Stop**，或者在 General 对整个项目关掉这项。

空闲和已归档的项目平时不花额度。定时任务到点、盯着的 PR 出现 CI 失败或评审评论、额度恢复后的续跑，都可能让闲着的项目接着干。如果 PR 已经不需要它盯了，去那条 thread 让它停止跟踪。想安排每周一早上的广告周报，在协调员对话里说出时间和要做的事，建好的任务可以在 **Overview → Routines** 看到。

还有两件事适合做长任务前看一下。云端 thread 在两次对话之间会休眠，偶尔恢复失败会从仓库重新拉一份，未提交的改动可能丢。做代码任务时可以让它分段提交。原指南还提到，超过缓存有效期再叫醒老 thread，整段对话可能要重读一次。原指南给的缓存时间是 **一小时**。新活和旧对话关系不大时，开一条新的就好。

## 旧项目迁移

如果首次打开 Projects 就看到 **Upgrade your projects**，可以用一个问题来分。「下个月我还会不会接着用这个项目？」会用的点 **Upgrade**，升级在后台跑，窗口可以关掉。已经做完的活动、测试和结案项目，鼠标移到那一行点 **Archive**，那行会变灰，按钮换成 **Unarchive**，右下角的数字也会下降。原指南的团队就是这么从 **91 个**项目留到十几个。手头活多的话，也可以先全部升级，之后在设置里慢慢归档。

![旧项目选择 Upgrade 或 Archive 的流程图](/images/20261201-claude-project-guide/02-upgrade-or-archive.jpg)

归档后，这个项目在 Chat、合并后的 Cowork 和 Claude Code 里都会收起来。想找回来还有 **Unarchive**，设置里的 **Delete** 是永久删除。看到列表下那句 `Not available yet · Cowork tasks on this computer`，说的是从本机启动的 Cowork 任务。这些任务留在那台电脑上。

原指南用 **YouTube SEO writer** 演示了一次迁移，可以照着看自己的资料去了哪里。

| 升级前           | 升级后                                      |
| ---------------- | ------------------------------------------- |
| 12 个项目文件    | 放进 Library                                |
| 1 个本机文件夹   | 连在 Library 里                             |
| 原项目说明       | 进到 Project settings 的 Memory             |
| 6 条记忆         | 变成 Memory files                           |
| 88 个聊天        | 变成标为 Resolved 的 thread，点开可以接着聊 |
| 7 个 Cowork 任务 | 也变成 thread                               |

![升级前后的文件、项目说明、记忆、聊天和 Cowork 任务去向](/images/20261201-claude-project-guide/03-upgrade-migration.jpg)

升级会新建一个项目，带着原来的说明、文件和记忆。切过去先看一眼 `UPGRADE-NOTES.md`，里面会列出跳过的内容。老项目会被归档，可以回它的页面点 **Restore**。能升级的是自己持有、未共享也未归档的旧项目，升级后添加的东西只保存在新项目里。

## 从一份笔记做到一张看板

原指南最后有个例子。把 Claude Projects 和 Dashboard 搭在一起，用 Artifacts 做一张竞品看板。竞争对手出了爆款视频，图和视频进同一个看板，接着就能让 AI 拆解这个案例。先从一条广告做出来的一页笔记，后面可以按这条路慢慢加上定时检查。

![Claude Project 与 Dashboard 搭配使用的竞品调研雷达演示](/images/20261201-claude-project-guide/14-competitor-dashboard.jpg)

### 开下一批 thread 前看一眼

- [ ] 旧项目里还要用的已升级，其余的已归档
- [ ] Project 对应一个会持续有新任务的目标
- [ ] Goal 写清楚了想要的结果
- [ ] Context 里只放了大部分任务会用到的资料
- [ ] 已确认协调员和 thread 的模型与 effort
- [ ] Project instructions 写清了任务、自查方式和需要确认的动作
- [ ] 说明里有「缺什么就说清楚，然后停下来」
- [ ] 云端只开放用得上的网址，API key 在 Network secrets 里
- [ ] Setup script 能装好开工需要的依赖
- [ ] 已经试过一个小任务，并在 Usage 看过用量
- [ ] 已决定额度重置后是否让任务自动继续
- [ ] Waiting on you 里的问题和权限请求已经处理
- [ ] 重要产出已经存到正式位置，可以离开 thread 找到

## 参考资料

案例、截图和实测描述来自 Daojie Marketing 的《新版 Claude Project 完整操作指南》。那份指南在 2026 年 10 月核对时仍处于 Beta 阶段。本文沿用原稿 2026 年 12 月 1 日对照 Anthropic 文档的结果，具体入口和可用功能以你账号显示的界面为准。合并后的账号设置和 Design 独立网址 12 月 14 日关闭的迁移步骤，原稿指向 `Document`。

### Anthropic 官方资料

- [Let Claude coordinate ongoing work with Projects](https://code.claude.com/docs/en/claude-projects)
- [Projects redesigned: from folder to conversation](https://claude.com/blog/projects-redesigned)
- [Claude Cowork and chat are one Claude](https://support.claude.com/en/articles/16761823-claude-cowork-and-chat-are-one-claude)
