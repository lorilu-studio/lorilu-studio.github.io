---
title: "新版 Claude Project 操作指南"
author: "lorilu studio"
pubDatetime: 2026-12-01T00:00:00-08:00
description: "从升级旧项目到新建 Project，介绍如何用协调员派发 thread、配置云端环境，以及管理记忆、定时任务和用量。"
tags:
  - Claude
  - 工具教程
---

_作者 lorilu studio_

新版 Project 把「放资料的文件夹」变成「会自己分活、上云干活的团队」：你只跟协调员说话，它派 thread 去做。本文参考 Daojie Marketing 的操作指南，保留了原指南的案例和实测，并以「官方更新」标出原稿对照 Anthropic 文档时发现的差异。

合并后的账号设置、Design 独立网址 12 月 14 日关闭的迁移步骤，见 `Document`。

## 01 新版 Project 是什么

2026 年 9 月 17 日 Anthropic 重做了 Project：thread 负责干活，协调员（coordinator）负责指挥。一个对话里交代一串相关的活，Claude 把它们同时放到云上跑，这些活共用同一套仓库、说明和记忆。

|                | 以前                                                                    | 现在                                                 |
| -------------- | ----------------------------------------------------------------------- | ---------------------------------------------------- |
| 谁当项目经理   | 你自己                                                                  | 协调员                                               |
| 做法           | 开 4 个对话（文案、素材、竞品、修 bug），每个重新交代品牌，来回复制粘贴 | 你说一句「这四件事交给你」，它拆活、派给 4 条 thread |
| 电脑关了       | 全部停下                                                                | 云上 thread 照常运行，做完回来汇报                   |
| Project 的本质 | 放资料的文件夹                                                          | 会自己干活的团队                                     |

![新版 Project 与旧版的分工方式对照图](/images/20261201-claude-project-guide/01-project-overview.jpg)

## 02 谁能用、在哪里打开

**官方更新**：目前是公测，Pro、Max、Ultra、Team、Enterprise 套餐都已列入。Pro / Max / Ultra 分批开放，左边看不到 Projects 就是还没轮到你，可以加入官方 waitlist；Team 和 Enterprise 要组织的 Owner 先依次打开 Cloud sessions、Chat and Cowork unified、Project coordinator 三个开关。

- 网页版和桌面 App：左边点 Code，下面有 Projects（旁边写着 Beta）；侧边栏没有就点 More 菜单。
- 合并后的 Chat / Cowork 里也能看到你留下的 Project。
- 手机 App 可以打开 Project，看哪条 thread 在等你并直接回复。
- 终端里的 Claude Code（命令行）、VS Code 扩展、JetBrains 插件都没有这个功能。

> **官方更新**：在聊天或 Cowork 的 Projects 页面点 New project，建出来的是旧版（classic）项目，没有协调员和 thread。要建新版，请在 claude.ai/code 或桌面 App 的 Code 里操作。

## 03 旧项目：Upgrade 还是 Archive

没建过旧 Project 的新用户可以直接跳到第 04 节。建过旧 Project 的人，第一次点进 Projects 会先弹出 Upgrade your projects：进去之前，旧项目要么升级，要么收起来。判断标准只有一个：这个项目下个月还会不会用？不会就 Archive。原指南中的团队有 91 个旧项目，最后只留下十几个。

![旧项目选择 Upgrade 或 Archive 的流程图](/images/20261201-claude-project-guide/02-upgrade-or-archive.jpg)

1. 鼠标停在某一行，右侧出现 Archive，点一下变灰，按钮变成 Unarchive。
2. 做完的活动、测试用的、已结案的逐个点掉，右下角数字会下降。
3. 还在用的点 Upgrade，后台慢慢升级，窗口可以直接关掉。
4. 懒得挑：直接全部 Upgrade，以后再到设置里 Archive。

两件必须知道的事：

- Archive 后，Chat、合并后的 Cowork、Claude Code 三处都看不到，不只是这一页。
- Archive 不是删除，点 Unarchive 就回来；真正删不回来的是设置里的 Delete。
- 列表下灰字「Not available yet · Cowork tasks on this computer」不用紧张：以前在本机开始的 Cowork 任务会留在这台电脑上，不会搬到云上。

### 升级后东西去了哪里

官方帮助页称搬迁过程中什么都不会丢、不会删。以原指南中的「YouTube SEO writer」为例：

