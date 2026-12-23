<h1 align="center">Aiotto</h1>

<p align="center">
  Aiotto 是一个搭配 OpenAI Codex 使用的桌面软件，有 macOS 版和 Windows 版。<br />
  几个账号各剩多少额度，打开就能看到；DeepSeek、智谱、Kimi 等模型接进来以后，直接在 Codex 里选用。
</p>

<p align="center">
  <a href="https://github.com/ShawnZhuge/aiotto/releases/latest"><strong>下载最新版</strong></a>
  · <a href="#features">功能介绍</a>
  · <a href="#start">开始使用</a>
  · <a href="#faq">常见问题</a>
  · <a href="./README_EN.md">English</a>
</p>

<p align="center">
  <a href="https://github.com/ShawnZhuge/aiotto/releases/latest"><img alt="Release" src="https://img.shields.io/github/v/release/ShawnZhuge/aiotto?display_name=tag&label=Release" /></a>
  <a href="https://github.com/ShawnZhuge/aiotto/releases"><img alt="Downloads" src="https://img.shields.io/github/downloads/ShawnZhuge/aiotto/total?label=Downloads" /></a>
  <img alt="Platform" src="https://img.shields.io/badge/macOS-12%2B-black" />
  <img alt="Platform" src="https://img.shields.io/badge/Windows-10%2F11_x64-0078D4" />
  <img alt="License" src="https://img.shields.io/badge/License-Apache--2.0-blue" />
</p>

<p align="center">
  <img src="assets/readme-hero-routing.png" alt="Codex 的三条请求经由 Aiotto 分别发往智谱 GLM、Kimi 和 DeepSeek，右上角的桌面浮窗显示四个账号的剩余额度" width="1100" />
</p>

<p align="center"><sub>本页截图来自 v0.30.1，其中的账号、余额和用量都是示例数据。</sub></p>

<a id="features"></a>

## 功能介绍

### 账号与额度

把 Codex 账号都加进来，每个账号的 5 小时额度、每周额度和重置时间就会列在同一页上。剩下的额度能不能撑到重置，Aiotto 会按你最近的用量估算；撑不到的，会写明大约什么时候用完。

<p align="center">
  <img src="assets/readme-accounts-overview.jpg" alt="账号页，显示三个 Codex 账号的 5 小时额度、每周额度、剩余走势、本周期用量和重置卡" width="1100" />
</p>

<p align="center"><sub>账号页。图中开着隐私模式，邮箱和名称都打了码。</sub></p>

要换账号，点卡片上的「切换账号」，确认之后 Aiotto 会换好登录信息，并重新打开 Codex。当前账号的额度低于你设定的数值时，它会弹窗提醒，推荐一个余量更多的账号；你不确认，它就不会切换。

重置卡还剩几张、哪天到期，也写在账号卡片上。额度用完后，使用一张就能恢复；打开「自动使用」，Aiotto 会在卡快到期时，或者每周额度用完时替你使用。

账号可以从文件导入。Codex 的 auth.json、Aiotto 自己的备份，以及 New API、Sub2API、Cockpit Tools 导出的文件都能识别，导入前会先列出里面的账号，由你挑选。

### 第三方模型