| 以前             | 升级以后                                       |
| ---------------- | ---------------------------------------------- |
| 12 个项目文件    | 放进 Library                                   |
| 1 个本机文件夹   | 连在 Library 里                                |
| 项目说明         | 放进 Project settings → Memory                 |
| 6 条记忆         | 变成 Memory files                              |
| 88 个聊天        | 全部变成 thread，标成 Resolved，点开还能接着聊 |
| 7 个 Cowork 任务 | 也变成 thread                                  |

![升级前后的文件、项目说明、记忆、聊天和 Cowork 任务去向](/images/20261201-claude-project-guide/03-upgrade-migration.jpg)

Library 是部门共享文件柜：你放进去的资料每条 thread 都能读，thread 做完的报告和文档也放在这里。

> **官方更新**：官方文档写的升级规则是，升级会生成一个新项目，带着原来的说明、文件和记忆，`UPGRADE-NOTES.md` 里列出被跳过的内容；原来的旧项目被归档，可在它的页面点 Restore 恢复；共享的或已归档的项目不能升级；升级后在新项目里加的东西不会回写旧项目。新版项目被归档时，它的云端 thread 也一起归档，正在跑的会停，定时任务不再运行。

## 04 什么事值得开一个 Project

一句话原则：能拆开、会一直有新活的，交给 Project；就一件事的，开个对话就好。

| 适合开 Project             | 例子                                             |
| -------------------------- | ------------------------------------------------ |
| 长期目标，活会一直冒出来   | 自己的广告 App、YouTube 频道                     |
| 一件大事，能拆成几块同时做 | 黑五：文案、素材、广告策略、竞品、邮件一起跑     |
| 要查很多资料               | 调查 40 个竞品，一个竞品一条 thread，最后汇总    |
| 要定期检查                 | 每周一早上的广告周报，随时点进某条 thread 看进度 |

| 不用开 Project                           | 改用                                    |
| ---------------------------------------- | --------------------------------------- |
| 一次就能做完的小事（改一张图、一段文案） | 普通对话                                |
| 每一步都要用你电脑上的东西               | 本机会话                                |
| 只是到点重复、不用来回聊                 | 单独的定时任务                          |
| 要几个人一起管                           | 暂不支持，现在一个 Project 只属于一个人 |

![适合与不适合使用 Project 的场景对照图](/images/20261201-claude-project-guide/04-when-to-use-projects.jpg)

## 05 从零建一个 Project

原指南的例子是给广告 App「Creative OS」建 Project，像给一个产品配专属团队。

1. Projects 页面右上角点 **New project**。
2. **Name**：起个一看就懂的名字，例如 Creative OS APP。
3. **Goal**：写这个项目要做成什么，可以直接语音说。
4. **Context**：点加号，可加 GitHub 仓库、文件、文件夹、Google Drive 文件夹；没想好可跳过，之后在设置里补。
5. 点 **Create project**。

![New project 表单及 Context 的四种添加方式](/images/20261201-claude-project-guide/05-new-project.jpg)

建好后协调员会打招呼并建议几条 thread。第一句话建议先让它读你的旧资料，例如「我以前在 Code 里关于这个 App 聊过一个很长的对话，你先去读一下」，它会马上开一条 thread 去读。新项目会弹出一张卡片：最多 100 美金的初始用量（含自动设置）不计入你的额度，原指南里显示的有效期是 23 小时。

加资料的限制（官方）：在 claude.ai/code 或桌面 App 里上传，一次最多 1,000 个文件、2 GB，单个文件最大 480 MB；上传的文件夹和 Google Drive 文件夹合计最多 10 个；上传的是副本，本机改了要重新上传，遇到同名选 Replace。没有仓库也能用，thread 照样查资料、写文档，产出放在项目的 Context 页。

### 项目首页的三样东西

1. 中间的对话框是协调员：你所有的话都跟它说，它决定自己回答还是开 thread。
2. 右边冒出来的是 thread：每条有自己的记忆，做完会汇报；你也可以点进任何一条跳过协调员直接对话。
3. 一套共用的家当：右上角齿轮打开 Project settings，含项目说明、Memory、Library、GitHub 仓库、云端环境和已接好的 connectors，每条新 thread 自动带上。

![项目首页的协调员对话、侧栏和 thread 区域](/images/20261201-claude-project-guide/06-project-home.jpg)

右侧看板：Waiting on you 是在等你回答，优先处理；Working 是正在干活；下面是已停下来的。权限提示要在那条 thread 里回答，在协调员对话里说「可以」不一定能解除等待。

## 06 Project settings 逐页讲

右上角齿轮打开，左边 5 页：General、Memory、Environment、Usage、Debug access（Environment 见下一节）。

### General：目标、模型、暂停

- **Goal**：可以写得很长，写清要达到什么、做到什么程度算好，协调员每个决定都朝它走。
- **Coordinator model / effort**：负责沟通和派活，原指南的测试账号默认 Opus 5.5 + Low。觉得它听不懂你，就把 effort 调到 Medium。
- **Thread model / effort**：真正干活的 agent，原指南的测试账号默认 Opus 5.5 + Medium。官方文档写新项目 thread 默认是 Opus + high effort，以你设置里看到的为准。effort 越高越费额度，写文案、查资料可调低。
- **Auto-continue when usage limits reset**：打开则额度重置后自动接着干；怕它吃掉下一周期额度就关掉。

![General 设置中的 Goal、模型、effort 和项目控制按钮](/images/20261201-claude-project-guide/07-general-settings.jpg)

| 按钮                  | 做什么                                             | 能否撤回                                         |
| --------------------- | -------------------------------------------------- | ------------------------------------------------ |
| Pause project         | 所有在跑的 thread 一起停，不开新的，定时任务也不跑 | 点 Resume 继续                                   |
| Restart Claude        | 重启协调员，进行中的那一轮会被打断                 | 可以                                             |
| Archive project       | 从侧边栏消失，thread 和定时任务都停                | 在 Projects 页点 Unarchive                       |
| Delete（Danger zone） | 连同 thread、记忆、文件全部删掉                    | 删了回不来（已推到 GitHub 的代码和 PR 不受影响） |

建议：不用的先 Archive，别急着删。

> **官方更新**：官方设置参考把 Restart Claude 和 Pause 放在 Advanced 页，Archive 和 Delete 放在项目侧栏菜单里，原指南的截图里它们在 General 页，说明界面在变，以你账号里看到的为准。Continue threads automatically when usage limits reset 在 General 页，默认开启，续跑的活算进下一个用量窗口。Pause 会同时打断协调员和所有在跑的 thread，并阻止新 thread 和定时任务，点 Resume 后继续。

### Memory：员工手册 + 它自己的笔记

- **Project instructions**：发给每条新 thread 和协调员，最多 16,000 个字符。官方建议写：项目是做什么的；thread 做完怎么自查；哪些事必须先问你。
- 特别推荐抄进去的一句：

  > If you can't reach something you need, say exactly what's missing in your first message and stop. Don't substitute, mock, or guess.（缺什么第一句话说清楚然后停下，不要顶替、编造或瞎猜。）

- 升级过来的旧项目，原 instruction 原封不动放在这里，建议浓缩成更明确的 Goal 放到 General。
- **Auto memory**：每条云上 thread 开工先读索引 `MEMORY.md`，需要时再翻其他 memory files。说「把这个记住」它就记下，说错了可让它忘掉，或在此页直接编辑、删除。
- 改了说明只对新开的 thread 有效；和某个仓库有关的规矩（如怎么跑测试）写在该仓库的 `CLAUDE.md`，整个项目通用的才写在这里。thread 太长会自动压缩，真正不能忘的一定要写进记忆。

![Memory 设置中的项目说明、自动记忆和记忆文件](/images/20261201-claude-project-guide/08-memory-settings.jpg)

### Usage：钱花在哪里

能看到项目总 token、协调员占比和每条 thread 的占比。协调员也在花额度（要读每条汇报再决定下一步）。Projects credit 那一行就是新项目的启动额度。

![Usage 页的项目用量、协调员占比和各 thread 用量](/images/20261201-claude-project-guide/09-usage-settings.jpg)

### Debug access：让另一个 Project 来帮忙查

让另一个 Project 里的 Claude 只读本项目的对话和 thread，帮你排查问题，默认 7 天后失效，也可随时撤销（官方设置参考表里没有列这一页，内容来自原指南的账号截图）。用法：打开另一个项目，从地址栏复制链接，贴到 Project link，点 Add project。

![Debug access 页中的项目链接、授权期限和 Add project 按钮](/images/20261201-claude-project-guide/10-debug-access.jpg)

## 07 Environment：仓库 + 云端环境

每条 thread 都在云上一台单独的电脑里跑：好处是合上电脑照样干活，代价是看不到你电脑上的东西。官方原话：Cloud threads don't pick up anything from the Claude Code setup on your own machine（云上 thread 拿不到你本机 Claude Code 的任何设置）。所以 API key 这类存在本机、本来就不会传到 GitHub 的东西，云上也拿不到，要单独配。

### Project repositories（仓库）

点 Add，只选大部分活都要用的一两个仓库，其他的 thread 用到时会自己加。做的不是代码也没关系：没有仓库照样能查资料、写文档，产出会放进 Library。做营销、做内容的朋友可以跳过这一步。