添加供应商，再打开智能路由，第三方模型就会和官方模型一起出现在 Codex 的模型列表里。你选了哪个模型，请求就发往哪一家，不用自己改配置文件。聊到一半也可以换模型，兼容的消息和工具结果会保留下来，具体范围见[模型能力对照](#capabilities)。

<p align="center">
  <img src="assets/readme-providers-workspace.jpg" alt="供应商页，显示智能路由概况，以及各供应商近 30 天的请求情况、测速结果、请求占比、余额和默认模型" width="1100" />
</p>

<p align="center"><sub>供应商页。一根竖条代表一天，越高表示请求越多，颜色是当天的成功率。</sub></p>

Aiotto 预设了 30 多家供应商，DeepSeek、智谱 GLM、Kimi、阿里云百炼（通义千问）、MiniMax、火山方舟、小米 MiMo、SiliconFlow、OpenRouter、Anthropic、Gemini、Grok、Groq 和 Mistral 都在其中。填好 API Key，选好模型，就可以用了。没有预设的服务，只要兼容 OpenAI 或 Claude 协议，填上地址也能接入。

没有 ChatGPT 账号，可以打开「虚拟账号登录」，在 Codex 里使用自己接入的模型。官方模型仍然要用官方账号。

想知道哪家更稳定，看近 30 天的请求记录就大致有数了，上次测速、余额和默认模型也列在旁边。请求发出去以后，可以在「实时流向」里看它走到了哪一步；最近 24 小时的请求记在「请求历史」里，失败的会注明是哪个环节出了问题。

担心某一家临时出故障，可以把 2 到 8 个模型编成故障转移组，在 Codex 里像普通模型一样选用。如果首选模型还没输出内容就失败了，而且错误允许重试，Aiotto 会换下一个再试一次。目前只支持纯文本任务。

### 桌面浮窗

在「桌面显示」里打开浮窗，不用回到主窗口，也能看到各账号还剩多少额度。一个圆环对应一个账号，鼠标移上去，会显示重置时间等详细信息。

<p align="center">
  <img src="assets/readme-desktop-quota.png" alt="桌面浮窗，包括浅色、双环和小机器人三种横向样式，以及贴靠在屏幕右侧并展开详情的样式" width="1100" />
</p>

<p align="center"><sub>左边是三种横向样式，右边是贴在屏幕边缘、展开详情时的样子。</sub></p>

圆环中间可以放品牌图标，也可以放一个小机器人。小机器人有 18 种外形、8 种性格，额度用完时，嘴角会往下撇。

浮窗可以贴在屏幕边缘，也可以悬浮在桌面上，横排竖排都行。贴边时它会自动收起，有应用全屏时会隐藏。额度低于设定值，或者重置后恢复时，Aiotto 可以发系统通知。在 macOS 上，额度也能显示在菜单栏里。

### 用量统计

统计页记着你每天用了多少 Token，又用在了哪些模型上。可以按日期、模型或供应商来看，请求数、缓存命中率和输出速度也都有；要查某一次请求，页面下方有明细。

<p align="center">
  <img src="assets/readme-usage-report.png" alt="统计页，显示 Token 总量、请求数、API 等价估算、缓存命中率和输出速度，右下角为月度报告" width="1100" />
</p>

<p align="center"><sub>统计页，右下角是月报。</sub></p>

用量会按 API 价格折算成美元，各个模型的单价可以自己改。这个数字只供参考，不是实际账单。月报和年报可以导出成图片，模型和供应商的名称默认隐藏。

### 会话与存储

以前的会话可以按内容、目录或会话 ID 查找，找到后点「在终端继续」，就能接着往下聊。暂时用不到的先归档，以后还可以恢复。永久删除之前，Aiotto 会先备份。

存储页会列出哪些会话最占空间、哪些内容可以清理。活跃、置顶和正在运行的会话，以及最近 7 天更新过的会话，都不会出现在清理名单里。

### 其他功能

<p align="center">
  <img src="assets/readme-dashboard.png" alt="仪表盘，显示账号、供应商、会话和存储概况，以及当前额度、用量趋势、运行状态、模型速度和最近会话" width="1100" />
</p>

<p align="center"><sub>仪表盘，打开 Aiotto 最先看到的就是这一页。</sub></p>

| 功能 | 说明 |
| --- | --- |
| 仪表盘 | 额度、用量趋势、模型速度和最近的会话都在这一页。额度有电池、水球等 6 种样式可选。 |
| 鹈鹕测智 | 让账号画一只骑自行车的鹈鹕，从画出来的结果看模型的表现。可以选几个账号各画一张来比较，模型、思考强度和题目也都能换。测试会消耗真实额度。 |
| OpenAI 状态 | 查看官方服务现在是否正常、近 90 天的记录和故障的处理进展。服务出现异常或恢复时，可以收到通知。 |
| 额度预热 | 到了设定的时间，用指定的账号发一条很短的请求，并记下前后的额度窗口。那时 Aiotto 要在运行，电脑不能休眠。预热不会增加额度，也不保证额度窗口会变化。 |
| 精选增强 | 在 Codex 的回复下方显示这次用了多少 Token、缓存命中率是多少，默认关闭。 |
| Skills&nbsp;/&nbsp;MCP&nbsp;&nbsp;&nbsp; | 列出这台电脑上安装的 Skills 和 MCP，以及它们的来源和状态。 |
| 维护工具 | 诊断问题，清理数据，导出日志。Codex 没有响应时，也可以在这里重启或强制关闭它。 |

### 平台差异

大部分功能在两个系统上都有，不同之处如下。

| 项目 | macOS | Windows |
| --- | --- | --- |
| 菜单栏与托盘 | 在菜单栏显示额度，有 6 种图标样式 | 通过托盘图标打开或退出应用 |
| Google（Antigravity）账号 | 查看额度、切换账号 | 不支持 |
| 精选增强 | 支持 | 不支持 |

<a id="install"></a>

## 下载与安装

支持 macOS 12 Monterey 及以上版本（Apple 芯片和 Intel 芯片用同一个安装包），以及 Windows 10/11 x64。

### macOS

1. 在[最新发布页](https://github.com/ShawnZhuge/aiotto/releases/latest)下载文件名以 `_universal.dmg` 结尾的安装包。
2. 打开安装包，把 Aiotto 拖进「应用程序」文件夹。

首次打开可能出现系统安全提示。请先确认安装包是从本项目的 GitHub Release 下载的，再到 Finder 里右键点击 Aiotto，选择「打开」。如果还是打不开，在终端里执行：

```bash
xattr -cr /Applications/Aiotto.app
```

### Windows

1. 在[最新发布页](https://github.com/ShawnZhuge/aiotto/releases/latest)下载文件名以 `Windows-x64-Setup.exe` 结尾的安装程序。
2. 运行安装程序，按提示完成安装。

首次打开可能出现系统安全提示。如果被 Windows 拦下，点「更多信息」，核对应用名称和下载来源，确认无误后再继续运行。

<a id="start"></a>

## 开始使用

开始之前，请先安装 Codex 桌面端。

1. 在「账号管理」里点「添加账号」，到浏览器中完成 ChatGPT 官方登录。没有 ChatGPT 账号的话，跳过这一步。
2. 在「供应商管理」里点「添加连接」，选一个预设，填好 API Key，勾选要用的模型。
3. 打开同一页顶部的「Codex 智能路由」。Codex 会重启一次，之后就能在模型列表里选到刚接入的模型。如果没有登录 ChatGPT，Aiotto 会先询问你，得到同意后再临时启用虚拟账号。

只用官方模型的话，做完第一步就可以了。

> [!TIP]
> 智能路由打开时不能添加供应商。需要添加的话，先把它关掉，加好以后再打开。

<a id="faq"></a>

## 常见问题

### 额度不够时，会自动切换账号吗？

不会。Aiotto 会提醒你，并推荐一个余量更多的账号，你确认之后才会切换。

### 打开智能路由后，还能用官方模型吗？

可以。官方模型用的仍是你自己的账号和额度。第三方请求失败时，Aiotto 会告诉你原因，不会擅自改用官方额度。

### 没有 ChatGPT 账号可以用吗？

可以。打开「虚拟账号登录」，就能在 Codex 里使用自己接入的模型。这时模型列表里没有官方模型，生图等官方功能也需要官方账号。

### 手机上能用接入的模型吗？

可以。先按照 Codex 官方的步骤把手机和电脑配对，再用同一个 ChatGPT 账号在手机上操作电脑里的会话，模型列表里就会有你接入的第三方模型。使用期间，电脑和 Aiotto 都要开着。

### 关掉窗口后，Aiotto 为什么还在运行？

额度提醒和智能路由都要在后台工作，所以关掉窗口只是隐藏了主界面。想完全退出，请在 macOS 菜单栏或 Windows 托盘里选择「退出」。

<a id="privacy"></a>

### Aiotto 会上传哪些数据？

账号登录信息、API Key 和会话内容都存在你的电脑上，不会上传到项目服务器。模型请求由你的电脑直接发给所选的供应商。

Aiotto 会统计有多少台设备在使用，为此在启动时和运行期间（大约每 5 分钟一次）向项目服务器发送设备信息，包括随机生成的设备编号和校验密钥、操作系统及版本、处理器架构、应用版本和主机名。这项统计目前无法关闭。诊断信息只在你点击「发送诊断」之后才会上传，上传前会先脱敏。

<a id="capabilities"></a>

## 模型能力对照

读写文件、应用补丁、调用 MCP、识别图片、联网搜索，各家模型的支持程度不一样。下面的表格按三种协议和各家供应商整理了测试结果，数据截至 2026 年 9 月。供应商的服务时有调整，请以实际情况为准。

<details>
<summary>查看完整对照表</summary>

✅ 原样保留　🔄 转换后可用　⚠️ 有限制或未通过　⬜ 尚未确认　🚫 不提供

✅ 和 🔄 都能完成已验证的任务，区别在于请求是原样发给供应商，还是先由 Aiotto 转换成对方支持的格式，具体限制见备注。标着 ⚠️ 或 ⬜ 的能力，不能当作已经支持；⬜ 只是还没有确认，并不是不支持。查的时候，先找到自己用的厂商和套餐，再看对应的协议和各项能力。

### 三协议能力一览

官方账号和第三方供应商都可以使用 Responses 协议，但支持的能力有所不同，因此分作两列。

<table>
<thead>
<tr><th rowspan="2" scope="col">能力</th><th colspan="2" scope="colgroup">Responses</th><th rowspan="2" scope="col">Chat Completions</th><th rowspan="2" scope="col">Anthropic Messages</th></tr>
<tr><th scope="col">官方账号<br><sub>透传</sub></th><th scope="col">第三方接入</th></tr>
</thead>
<tbody>
<tr><th scope="row">文本对话</th><td>✅</td><td>✅</td><td>🔄</td><td>🔄</td></tr>
<tr><th scope="row">流式回答与结束状态</th><td>✅</td><td>✅</td><td>🔄</td><td>🔄</td></tr>
<tr><th scope="row">推理档位</th><td>✅<br><sub>视模型而定</sub></td><td>✅ / 🔄<br><sub>视型号而定</sub></td><td>🔄<br><sub>视型号而定</sub></td><td>🔄<br><sub>视型号而定</sub></td></tr>
<tr><th scope="row">函数调用与结果回传</th><td>✅</td><td>✅ / 🔄<br><sub>视型号而定</sub></td><td>🔄</td><td>🔄</td></tr>
<tr><th scope="row">多个工具并行调用</th><td>✅<br><sub>视模型而定</sub></td><td>✅ / 🔄<br><sub>部分型号</sub></td><td>🔄<br><sub>部分型号</sub></td><td>🔄<br><sub>部分型号</sub></td></tr>
<tr><th scope="row">Apply Patch 代码补丁</th><td>✅</td><td>✅ / 🔄<br><sub>部分型号</sub></td><td>🔄<br><sub>部分型号</sub></td><td>🔄<br><sub>部分型号</sub></td></tr>
<tr><th scope="row">工具分组<br><sub>Namespace</sub></th><td>✅</td><td>✅ / 🔄<br><sub>视型号而定</sub></td><td>🔄</td><td>🔄</td></tr>
<tr><th scope="row">动态工具发现<br><sub>Tool Search</sub></th><td>✅<br><sub>视入口而定</sub></td><td>✅ / 🔄<br><sub>部分型号</sub></td><td>⚠️<br><sub>视型号而定</sub></td><td>🔄<br><sub>部分型号</sub></td></tr>
<tr><th scope="row">JSON 回答</th><td>✅<br><sub>视模型而定</sub></td><td>✅<br><sub>限已验证型号</sub></td><td>🔄<br><sub>视型号而定</sub></td><td>🔄<br><sub>视型号而定</sub></td></tr>
<tr><th scope="row">严格结构化输出<br><sub>JSON Schema</sub></th><td>✅<br><sub>视模型而定</sub></td><td>⚠️<br><sub>视接入而定</sub></td><td>⚠️<br><sub>部分供应商会拒绝</sub></td><td>⚠️<br><sub>视接入而定</sub></td></tr>
<tr><th scope="row">图片理解</th><td>✅<br><sub>视模型而定</sub></td><td>✅<br><sub>限已验证型号</sub></td><td>🔄<br><sub>限已验证型号</sub></td><td>🔄<br><sub>限已验证型号</sub></td></tr>
<tr><th scope="row">PDF 直接输入</th><td>✅<br><sub>视入口而定</sub></td><td>⚠️<br><sub>部分接口通过</sub></td><td>🚫<br><sub>标准接口不支持</sub></td><td>⚠️<br><sub>部分转换接口通过</sub></td></tr>
<tr><th scope="row">联网搜索与来源引用</th><td>✅<br><sub>视服务而定</sub></td><td>✅ / 🔄<br><sub>视服务而定</sub></td><td>🔄<br><sub>视服务而定</sub></td><td>🔄<br><sub>视服务而定</sub></td></tr>
<tr><th scope="row">同模型多轮对话</th><td>✅</td><td>✅ / 🔄</td><td>🔄</td><td>🔄</td></tr>
<tr><th scope="row">更换模型后的可见历史</th><td>✅<br><sub>官方模型之间</sub></td><td>🔄</td><td>🔄</td><td>🔄</td></tr>
<tr><th scope="row">私有推理与加密状态</th><td>✅<br><sub>限同一模型内</sub></td><td>⚠️<br><sub>仅限已测接入</sub></td><td>🚫<br><sub>不能跨协议迁移</sub></td><td>⚠️<br><sub>仅限已测接入</sub></td></tr>
<tr><th scope="row">取消后继续与错误回传</th><td>✅</td><td>✅ / 🔄<br><sub>视型号而定</sub></td><td>🔄<br><sub>视型号而定</sub></td><td>🔄<br><sub>视型号而定</sub></td></tr>
<tr><th scope="row">Token / 缓存用量回传</th><td>✅<br><sub>以返回值为准</sub></td><td>✅ / 🔄<br><sub>以返回值为准</sub></td><td>🔄<br><sub>以返回值为准</sub></td><td>🔄<br><sub>以返回值为准</sub></td></tr>
<tr><th scope="row">官方生图 / 编辑入口</th><td>✅<br><sub>独立服务</sub></td><td>🚫</td><td>🚫</td><td>🚫</td></tr>
<tr><th scope="row">官方实时语音入口</th><td>⚠️<br><sub>服务受限</sub></td><td>🚫</td><td>🚫</td><td>🚫</td></tr>
</tbody>
</table>

官方账号的请求会原样透传，实际能用哪些能力，还取决于账号权益、Codex 的入口和当时的服务状态。第三方各列只反映已经适配的范围，并不代表所有型号都支持；同一型号经由不同的供应商接入，结果也可能不同。能输出 JSON，不等于支持严格的 JSON Schema；能上传图片，也不等于模型看得懂图片。

<details>
<summary>桌面工具、协作与扩展能力</summary>

这些能力由 Codex 或已连接的工具执行，Aiotto 负责传递调用、结果和任务上下文。它们需要 Codex 提供相应的入口、权限和服务，并不是模型服务端自带的工具。

<table>
<thead>
<tr><th rowspan="2" scope="col">能力</th><th colspan="2" scope="colgroup">Responses</th><th rowspan="2" scope="col">Chat Completions</th><th rowspan="2" scope="col">Anthropic Messages</th></tr>
<tr><th scope="col">官方账号<br><sub>透传</sub></th><th scope="col">第三方接入</th></tr>
</thead>
<tbody>
<tr><th scope="row">本地文件读取、代码检索与 Shell</th><td>✅</td><td>✅ / 🔄</td><td>🔄</td><td>🔄</td></tr>
<tr><th scope="row">Skills 与项目规则读取</th><td>✅</td><td>✅ / 🔄<br><sub>部分型号</sub></td><td>🔄<br><sub>部分型号</sub></td><td>🔄<br><sub>部分型号</sub></td></tr>
<tr><th scope="row">MCP / 插件工具调用</th><td>✅<br><sub>视连接而定</sub></td><td>✅ / 🔄<br><sub>部分型号</sub></td><td>🔄<br><sub>部分型号</sub></td><td>🔄<br><sub>部分型号</sub></td></tr>
<tr><th scope="row">浏览器打开网页、读取与截图</th><td>✅<br><sub>视入口而定</sub></td><td>✅ / 🔄<br><sub>部分型号</sub></td><td>🔄<br><sub>部分型号</sub></td><td>🔄<br><sub>部分型号</sub></td></tr>
<tr><th scope="row">电脑操作（计算器等）</th><td>✅<br><sub>视入口而定</sub></td><td>✅ / 🔄<br><sub>部分型号</sub></td><td>🔄<br><sub>部分型号</sub></td><td>⚠️<br><sub>视型号而定</sub></td></tr>
<tr><th scope="row">网站工具<br><sub>WebMCP</sub></th><td>✅<br><sub>视入口而定</sub></td><td>✅ / 🔄<br><sub>部分型号</sub></td><td>🔄<br><sub>部分型号</sub></td><td>⚠️<br><sub>视型号而定</sub></td></tr>
<tr><th scope="row">子任务的创建、等待与结果返回</th><td>✅</td><td>🔄<br><sub>部分型号</sub></td><td>🔄<br><sub>部分型号</sub></td><td>🔄<br><sub>部分型号</sub></td></tr>
<tr><th scope="row">终端（PTY）中断与恢复</th><td>✅</td><td>✅ / 🔄<br><sub>部分型号</sub></td><td>🔄<br><sub>部分型号</sub></td><td>⚠️<br><sub>视型号而定</sub></td></tr>
<tr><th scope="row">只读代码审查</th><td>✅</td><td>✅ / 🔄<br><sub>部分型号</sub></td><td>🔄<br><sub>部分型号</sub></td><td>🔄<br><sub>部分型号</sub></td></tr>
<tr><th scope="row">Goal 持续任务</th><td>✅<br><sub>视入口而定</sub></td><td>⚠️<br><sub>部分流程已验证</sub></td><td>⚠️<br><sub>部分流程已验证</sub></td><td>⚠️<br><sub>部分流程已验证</sub></td></tr>
<tr><th scope="row">自动任务的创建与定时执行</th><td>✅<br><sub>视入口而定</sub></td><td>⬜<br><sub>定时执行未确认</sub></td><td>⚠️<br><sub>仅验证了创建</sub></td><td>⚠️<br><sub>定时执行未确认</sub></td></tr>
<tr><th scope="row">审批、沙箱与拒绝处理</th><td>✅<br><sub>视策略而定</sub></td><td>⚠️<br><sub>视具体任务而定</sub></td><td>⚠️<br><sub>视具体任务而定</sub></td><td>⚠️<br><sub>视具体任务而定</sub></td></tr>
<tr><th scope="row">Plan / Worktree 界面入口</th><td>✅<br><sub>视版本而定</sub></td><td>⬜<br><sub>未逐一确认</sub></td><td>⬜<br><sub>未逐一确认</sub></td><td>⬜<br><sub>未逐一确认</sub></td></tr>
<tr><th scope="row">Memory / Hooks</th><td>✅<br><sub>视配置而定</sub></td><td>⬜<br><sub>未逐一确认</sub></td><td>⬜<br><sub>未逐一确认</sub></td><td>⬜<br><sub>未逐一确认</sub></td></tr>
<tr><th scope="row">生成文件与预览</th><td>✅<br><sub>视入口而定</sub></td><td>⚠️<br><sub>不一定能预览</sub></td><td>⚠️<br><sub>不一定能预览</sub></td><td>⚠️<br><sub>不一定能预览</sub></td></tr>
<tr><th scope="row">供应商托管的服务<br><sub>File Search、Remote MCP<br>Code Execution</sub></th><td>✅<br><sub>视入口而定</sub></td><td>⬜<br><sub>视供应商而定</sub></td><td>🚫<br><sub>没有对应的转换</sub></td><td>🚫<br><sub>没有对应的转换</sub></td></tr>
</tbody>
</table>

本地文件搜索、已连接的 MCP 和 Shell，与供应商托管的同类服务是两回事；标为 🚫 的能力，仍有可能借助独立工具完成。自动任务显示了预览卡片，不代表任务已经创建，更不代表已经按时执行。

</details>

### 按厂商查看能力

同一厂商的不同套餐或 API 分行列出。表中的 Chat 指 Chat Completions，Messages 指 Anthropic Messages；带编号的标记附有使用条件，可在下方的型号表中查到。排列顺序不代表能力高低。

<table id="provider-capability-matrix">
<thead><tr><th>厂商</th><th>接入</th><th>文件</th><th>补丁</th><th>MCP</th><th>子任务</th><th>图片</th><th>续聊</th></tr></thead>
<tbody><tr><th colspan="8">中国厂商</th></tr></tbody>
<tbody>
<tr><th scope="rowgroup" rowspan="2"><strong>DeepSeek</strong></th><td>API <sup><a href="#provider-scope-1" aria-label="查看适用范围 1">1</a></sup><br><sub>Chat</sub></td><td>🔄</td><td>🔄</td><td>🔄</td><td>⚠️<sup><a href="#provider-scope-1">1</a></sup></td><td>🚫<sup><a href="#provider-scope-1">1</a></sup></td><td>🔄</td></tr>
<tr><td>API <sup><a href="#provider-scope-2" aria-label="查看适用范围 2">2</a></sup><br><sub>Responses</sub></td><td>🔄<sup><a href="#provider-scope-2">2</a></sup></td><td>🔄</td><td>⚠️<sup><a href="#provider-scope-2">2</a></sup></td><td>⚠️<sup><a href="#provider-scope-2">2</a></sup></td><td>🚫<sup><a href="#provider-scope-2">2</a></sup></td><td>🔄</td></tr>
</tbody>
<tbody>
<tr><th scope="rowgroup" rowspan="2"><strong>阿里千问</strong></th><td>Token Plan <sup><a href="#provider-scope-3" aria-label="查看适用范围 3">3</a></sup><br><sub>Responses</sub></td><td>🔄<sup><a href="#provider-scope-3">3</a></sup></td><td>🔄</td><td>⬜</td><td>⬜</td><td>✅<sup><a href="#provider-scope-3">3</a></sup></td><td>🔄<sup><a href="#provider-scope-3">3</a></sup></td></tr>
<tr><td>第三方 API <sup><a href="#provider-scope-4" aria-label="查看适用范围 4">4</a></sup><br><sub>Responses</sub></td><td>⚠️<sup><a href="#provider-scope-4">4</a></sup></td><td>⚠️<sup><a href="#provider-scope-4">4</a></sup></td><td>⬜</td><td>⬜</td><td>⚠️<sup><a href="#provider-scope-4">4</a></sup></td><td>⚠️<sup><a href="#provider-scope-4">4</a></sup></td></tr>
</tbody>
<tbody>
<tr><th scope="rowgroup" rowspan="1"><strong>智谱</strong></th><td>Coding Plan <sup><a href="#provider-scope-5" aria-label="查看适用范围 5">5</a></sup><br><sub>Responses</sub></td><td>✅</td><td>✅</td><td>✅</td><td>⚠️<sup><a href="#provider-scope-5">5</a></sup></td><td>⚠️<sup><a href="#provider-scope-5">5</a></sup></td><td>✅</td></tr>
</tbody>
<tbody>
<tr><th scope="rowgroup" rowspan="1"><strong>月之暗面</strong></th><td>API <sup><a href="#provider-scope-6" aria-label="查看适用范围 6">6</a></sup><br><sub>Responses</sub></td><td>🔄</td><td>🔄</td><td>🔄</td><td>⚠️<sup><a href="#provider-scope-6">6</a></sup></td><td>✅<sup><a href="#provider-scope-6">6</a></sup></td><td>🔄</td></tr>
</tbody>
<tbody>
<tr><th scope="rowgroup" rowspan="1"><strong>小米</strong></th><td>Token Plan <sup><a href="#provider-scope-7" aria-label="查看适用范围 7">7</a></sup><br><sub>Responses</sub></td><td>🔄</td><td>⬜<sup><a href="#provider-scope-7">7</a></sup></td><td>🔄</td><td>⚠️<sup><a href="#provider-scope-7">7</a></sup></td><td>⚠️<sup><a href="#provider-scope-7">7</a></sup></td><td>🔄</td></tr>
</tbody>
<tbody>
<tr><th scope="rowgroup" rowspan="1"><strong>MiniMax</strong></th><td>Token Plan <sup><a href="#provider-scope-8" aria-label="查看适用范围 8">8</a></sup><br><sub>Messages</sub></td><td>🔄</td><td>🔄</td><td>🔄<sup><a href="#provider-scope-8">8</a></sup></td><td>⚠️<sup><a href="#provider-scope-8">8</a></sup></td><td>🔄<sup><a href="#provider-scope-8">8</a></sup></td><td>🔄</td></tr>
</tbody>
<tbody>
<tr><th scope="rowgroup" rowspan="1"><strong>火山引擎</strong></th><td>Coding Plan <sup><a href="#provider-scope-9" aria-label="查看适用范围 9">9</a></sup><br><sub>Responses</sub></td><td>🔄</td><td>⚠️<sup><a href="#provider-scope-9">9</a></sup></td><td>🔄<sup><a href="#provider-scope-9">9</a></sup></td><td>⚠️<sup><a href="#provider-scope-9">9</a></sup></td><td>⬜<sup><a href="#provider-scope-9">9</a></sup></td><td>🔄</td></tr>
</tbody>
<tbody><tr><th colspan="8">美国厂商</th></tr></tbody>
<tbody>
<tr><th scope="rowgroup" rowspan="2"><strong>OpenAI</strong></th><td>官方账号 <sup><a href="#provider-scope-10" aria-label="查看适用范围 10">10</a></sup><br><sub>Responses</sub></td><td>✅</td><td>✅</td><td>✅<sup><a href="#provider-scope-10">10</a></sup></td><td>✅</td><td>✅<sup><a href="#provider-scope-10">10</a></sup></td><td>✅</td></tr>
<tr><td>第三方 API <sup><a href="#provider-scope-11" aria-label="查看适用范围 11">11</a></sup><br><sub>Responses</sub></td><td>✅</td><td>⬜<sup><a href="#provider-scope-11">11</a></sup></td><td>✅</td><td>⚠️<sup><a href="#provider-scope-11">11</a></sup></td><td>✅<sup><a href="#provider-scope-11">11</a></sup></td><td>✅</td></tr>
</tbody>
<tbody>
<tr><th scope="rowgroup" rowspan="1"><strong>Anthropic</strong></th><td>第三方 API <sup><a href="#provider-scope-12" aria-label="查看适用范围 12">12</a></sup><br><sub>Messages</sub></td><td>🔄</td><td>🔄</td><td>⚠️<sup><a href="#provider-scope-12">12</a></sup></td><td>⚠️<sup><a href="#provider-scope-12">12</a></sup></td><td>🔄<sup><a href="#provider-scope-12">12</a></sup></td><td>🔄</td></tr>
</tbody>
<tbody>
<tr><th scope="rowgroup" rowspan="1"><strong>Google</strong></th><td>第三方 API <sup><a href="#provider-scope-13" aria-label="查看适用范围 13">13</a></sup><br><sub>Messages</sub></td><td>🔄<sup><a href="#provider-scope-13">13</a></sup></td><td>⚠️<sup><a href="#provider-scope-13">13</a></sup></td><td>⚠️<sup><a href="#provider-scope-13">13</a></sup></td><td>⚠️<sup><a href="#provider-scope-13">13</a></sup></td><td>🔄<sup><a href="#provider-scope-13">13</a></sup></td><td>🔄<sup><a href="#provider-scope-13">13</a></sup></td></tr>
</tbody>
<tbody>
<tr><th scope="rowgroup" rowspan="1"><strong>xAI</strong></th><td>第三方 API <sup><a href="#provider-scope-14" aria-label="查看适用范围 14">14</a></sup><br><sub>Responses</sub></td><td>✅</td><td>⚠️<sup><a href="#provider-scope-14">14</a></sup></td><td>⚠️<sup><a href="#provider-scope-14">14</a></sup></td><td>⚠️<sup><a href="#provider-scope-14">14</a></sup></td><td>✅<sup><a href="#provider-scope-14">14</a></sup></td><td>✅</td></tr>
</tbody>
<tbody><tr><th colspan="8">接入平台</th></tr></tbody>
<tbody>
<tr><th scope="rowgroup" rowspan="1"><strong>CommandCode</strong><br><small>接入平台</small></th><td>API <sup><a href="#provider-scope-15" aria-label="查看适用范围 15">15</a></sup><br><sub>Chat</sub></td><td>🔄</td><td>🔄</td><td>⬜</td><td>⬜</td><td>🔄<sup><a href="#provider-scope-15">15</a></sup></td><td>🔄<sup><a href="#provider-scope-15">15</a></sup></td></tr>
</tbody>
<tbody>
<tr><th scope="rowgroup" rowspan="1"><strong>opencode</strong><br><small>接入平台</small></th><td>API <sup><a href="#provider-scope-16" aria-label="查看适用范围 16">16</a></sup><br><sub>Messages</sub></td><td>🔄</td><td>🔄</td><td>🔄</td><td>🔄</td><td>⬜<sup><a href="#provider-scope-16">16</a></sup></td><td>🔄<sup><a href="#provider-scope-16">16</a></sup></td></tr>
</tbody>
</table>

<details>
<summary>更多能力对照</summary>

**工具与桌面操作**

<table id="provider-tools-matrix">
<thead><tr><th>厂商</th><th>接入</th><th>Skills</th><th>浏览器</th><th>电脑操作</th><th>审查</th></tr></thead>
<tbody><tr><th colspan="6">中国厂商</th></tr></tbody>
<tbody>
<tr><th scope="rowgroup" rowspan="2"><strong>DeepSeek</strong></th><td>API <sup><a href="#provider-scope-1" aria-label="查看适用范围 1">1</a></sup><br><sub>Chat</sub></td><td>🔄</td><td>⚠️<br><sub>部分通过</sub></td><td>🔄</td><td>🔄</td></tr>
<tr><td>API <sup><a href="#provider-scope-2" aria-label="查看适用范围 2">2</a></sup><br><sub>Responses</sub></td><td>🔄</td><td>⚠️<br><sub>部分通过</sub></td><td>🔄</td><td>🔄</td></tr>
</tbody>
<tbody>
<tr><th scope="rowgroup" rowspan="2"><strong>阿里千问</strong></th><td>Token Plan <sup><a href="#provider-scope-3" aria-label="查看适用范围 3">3</a></sup><br><sub>Responses</sub></td><td>🔄</td><td>⬜</td><td>⬜</td><td>⬜</td></tr>
<tr><td>第三方 API <sup><a href="#provider-scope-4" aria-label="查看适用范围 4">4</a></sup><br><sub>Responses</sub></td><td>⬜</td><td>⬜</td><td>⬜</td><td>⬜</td></tr>
</tbody>
<tbody>
<tr><th scope="rowgroup" rowspan="1"><strong>智谱</strong></th><td>Coding Plan <sup><a href="#provider-scope-5" aria-label="查看适用范围 5">5</a></sup><br><sub>Responses</sub></td><td>✅</td><td>⬜</td><td>⚠️<br><sub>未通过</sub></td><td>✅</td></tr>
</tbody>
<tbody>
<tr><th scope="rowgroup" rowspan="1"><strong>月之暗面</strong></th><td>API <sup><a href="#provider-scope-6" aria-label="查看适用范围 6">6</a></sup><br><sub>Responses</sub></td><td>🔄</td><td>🔄</td><td>⚠️<br><sub>未通过</sub></td><td>⚠️<br><sub>未通过</sub></td></tr>
</tbody>
<tbody>
<tr><th scope="rowgroup" rowspan="1"><strong>小米</strong></th><td>Token Plan <sup><a href="#provider-scope-7" aria-label="查看适用范围 7">7</a></sup><br><sub>Responses</sub></td><td>🔄</td><td>⚠️<br><sub>未通过</sub></td><td>⚠️<br><sub>未通过</sub></td><td>🔄</td></tr>
</tbody>
<tbody>
<tr><th scope="rowgroup" rowspan="1"><strong>MiniMax</strong></th><td>Token Plan <sup><a href="#provider-scope-8" aria-label="查看适用范围 8">8</a></sup><br><sub>Messages</sub></td><td>🔄</td><td>🔄</td><td>⚠️<br><sub>部分通过</sub></td><td>⚠️<br><sub>未通过</sub></td></tr>
</tbody>
<tbody>
<tr><th scope="rowgroup" rowspan="1"><strong>火山引擎</strong></th><td>Coding Plan <sup><a href="#provider-scope-9" aria-label="查看适用范围 9">9</a></sup><br><sub>Responses</sub></td><td>🔄</td><td>⬜</td><td>🔄</td><td>⚠️<br><sub>部分通过</sub></td></tr>
</tbody>
<tbody><tr><th colspan="6">美国厂商</th></tr></tbody>
<tbody>
<tr><th scope="rowgroup" rowspan="2"><strong>OpenAI</strong></th><td>官方账号 <sup><a href="#provider-scope-10" aria-label="查看适用范围 10">10</a></sup><br><sub>Responses</sub></td><td>✅</td><td>✅<br><sub>视入口而定</sub></td><td>✅<br><sub>视入口而定</sub></td><td>✅</td></tr>
<tr><td>第三方 API <sup><a href="#provider-scope-11" aria-label="查看适用范围 11">11</a></sup><br><sub>Responses</sub></td><td>✅</td><td>✅</td><td>✅</td><td>✅</td></tr>
</tbody>
<tbody>
<tr><th scope="rowgroup" rowspan="1"><strong>Anthropic</strong></th><td>第三方 API <sup><a href="#provider-scope-12" aria-label="查看适用范围 12">12</a></sup><br><sub>Messages</sub></td><td>🔄</td><td>🔄</td><td>⚠️<br><sub>部分通过</sub></td><td>⚠️<br><sub>未通过</sub></td></tr>
</tbody>
<tbody>
<tr><th scope="rowgroup" rowspan="1"><strong>Google</strong></th><td>第三方 API <sup><a href="#provider-scope-13" aria-label="查看适用范围 13">13</a></sup><br><sub>Messages</sub></td><td>🔄<br><sub>历史记录</sub></td><td>🔄<br><sub>历史记录</sub></td><td>⬜</td><td>🔄<br><sub>历史记录</sub></td></tr>
</tbody>
<tbody>
<tr><th scope="rowgroup" rowspan="1"><strong>xAI</strong></th><td>第三方 API <sup><a href="#provider-scope-14" aria-label="查看适用范围 14">14</a></sup><br><sub>Responses</sub></td><td>⚠️<br><sub>有限制</sub></td><td>✅</td><td>✅</td><td>✅</td></tr>
</tbody>
<tbody><tr><th colspan="6">接入平台</th></tr></tbody>
<tbody>
<tr><th scope="rowgroup" rowspan="1"><strong>CommandCode</strong><br><small>接入平台</small></th><td>API <sup><a href="#provider-scope-15" aria-label="查看适用范围 15">15</a></sup><br><sub>Chat</sub></td><td>🔄</td><td>🔄</td><td>🔄</td><td>⬜</td></tr>
</tbody>
<tbody>
<tr><th scope="rowgroup" rowspan="1"><strong>opencode</strong><br><small>接入平台</small></th><td>API <sup><a href="#provider-scope-16" aria-label="查看适用范围 16">16</a></sup><br><sub>Messages</sub></td><td>🔄</td><td>⬜</td><td>⬜</td><td>⬜</td></tr>
</tbody>
</table>

**网站工具、推理、PDF 与搜索**

<table id="provider-media-matrix">
<thead><tr><th>厂商</th><th>接入</th><th>网站工具</th><th>推理</th><th>PDF</th><th>搜索</th></tr></thead>
<tbody><tr><th colspan="6">中国厂商</th></tr></tbody>
<tbody>
<tr><th scope="rowgroup" rowspan="2"><strong>DeepSeek</strong></th><td>API <sup><a href="#provider-scope-1" aria-label="查看适用范围 1">1</a></sup><br><sub>Chat</sub></td><td>🔄</td><td>🔄<br><sub>仅接口</sub></td><td>🚫<br><sub>标准接口不支持</sub></td><td>⬜<br><sub>使用未确认</sub></td></tr>
<tr><td>API <sup><a href="#provider-scope-2" aria-label="查看适用范围 2">2</a></sup><br><sub>Responses</sub></td><td>🔄</td><td>⬜<br><sub>各档位未分别验证</sub></td><td>⚠️<br><sub>未确认可用</sub></td><td>⬜<br><sub>使用未确认</sub></td></tr>
</tbody>
<tbody>
<tr><th scope="rowgroup" rowspan="2"><strong>阿里千问</strong></th><td>Token Plan <sup><a href="#provider-scope-3" aria-label="查看适用范围 3">3</a></sup><br><sub>Responses</sub></td><td>⬜</td><td>⬜<br><sub>各档位未分别验证</sub></td><td>⬜</td><td>⬜</td></tr>
<tr><td>第三方 API <sup><a href="#provider-scope-4" aria-label="查看适用范围 4">4</a></sup><br><sub>Responses</sub></td><td>⬜</td><td>⚠️<br><sub>接口曾通过，后来受阻</sub></td><td>⚠️<br><sub>未通过</sub></td><td>⬜</td></tr>
</tbody>
<tbody>
<tr><th scope="rowgroup" rowspan="1"><strong>智谱</strong></th><td>Coding Plan <sup><a href="#provider-scope-5" aria-label="查看适用范围 5">5</a></sup><br><sub>Responses</sub></td><td>⚠️<br><sub>未通过</sub></td><td>✅<br><sub>仅接口</sub></td><td>⚠️<br><sub>内容识别未通过</sub></td><td>⬜<br><sub>使用未确认</sub></td></tr>
</tbody>
<tbody>
<tr><th scope="rowgroup" rowspan="1"><strong>月之暗面</strong></th><td>API <sup><a href="#provider-scope-6" aria-label="查看适用范围 6">6</a></sup><br><sub>Responses</sub></td><td>🔄</td><td>✅<br><sub>仅接口</sub></td><td>⚠️<br><sub>供应商拒绝</sub></td><td>⬜</td></tr>
</tbody>
<tbody>
<tr><th scope="rowgroup" rowspan="1"><strong>小米</strong></th><td>Token Plan <sup><a href="#provider-scope-7" aria-label="查看适用范围 7">7</a></sup><br><sub>Responses</sub></td><td>🔄</td><td>✅<br><sub>仅接口</sub></td><td>⚠️<br><sub>供应商拒绝</sub></td><td>⬜</td></tr>
</tbody>
<tbody>
<tr><th scope="rowgroup" rowspan="1"><strong>MiniMax</strong></th><td>Token Plan <sup><a href="#provider-scope-8" aria-label="查看适用范围 8">8</a></sup><br><sub>Messages</sub></td><td>⚠️<br><sub>部分通过</sub></td><td>⚠️<br><sub>high 通过，none 有偏差</sub></td><td>🔄<br><sub>仅接口</sub></td><td>⬜</td></tr>
</tbody>
<tbody>
<tr><th scope="rowgroup" rowspan="1"><strong>火山引擎</strong></th><td>Coding Plan <sup><a href="#provider-scope-9" aria-label="查看适用范围 9">9</a></sup><br><sub>Responses</sub></td><td>🔄</td><td>✅<br><sub>仅接口，实际档位未确认</sub></td><td>✅<br><sub>仅接口</sub></td><td>⬜</td></tr>
</tbody>
<tbody><tr><th colspan="6">美国厂商</th></tr></tbody>
<tbody>
<tr><th scope="rowgroup" rowspan="2"><strong>OpenAI</strong></th><td>官方账号 <sup><a href="#provider-scope-10" aria-label="查看适用范围 10">10</a></sup><br><sub>Responses</sub></td><td>✅<br><sub>视入口而定</sub></td><td>✅<br><sub>视模型而定</sub></td><td>✅<br><sub>视入口而定</sub></td><td>✅<br><sub>视服务而定</sub></td></tr>
<tr><td>第三方 API <sup><a href="#provider-scope-11" aria-label="查看适用范围 11">11</a></sup><br><sub>Responses</sub></td><td>⚠️<br><sub>部分通过</sub></td><td>⚠️<br><sub>高档位有偏差</sub></td><td>✅<br><sub>仅接口</sub></td><td>⬜<br><sub>使用未确认</sub></td></tr>
</tbody>
<tbody>
<tr><th scope="rowgroup" rowspan="1"><strong>Anthropic</strong></th><td>第三方 API <sup><a href="#provider-scope-12" aria-label="查看适用范围 12">12</a></sup><br><sub>Messages</sub></td><td>⚠️<br><sub>未通过</sub></td><td>🔄<br><sub>经接口转换</sub></td><td>🔄<br><sub>仅接口</sub></td><td>🔄<br><sub>搜索流程已测，视网关而定</sub></td></tr>
</tbody>
<tbody>
<tr><th scope="rowgroup" rowspan="1"><strong>Google</strong></th><td>第三方 API <sup><a href="#provider-scope-13" aria-label="查看适用范围 13">13</a></sup><br><sub>Messages</sub></td><td>⬜</td><td>🔄<br><sub>仅接口，网关受限</sub></td><td>⚠️<br><sub>内容识别未通过</sub></td><td>⬜</td></tr>
</tbody>
<tbody>
<tr><th scope="rowgroup" rowspan="1"><strong>xAI</strong></th><td>第三方 API <sup><a href="#provider-scope-14" aria-label="查看适用范围 14">14</a></sup><br><sub>Responses</sub></td><td>⚠️<br><sub>部分通过</sub></td><td>✅<br><sub>仅接口</sub></td><td>⚠️<br><sub>供应商拒绝</sub></td><td>⚠️<br><sub>视网关和搜索方式而定</sub></td></tr>
</tbody>
<tbody><tr><th colspan="6">接入平台</th></tr></tbody>
<tbody>
<tr><th scope="rowgroup" rowspan="1"><strong>CommandCode</strong><br><small>接入平台</small></th><td>API <sup><a href="#provider-scope-15" aria-label="查看适用范围 15">15</a></sup><br><sub>Chat</sub></td><td>⬜</td><td>⬜<br><sub>各档位未分别验证</sub></td><td>🚫<br><sub>标准接口不支持</sub></td><td>⬜</td></tr>
</tbody>
<tbody>
<tr><th scope="rowgroup" rowspan="1"><strong>opencode</strong><br><small>接入平台</small></th><td>API <sup><a href="#provider-scope-16" aria-label="查看适用范围 16">16</a></sup><br><sub>Messages</sub></td><td>⬜</td><td>⬜<br><sub>各档位未分别验证</sub></td><td>⬜</td><td>🔄<br><sub>由独立搜索服务完成</sub></td></tr>
</tbody>
</table>

</details>

**已验证型号与使用条件**

编号与上方表格中的标记对应。测试结果只适用于所列型号和当时的平台，不代表该厂商的其他型号。「仅接口」表示只验证了 API 请求，没有走完整的桌面流程；「历史记录」表示过去曾经通过，不保证现在仍然可用。

<table id="provider-scope-table">
<thead><tr><th nowrap>编号</th><th>厂商 / 接入</th><th>已验证型号</th><th>使用条件</th></tr></thead>
<tbody><tr><th colspan="4">中国厂商</th></tr></tbody>
<tbody>
<tr id="provider-scope-1"><td>1</td><td><strong>DeepSeek</strong><br>API<br><sub>Chat Completions</sub></td><td><code>deepseek-v4-pro</code></td><td>子任务部分通过。所测型号为纯文本模型，不支持图片。</td></tr>
<tr id="provider-scope-2"><td>2</td><td><strong>DeepSeek</strong><br>API<br><sub>Responses</sub></td><td><code>deepseek-v4-pro</code></td><td>文件操作经工具转换完成；不同 MCP 的工具和认证方式存在差异；子任务部分通过。所测型号为纯文本模型，不支持图片。</td></tr>
<tr id="provider-scope-3"><td>3</td><td><strong>阿里千问</strong><br>Token Plan<br><sub>Responses</sub></td><td><code>qwen3.8-flash</code></td><td>Token Plan 与第三方 API 分开判断，第三方网关拒绝请求的记录不适用于 Token Plan。文件操作经工具转换完成；图片在桌面端读取成功；续聊测试的是中途更换模型的情形。</td></tr>
<tr id="provider-scope-4"><td>4</td><td><strong>阿里千问</strong><br>第三方 API<br><sub>Responses</sub></td><td><code>qwen3.7-plus</code></td><td>文件、补丁和续聊在供应商一侧受阻；图片的接口测试曾经通过，后来也受阻。</td></tr>
<tr id="provider-scope-5"><td>5</td><td><strong>智谱</strong><br>Coding Plan<br><sub>Responses</sub></td><td><code>glm-5.3</code></td><td>子任务部分通过；图片内容未能正确识别。</td></tr>
<tr id="provider-scope-6"><td>6</td><td><strong>月之暗面</strong><br>API<br><sub>Responses</sub></td><td><code>kimi-k2.7-code-highspeed</code></td><td>子任务部分通过；图片仅验证了接口。</td></tr>
<tr id="provider-scope-7"><td>7</td><td><strong>小米</strong><br>Token Plan<br><sub>Responses</sub></td><td><code>mimo-v2.5-pro</code></td><td>补丁在桌面端的使用尚未确认；子任务部分通过；图片被供应商拒绝。含图片的对话能够继续，但不代表模型看懂了图片。</td></tr>
<tr id="provider-scope-8"><td>8</td><td><strong>MiniMax</strong><br>Token Plan<br><sub>Anthropic Messages</sub></td><td><code>MiniMax-M3</code></td><td>MCP 仅限测试过的工具；子任务部分通过。桌面端的小图测试已通过，大图受供应商限制，小图的结果不能推及所有图片。</td></tr>
<tr id="provider-scope-9"><td>9</td><td><strong>火山引擎</strong><br>Coding Plan<br><sub>Responses</sub></td><td><code>ark-code-latest</code></td><td>部分补丁任务已通过；MCP 仅限测试过的工具；子任务部分通过；该入口的图片能力尚未确认。</td></tr>
</tbody>
<tbody><tr><th colspan="4">美国厂商</th></tr></tbody>
<tbody>
<tr id="provider-scope-10"><td>10</td><td><strong>OpenAI</strong><br>官方账号<br><sub>Responses</sub></td><td>账号可用型号</td><td>MCP 视连接而定；图片视模型而定。</td></tr>
<tr id="provider-scope-11"><td>11</td><td><strong>OpenAI</strong><br>第三方 API<br><sub>Responses</sub></td><td><code>gpt-5.6-sol</code></td><td>补丁在桌面端的使用尚未确认；子任务部分通过；图片仅验证了接口。</td></tr>
<tr id="provider-scope-12"><td>12</td><td><strong>Anthropic</strong><br>第三方 API<br><sub>Anthropic Messages</sub></td><td><code>claude-sonnet-4-6</code></td><td>这里测试的是经第三方网关接入的 Claude，不代表 Anthropic 官方 API 的能力。不同网关的 MCP 和搜索结果有差异；子任务部分通过；图片仅验证了接口。</td></tr>
<tr id="provider-scope-13"><td>13</td><td><strong>Google</strong><br>第三方 API<br><sub>Anthropic Messages</sub></td><td><code>gemini-3.1-pro</code></td><td>文件和续聊为历史记录；补丁、MCP 和子任务未通过；图片仅验证了接口。该网关另有额度和限流限制，过去的结果不保证现在仍然可用。</td></tr>
<tr id="provider-scope-14"><td>14</td><td><strong>xAI</strong><br>第三方 API<br><sub>Responses</sub></td><td><code>grok-4.6</code></td><td>补丁在桌面端未通过；MCP 和子任务未通过；图片仅验证了接口。</td></tr>
</tbody>
<tbody><tr><th colspan="4">接入平台</th></tr></tbody>
<tbody>
<tr id="provider-scope-15"><td>15</td><td><strong>CommandCode</strong><br>API<br><sub>Chat Completions</sub></td><td><code>z-ai/glm-5.3-flash</code></td><td>图片在桌面端读取成功；续聊测试的是中途更换模型的情形。含图片的对话能够继续，不代表子任务已经通过。电脑操作只测试过计算器。</td></tr>
<tr id="provider-scope-16"><td>16</td><td><strong>opencode</strong><br>API<br><sub>Anthropic Messages</sub></td><td><code>qwen3.8-flash</code></td><td>父任务能够等待并汇总子任务的结果，停止生成后也能恢复。搜索由独立服务完成，不算供应商自带的能力；图片由独立工具读取；续聊测试的是中途更换模型的情形。</td></tr>
</tbody>
</table>

<details>
<summary>如何阅读这些结果</summary>

- 每条结果只对应所列的型号、套餐、网关和测试平台。
- 图片和 PDF 只测试过部分内容。直接输入 PDF，与用本地工具读取 PDF，是分开判断的。
- 多轮对话测试的是较短的上下文，或中途更换模型的情形，不代表支持无限长的上下文。电脑操作只测试过计算器，不代表能操作任意桌面软件。
- 子任务要看创建、执行、结果回传，以及是否沿用原来的模型，只完成其中一部分的仍标为 ⚠️。由独立服务完成的搜索，不算供应商自带的能力。

终端（PTY）的中断与恢复，已在 DeepSeek 的两种协议、GLM、第三方网关的 GPT 和火山引擎上测试过；停止正在生成的回复是另一种情形。定时触发、语音委派、持久记忆和完整的文件预览尚未确认，因此没有逐家列出。

严格的结构化输出、动态工具发现、托管工具和私有状态取决于具体的接入方式，请结合协议表判断。这些表格和鹈鹕测智的结果，都不用于给模型排名。

</details>

</details>

## 反馈与许可

遇到问题，或者希望增加什么功能，可以提交 [Issue](https://github.com/ShawnZhuge/aiotto/issues)。提交前请检查截图和日志，去掉账号凭据、API Key、令牌和个人信息。使用第三方供应商之前，也请先看清它的计费方式、数据处理政策和服务条款。

觉得好用的话，欢迎点一个 Star。

本项目采用 [Apache License 2.0](LICENSE) 许可。Aiotto 是独立项目，与 OpenAI 没有隶属、背书或赞助关系。