### 配 Cloud environment（3 样东西）

在 Environment 页找到 Cloud environment，下拉选 Add cloud environment，起名字，然后设：

1. **Network access（能上哪些网）**：默认 Trusted，只能上常用网站。原指南中的 App 要连 Meta 广告后台、数据库和多个 AI 服务，所以选了 Full。如果你只接一两个工具，别全开，只加用得到的网址。
2. **Network secrets（放密钥的地方）**：存进去后连你自己也看不到（Values can't be viewed after saving），它要用时会自动带上。
3. **Setup script（开工前的准备清单）**：每条 thread 都在全新的云上电脑里开工，什么都没装。原指南的示例只写了一行 `npm install`，把 App 要用的零件装好。

![云端环境三项设置示意图](/images/20261201-claude-project-guide/11-cloud-environment-guide.jpg)

![Edit cloud environment 表单，展示网络访问、密钥、启动脚本和环境变量](/images/20261201-claude-project-guide/12-edit-cloud-environment.jpg)

> ⚠️ **原指南记录的一个坑**：同一窗口下面还有 Environment variables，第一次他们把 key 直接填在这里。官方文档写的是用这个环境的人都能读到这些值（Anyone who uses the environment can read the values）。key 一定放 Network secrets，不要放 Environment variables。

### 一定要用你电脑上的东西怎么办

例如几个 G 的素材文件夹，传上去不现实：在 Environment 页打开 Let Claude use your device，再把文件夹加进 Pre-approved folders。它只在需要时才用你这台电脑。

> **官方更新**：官方的说法是让协调员把某条 thread 改到你的电脑上跑，通过 Remote Control 连接。这样的 thread 会带上项目说明，但不带记忆文件；Team 和 Enterprise 要 Owner 先打开 Remote Control。

![Environment 设置中的云端环境、本机访问开关及预授权文件夹](/images/20261201-claude-project-guide/13-environment-settings.jpg)

### 云上能用哪些 skill

1. 你账号里打开的 skill：开一次，每条 thread 都能用。
2. Project 设置里加的插件。
3. 放在仓库 `.claude/skills` 文件夹里的 skill。

只装在你本机的 skill，云上看不到。要在云上用，就放进仓库或在账号里打开。

### 不会配？直接问这个 Project

协调员会单独开一条 thread 一步步教你，哪一步不会就截图问它。原指南给的提问模板：

> 我想让这个 Project 在云端也能工作，帮我做图片和视频（会用到 Google 的 API 和 Higgsfield 的 API）。
>
> 但我不知道应该怎么配置环境。
>
> 请一步一步指导我配置完成：Network access 要加哪些网址、哪些 key 放 Network secrets、Setup script 要写什么。
>
> 配好以后，开一条 thread 帮我测试一下环境能不能用。不要把任何 key 的值显示出来。

在原指南的实测中，测试 thread 发现数据库返回 402（流量用超了），这正是他们 App 前几天出问题的原因；接着说「把这个问题记住，然后修好，再测一遍」，它又开 thread 去修，还建了一个 Routine 等额度重置后再测一次。

## 08 日常使用：定时任务、额度与限制

### 定时任务与起步建议

Routines（定时任务）：在对话里说「每周一早上帮我做什么」或「到哪一天再测一次」，它就建一个 Routine，到点自己开 thread 做，建好的都在 Overview 的 Routines 里。

刚开始用的建议（官方也这么建议）：开 thread 之前先把计划给我看，一次最多开 2–3 条；等我确认再开工；发布、发信、花钱、删除、改权限之前一定先问我。

### 额度规则

1. 闲着不花钱：没有 thread 在跑也没有新消息时不花额度，Archive 的项目也不花。官方补充：定时任务、正在盯着的 pull request（CI 失败或有评审评论会唤醒 thread）、等额度重置的 thread，会把闲置项目重新叫醒；不想要就让那条 thread 别再盯 PR。
2. 一天最多 200 条新 thread（所有项目加起来的硬上限；这是原指南的说法，官方 Projects 文档里没查到，以界面提示为准）。
3. 老 thread 别乱叫醒：停了超过缓存有效期（原指南写的是一小时）再回去说话，它要把整条对话重新读一遍，比较费；新活宁可开新 thread。
4. 额度用完会自己等：thread 显示 Service is busy，重置后接着干；不想占用下一周期额度就在那条 thread 里点 Stop，或在 General 里关掉 Continue threads automatically when usage limits reset（对整个项目生效）。
5. 原指南的做法是，新项目先派一件小事，看一眼用量，再派一整批。

### Project 的 thread 与 Subagent 的区别

|                    | 谁是经理            | 帮手                                 | 用完以后         |
| ------------------ | ------------------- | ------------------------------------ | ---------------- |
| 普通会话           | 你自己              | 没有                                 | —                |
| Subagent（子代理） | 那个会话里的 Claude | 临时分身，做一条小支线，交个总结就走 | 清空             |
| Project 的 thread  | 协调员              | 一个个完整会话，都带着项目说明和记忆 | 项目不停就一直在 |

thread 里面照样可以再用 subagent，它们是一层套一层，不是谁替代谁。

### 使用限制

- 只能在网页、桌面 App 和手机 App 里用，终端里的 Claude Code、VS Code 扩展、JetBrains 插件没有。
- 云上 thread 在两次对话之间会休眠，偶尔恢复不了，会从仓库重新拉一份，没提交的改动可能丢，长活记得让它边做边提交。
- 一个 Project 现在只属于一个人，不能分享；thread 也只属于启动它的项目，不能挪到别的项目，两个项目不能合并。

## 09 踩过的坑与检查表

### 原指南记录的 6 个坑

1. 把 key 填进 Environment variables：用这个环境的人都能看到，要放 Network secrets。
2. 以为云上能用电脑里的设置：不能，云上拿不到本机 Claude Code 设置和 `.env` 文件，要单独配。
3. Network access 全开：只在确实需要时才开 Full；接一两个工具就只加用得到的网址。
4. 以为 Archive 只是这一页消失：其实 Chat、Cowork、Claude Code 三处都看不到（可 Unarchive）。
5. 一上来就开一堆 thread：多条并行更快花额度，协调员读汇报也在花，先 2–3 条。
6. 只装在本机的 skill 云上用不了：放进仓库的 `.claude/skills`，或在账号里打开。

### 检查表

- [ ] 旧项目：下个月不用的已 Archive，还在用的已 Upgrade
- [ ] 这个 Project 对应一个会一直有新活的长期目标
- [ ] Goal 写的是结果，不只是名字
- [ ] Context 只放大部分活都要用的资料
- [ ] Coordinator / Thread 的模型和 effort 已确认
- [ ] Project instructions 写了：项目做什么、怎么自查、哪些事先问你
- [ ] 抄了「缺什么就说清楚，然后停下来」那一句
- [ ] 要上云的：Network access 只开需要的，key 放在 Network secrets
- [ ] Setup script 写好了开工前要装的东西
- [ ] 新项目先派一件小事，看过 Usage 再派一整批
- [ ] Auto-continue 开还是关，想清楚了
- [ ] Waiting on you 那一栏已经处理
- [ ] 重要产出已存到正式的地方，不只留在 thread 里

### 今天就能做的 4 步

1. 打开 Projects，把下个月不会再用的旧项目全部 Archive，还在跑的点 Upgrade。
2. 给你最长期的那件事建一个 Project，第一句话让它先读你的旧资料。
3. 打开 Memory，写一份项目说明，把「缺什么就说清楚，然后停下来」抄进去。
4. 要接 API 的，把 key 放进 Network secrets，先派一件小事，看一眼用量，再派一整批。

别再把 Project 当成放资料的文件夹，把它当成项目经理：你说一句，它自己去分活、去盯进度。

## 彩蛋：用 Artifacts 做竞品爆款雷达

原指南展示了一个用最新的 Dashboard 配合 Claude Project 搭建的社交媒体竞品调研雷达。竞争对手一出爆款视频，雷达就把图片、视频拉到看板里，马上能让 AI 去学它是怎么做的。

![Claude Project 与 Dashboard 搭配使用的竞品调研雷达演示](/images/20261201-claude-project-guide/14-competitor-dashboard.jpg)

## 参考资料

本文参考 Daojie Marketing 的《新版 Claude Project 完整操作指南》，其中的操作案例、截图和实测数据来自原指南。2026 年 10 月核对时，新版 Projects 仍处于 Beta 阶段。原稿记录了 2026 年 12 月 1 日对 Anthropic 官方资料的复核，相关差异在文中标为「官方更新」。功能和入口以你账号中的界面为准。

### Anthropic 官方资料

- [Let Claude coordinate ongoing work with Projects](https://code.claude.com/docs/en/claude-projects)
- [Projects redesigned: from folder to conversation](https://claude.com/blog/projects-redesigned)
- [Claude Cowork and chat are one Claude](https://support.claude.com/en/articles/16761823-claude-cowork-and-chat-are-one-claude)
