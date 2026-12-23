<h1 align="center">Aiotto</h1>

<p align="center">
  Aiotto is a desktop app that works alongside OpenAI Codex on macOS and Windows.<br />
  Open it to see how much quota each of your accounts has left. Connect DeepSeek, Zhipu, Kimi and others, and pick their models right inside Codex.
</p>

<p align="center">
  <a href="https://github.com/ShawnZhuge/aiotto/releases/latest"><strong>Download the latest release</strong></a>
  · <a href="#features">Features</a>
  · <a href="#start">Getting started</a>
  · <a href="#faq">FAQ</a>
  · <a href="./README.md">简体中文</a>
</p>

<p align="center">
  <a href="https://github.com/ShawnZhuge/aiotto/releases/latest"><img alt="Release" src="https://img.shields.io/github/v/release/ShawnZhuge/aiotto?display_name=tag&label=Release" /></a>
  <a href="https://github.com/ShawnZhuge/aiotto/releases"><img alt="Downloads" src="https://img.shields.io/github/downloads/ShawnZhuge/aiotto/total?label=Downloads" /></a>
  <img alt="Platform" src="https://img.shields.io/badge/macOS-12%2B-black" />
  <img alt="Platform" src="https://img.shields.io/badge/Windows-10%2F11_x64-0078D4" />
  <img alt="License" src="https://img.shields.io/badge/License-Apache--2.0-blue" />
</p>

<p align="center">
  <img src="assets/readme-hero-routing.png" alt="Three Codex requests pass through Aiotto to Zhipu GLM, Kimi and DeepSeek, while a desktop widget in the top right shows the remaining quota of four accounts" width="1100" />
</p>

<p align="center"><sub>Screenshots are from v0.30.1; the accounts, balances and usage in them are sample data. Most of the app is currently in Chinese. English covers the navigation, OpenAI Status, Maintenance Tools and parts of Settings.</sub></p>

<a id="features"></a>

## Features

### Accounts and quota

Add your Codex accounts, and the 5-hour quota, weekly quota and reset times of each one are listed on a single page. Aiotto looks at how fast you have been using quota lately and estimates whether what is left will last until the reset. If it won't, the card shows roughly when it will run out.

<p align="center">
  <img src="assets/readme-accounts-overview.jpg" alt="The Accounts page, showing the 5-hour quota, weekly quota, remaining trend, usage in the current window and reset credits of three Codex accounts" width="1100" />
</p>

<p align="center"><sub>The Accounts page. Privacy mode is on in this screenshot, so emails and names are masked.</sub></p>

To change accounts, click 「切换账号」 (switch account) on a card and confirm. Aiotto swaps the login and reopens Codex. When the current account falls below the level you set, a dialog reminds you and recommends an account with more quota left. Nothing is switched until you confirm.

The cards also show how many reset credits you have and when they expire. Using one restores a quota that has run out. If you turn on automatic use, Aiotto will spend a credit for you when it is about to expire or when the weekly quota is gone.

Accounts can be imported from files: Codex's auth.json, Aiotto's own backups, and exports from New API, Sub2API and Cockpit Tools. The accounts in a file are listed first, and you choose which ones to add.

### Third-party models

Add a provider and turn on smart routing, and third-party models show up next to the official ones in the Codex model list. Requests go to the provider of whichever model you pick, and you don't have to edit any config files yourself. You can also change models partway through a conversation. Compatible messages and tool results are kept; see [Model capabilities](#capabilities) for the details.

<p align="center">
  <img src="assets/readme-providers-workspace.jpg" alt="The provider page, showing an overview of smart routing and, for each provider, 30 days of requests, the latest speed test, request share, balance and default model" width="1100" />
</p>

<p align="center"><sub>The provider page. Each bar is one day: the taller it is, the more requests there were, and the color is that day's success rate.</sub></p>

Aiotto has presets for more than 30 providers, among them DeepSeek, Zhipu GLM (Z.ai), Kimi, Alibaba Cloud Model Studio (Qwen), MiniMax, Volcengine Ark, Xiaomi MiMo, SiliconFlow, OpenRouter, Anthropic, Gemini, Grok, Groq and Mistral. Enter an API key, pick your models, and you can start. A service without a preset works too, as long as it is compatible with the OpenAI or Claude protocol; just enter its address.

If you don't have a ChatGPT account, turn on virtual account login (「虚拟账号登录」) to use the models you have connected in Codex. Official models still need an official account.

To get a sense of how reliable a provider is, look at its requests over the last 30 days. Its latest speed test, balance and default model are listed next to them. Once a request is sent, the live view (「实时流向」) shows how far it has got. The request history (「请求历史」) covers the last 24 hours and notes the stage at which a failed request went wrong.

In case a provider goes down, you can put 2 to 8 models into a failover group and select the group in Codex like any other model. If the first choice fails before producing any output, and the error allows a retry, Aiotto tries once more with the next model. This currently works for text-only tasks.

### Desktop widget

Turn on the widget under Desktop Display, and you can see how much quota each account has left without going back to the main window. Each ring is one account. Hover over it for the reset time and other details.

<p align="center">
  <img src="assets/readme-desktop-quota.png" alt="The desktop widget in light, double-ring and robot styles laid out horizontally, and docked to the right edge of the screen with details open" width="1100" />
</p>

<p align="center"><sub>Left: three horizontal styles. Right: against the edge of the screen, with details open.</sub></p>

The middle of a ring can hold a brand icon or a small robot. The robots come in 18 shapes and 8 personalities, and the corners of their mouths turn down when the quota is used up.

The widget can sit against the edge of the screen or float on the desktop, laid out horizontally or vertically. At the edge it tucks itself away, and it hides while an app is in full screen. Aiotto can also send a system notification when quota falls below the level you set or comes back after a reset. On macOS, quota can be shown in the menu bar too.

### Usage statistics

The Statistics page records how many tokens you use each day and which models they go to. You can view the figures by date, model or provider, along with request counts, cache hit rate and output speed. Individual requests are listed further down the page.

<p align="center">
  <img src="assets/readme-usage-report.png" alt="The Statistics page, showing total tokens, requests, an API-equivalent estimate, cache hit rate and output speed, with a monthly report in the lower right" width="1100" />
</p>

<p align="center"><sub>The Statistics page, with a monthly report in the lower right.</sub></p>

Usage is also converted to US dollars at API prices, and you can change the price of each model. The figure is only a reference, not an actual bill. Monthly and yearly reports can be exported as images, with model and provider names hidden by default.

### Sessions and storage

You can find past sessions by content, folder or session ID, then click 「在终端继续」 (continue in terminal) to pick up where you left off. Sessions you don't need for now can be archived and restored later. Aiotto makes a backup before permanently deleting anything.

The Storage page shows which sessions take up the most space and what can be cleaned up. Active, pinned and running sessions never appear in the cleanup list, and neither do sessions updated in the last 7 days.

### More features

<p align="center">
  <img src="assets/readme-dashboard.png" alt="The dashboard, showing accounts, providers, sessions and storage at a glance, along with current quota, usage trends, running status, model speed and recent sessions" width="1100" />
</p>

<p align="center"><sub>The dashboard, the first page you see when you open Aiotto.</sub></p>

| Feature | Description |
| --- | --- |
| Dashboard | Quota, usage trends, model speed and recent sessions on one page. The quota display has 6 styles, including battery, water ball and ring. |
| Pelican test | Have an account draw a pelican riding a bicycle, and judge the model by the result. You can pick several accounts and compare their drawings, or change the model, reasoning effort and prompt. Tests use real quota. |
| OpenAI Status | Check whether official services are working, how they have done over the past 90 days, and how an incident is progressing. You can be notified when a service has problems or recovers. |
| Quota warm-up | At a set time, send one very short request from an account you choose, and record the quota window before and after. Aiotto must be running and the computer awake. Warm-up adds no quota, and the window is not guaranteed to change. |
| Curated enhancements | Show the tokens used and the cache hit rate below each Codex reply. Off by default. |
| Skills&nbsp;/&nbsp;MCP | List the skills and MCP servers installed on this computer, with their source and status. |
| Maintenance tools | Diagnose problems, clean up data and export logs. If Codex stops responding, you can restart or force-quit it here. |

### Platform differences

Most features are available on both systems. The differences are listed below.

| Item | macOS | Windows |
| --- | --- | --- |
| Menu bar and tray | Quota in the menu bar, with 6 icon styles | Tray icon for opening or quitting the app |
| Google (Antigravity) accounts | View quota and switch accounts | Not supported |
| Curated enhancements | Supported | Not supported |

<a id="install"></a>

## Download and install

Aiotto runs on macOS 12 Monterey or later (one installer for both Apple silicon and Intel) and on Windows 10/11 x64.

### macOS

1. On the [latest release page](https://github.com/ShawnZhuge/aiotto/releases/latest), download the file whose name ends in `_universal.dmg`.
2. Open it and drag Aiotto into the Applications folder.

On macOS, a system security prompt may appear the first time you open Aiotto. Make sure you downloaded the file from this project's GitHub Release, then right-click Aiotto in Finder and choose Open. If it still won't open, run this in Terminal:

```bash
xattr -cr /Applications/Aiotto.app
```

### Windows

1. On the [latest release page](https://github.com/ShawnZhuge/aiotto/releases/latest), download the installer whose name ends in `Windows-x64-Setup.exe`.
2. Run it and follow the instructions.

On Windows, a system security prompt may appear the first time you open Aiotto. If Windows blocks it, click More info, check the app name and where you downloaded it, and continue once you are sure.

<a id="start"></a>

## Getting started

Install Codex Desktop before you begin.

1. In Accounts, click 「添加账号」 (add account) and complete the official ChatGPT login in your browser. Skip this step if you don't have a ChatGPT account.
2. In Relay, click 「添加连接」 (add connection), choose a preset, enter your API key and select the models you want.
3. Turn on 「Codex 智能路由」 (smart routing) at the top of the same page. Codex restarts once, and the models you just connected are then in its model list. If you are not logged in to ChatGPT, Aiotto asks you first and enables a temporary virtual account only if you agree.

If you only use official models, the first step is all you need.

> [!TIP]
> You can't add a provider while smart routing is on. Turn it off, add the provider, then turn it back on.

<a id="faq"></a>

## FAQ

### Will Aiotto switch accounts by itself when quota runs low?

No. It reminds you and recommends an account with more quota left, and it switches only after you confirm.

### Can I still use official models with smart routing on?

Yes. Official models keep using your own account and quota. If a third-party request fails, Aiotto tells you why and does not quietly use your official quota instead.

### Can I use Aiotto without a ChatGPT account?

Yes. Turn on virtual account login to use the models you have connected in Codex. Official models won't be in the list, and official features such as image generation still need an official account.

### Can I use connected models on my phone?

Yes. Pair your phone with the computer by following the official Codex steps, then use the same ChatGPT account on your phone to work with the sessions on the computer. The third-party models you have connected will be in the model list. Keep both the computer and Aiotto running while you do this.

### Why is Aiotto still running after I close the window?

Quota reminders and smart routing work in the background, so closing the window only hides it. To quit completely, choose 「退出」 (quit) from the macOS menu bar or the Windows tray.

<a id="privacy"></a>

### What data does Aiotto upload?

Account logins, API keys and session content stay on your computer and are not uploaded to the project's server. Model requests go directly from your computer to the provider you choose.

Aiotto counts how many devices are in use. To do this, it sends device information to the project's server at launch and about every 5 minutes while it is running: a randomly generated device ID and its secret, the operating system and version, processor architecture, app version and hostname. There is currently no way to turn this off. Diagnostics are uploaded only after you click 「发送诊断」 (send diagnostics), and they are redacted first.

<a id="capabilities"></a>

## Model capabilities

Models differ in how well they read and write files, apply patches, call MCP tools, understand images and search the web. The tables below give test results for three protocols and each provider, as of September 2026. Providers change their services from time to time, so what you see may differ.

<details>
<summary>Show the full tables</summary>

✅ Kept as is　🔄 Works after conversion　⚠️ Limited or not passed　⬜ Not confirmed　🚫 Not provided

Both ✅ and 🔄 complete the tasks they were verified with. The difference is whether the request reaches the provider unchanged or is first converted by Aiotto into a format the provider accepts; see the notes for limits. Don’t count on anything marked ⚠️ or ⬜; ⬜ only means it has not been confirmed, not that it is unsupported. Find your provider and plan first, then compare protocols and capabilities.

### Three-protocol capability overview

Official accounts and third-party providers can both use the Responses protocol, but they do not support the same things, so they have separate columns.

<table>
<thead>
<tr><th rowspan="2" scope="col">Capability</th><th colspan="2" scope="colgroup">Responses</th><th rowspan="2" scope="col">Chat Completions</th><th rowspan="2" scope="col">Anthropic Messages</th></tr>
<tr><th scope="col">Official account<br><sub>passthrough</sub></th><th scope="col">Third-party connection</th></tr>
</thead>
<tbody>
<tr><th scope="row">Text conversations</th><td>✅</td><td>✅</td><td>🔄</td><td>🔄</td></tr>
<tr><th scope="row">Streaming and terminal states</th><td>✅</td><td>✅</td><td>🔄</td><td>🔄</td></tr>
<tr><th scope="row">Reasoning levels</th><td>✅<br><sub>Varies by model</sub></td><td>✅ / 🔄<br><sub>Varies by model</sub></td><td>🔄<br><sub>Varies by model</sub></td><td>🔄<br><sub>Varies by model</sub></td></tr>
<tr><th scope="row">Function calls and results</th><td>✅</td><td>✅ / 🔄<br><sub>Varies by model</sub></td><td>🔄</td><td>🔄</td></tr>
<tr><th scope="row">Parallel tool calls</th><td>✅<br><sub>Varies by model</sub></td><td>✅ / 🔄<br><sub>Some models</sub></td><td>🔄<br><sub>Some models</sub></td><td>🔄<br><sub>Some models</sub></td></tr>
<tr><th scope="row">Apply Patch</th><td>✅</td><td>✅ / 🔄<br><sub>Some models</sub></td><td>🔄<br><sub>Some models</sub></td><td>🔄<br><sub>Some models</sub></td></tr>
<tr><th scope="row">Tool groups<br><sub>Namespace</sub></th><td>✅</td><td>✅ / 🔄<br><sub>Varies by model</sub></td><td>🔄</td><td>🔄</td></tr>
<tr><th scope="row">Dynamic tool discovery<br><sub>Tool Search</sub></th><td>✅<br><sub>Varies by entry point</sub></td><td>✅ / 🔄<br><sub>Some models</sub></td><td>⚠️<br><sub>Varies by model</sub></td><td>🔄<br><sub>Some models</sub></td></tr>
<tr><th scope="row">JSON answers</th><td>✅<br><sub>Varies by model</sub></td><td>✅<br><sub>Verified models only</sub></td><td>🔄<br><sub>Varies by model</sub></td><td>🔄<br><sub>Varies by model</sub></td></tr>
<tr><th scope="row">Strict structured output<br><sub>JSON Schema</sub></th><td>✅<br><sub>Varies by model</sub></td><td>⚠️<br><sub>Varies by connection</sub></td><td>⚠️<br><sub>Some providers refuse</sub></td><td>⚠️<br><sub>Varies by connection</sub></td></tr>
<tr><th scope="row">Image understanding</th><td>✅<br><sub>Varies by model</sub></td><td>✅<br><sub>Verified models only</sub></td><td>🔄<br><sub>Verified models only</sub></td><td>🔄<br><sub>Verified models only</sub></td></tr>
<tr><th scope="row">Direct PDF input</th><td>✅<br><sub>Varies by entry point</sub></td><td>⚠️<br><sub>Some API checks passed</sub></td><td>🚫<br><sub>Not in the standard API</sub></td><td>⚠️<br><sub>Some converted API checks passed</sub></td></tr>
<tr><th scope="row">Web search and citations</th><td>✅<br><sub>Varies by service</sub></td><td>✅ / 🔄<br><sub>Varies by search service</sub></td><td>🔄<br><sub>Varies by search service</sub></td><td>🔄<br><sub>Varies by search service</sub></td></tr>
<tr><th scope="row">Multi-turn conversations</th><td>✅</td><td>✅ / 🔄</td><td>🔄</td><td>🔄</td></tr>
<tr><th scope="row">Visible history after changing models</th><td>✅<br><sub>Between official models</sub></td><td>🔄</td><td>🔄</td><td>🔄</td></tr>
<tr><th scope="row">Private reasoning and encrypted state</th><td>✅<br><sub>Within the same model</sub></td><td>⚠️<br><sub>Tested connections only</sub></td><td>🚫<br><sub>No transfer across protocols</sub></td><td>⚠️<br><sub>Tested connections only</sub></td></tr>
<tr><th scope="row">Resume after cancellation; return errors</th><td>✅</td><td>✅ / 🔄<br><sub>Varies by model</sub></td><td>🔄<br><sub>Varies by model</sub></td><td>🔄<br><sub>Varies by model</sub></td></tr>
<tr><th scope="row">Token / cache usage reporting</th><td>✅<br><sub>As returned</sub></td><td>✅ / 🔄<br><sub>As returned</sub></td><td>🔄<br><sub>As returned</sub></td><td>🔄<br><sub>As returned</sub></td></tr>
<tr><th scope="row">Official image generation / editing entry</th><td>✅<br><sub>Separate service</sub></td><td>🚫</td><td>🚫</td><td>🚫</td></tr>
<tr><th scope="row">Official realtime voice entry</th><td>⚠️<br><sub>Passthrough; service limited</sub></td><td>🚫</td><td>🚫</td><td>🚫</td></tr>
</tbody>
</table>

Requests from official accounts pass through unchanged. What you can actually use also depends on the account’s entitlements, the Codex entry point, and the state of the service at the time. The third-party columns cover only what has been adapted, not every model, and the same model may behave differently through another provider. Returning JSON is not the same as supporting strict JSON Schema, and accepting an image is not the same as understanding it.

<details>
<summary>Desktop tools, collaboration, and extensions</summary>

Codex or a connected tool carries out this work, while Aiotto passes along the calls, results, and task context. It relies on Codex for the entry points, permissions, and services; these are not tools built into the model’s own service.

<table>
<thead>
<tr><th rowspan="2" scope="col">Capability</th><th colspan="2" scope="colgroup">Responses</th><th rowspan="2" scope="col">Chat Completions</th><th rowspan="2" scope="col">Anthropic Messages</th></tr>
<tr><th scope="col">Official account<br><sub>passthrough</sub></th><th scope="col">Third-party connection</th></tr>
</thead>
<tbody>
<tr><th scope="row">Local files, code search, and Shell</th><td>✅</td><td>✅ / 🔄</td><td>🔄</td><td>🔄</td></tr>
<tr><th scope="row">Skills and project rules</th><td>✅</td><td>✅ / 🔄<br><sub>Some models</sub></td><td>🔄<br><sub>Some models</sub></td><td>🔄<br><sub>Some models</sub></td></tr>
<tr><th scope="row">MCP / plugin tool calls</th><td>✅<br><sub>Varies by connection</sub></td><td>✅ / 🔄<br><sub>Some models</sub></td><td>🔄<br><sub>Some models</sub></td><td>🔄<br><sub>Some models</sub></td></tr>
<tr><th scope="row">Browser navigation, reading, and screenshots</th><td>✅<br><sub>Varies by entry point</sub></td><td>✅ / 🔄<br><sub>Some models</sub></td><td>🔄<br><sub>Some models</sub></td><td>🔄<br><sub>Some models</sub></td></tr>
<tr><th scope="row">Computer use (such as Calculator)</th><td>✅<br><sub>Varies by entry point</sub></td><td>✅ / 🔄<br><sub>Some models</sub></td><td>🔄<br><sub>Some models</sub></td><td>⚠️<br><sub>Varies by model</sub></td></tr>
<tr><th scope="row">Site tools<br><sub>WebMCP</sub></th><td>✅<br><sub>Varies by entry point</sub></td><td>✅ / 🔄<br><sub>Some models</sub></td><td>🔄<br><sub>Some models</sub></td><td>⚠️<br><sub>Varies by model</sub></td></tr>
<tr><th scope="row">Subtask creation, waiting, and returned results</th><td>✅</td><td>🔄<br><sub>Some models</sub></td><td>🔄<br><sub>Some models</sub></td><td>🔄<br><sub>Some models</sub></td></tr>
<tr><th scope="row">PTY interruption and recovery</th><td>✅</td><td>✅ / 🔄<br><sub>Some models</sub></td><td>🔄<br><sub>Some models</sub></td><td>⚠️<br><sub>Varies by model</sub></td></tr>
<tr><th scope="row">Read-only code review</th><td>✅</td><td>✅ / 🔄<br><sub>Some models</sub></td><td>🔄<br><sub>Some models</sub></td><td>🔄<br><sub>Some models</sub></td></tr>
<tr><th scope="row">Goal tasks</th><td>✅<br><sub>Varies by entry point</sub></td><td>⚠️<br><sub>Some stages verified</sub></td><td>⚠️<br><sub>Some stages verified</sub></td><td>⚠️<br><sub>Some stages verified</sub></td></tr>
<tr><th scope="row">Automation creation and scheduled execution</th><td>✅<br><sub>Varies by entry point</sub></td><td>⬜<br><sub>Scheduled execution unconfirmed</sub></td><td>⚠️<br><sub>Creation verified; scheduling unconfirmed</sub></td><td>⚠️<br><sub>Scheduled execution unconfirmed</sub></td></tr>
<tr><th scope="row">Approvals, sandboxing, and rejection</th><td>✅<br><sub>Depends on Codex policy</sub></td><td>⚠️<br><sub>Varies by task</sub></td><td>⚠️<br><sub>Varies by task</sub></td><td>⚠️<br><sub>Varies by task</sub></td></tr>
<tr><th scope="row">Plan / Worktree UI entry points</th><td>✅<br><sub>Depends on Codex version</sub></td><td>⬜<br><sub>Not confirmed per model</sub></td><td>⬜<br><sub>Not confirmed per model</sub></td><td>⬜<br><sub>Not confirmed per model</sub></td></tr>
<tr><th scope="row">Memory / Hooks</th><td>✅<br><sub>Depends on Codex settings</sub></td><td>⬜<br><sub>Not confirmed per model</sub></td><td>⬜<br><sub>Not confirmed per model</sub></td><td>⬜<br><sub>Not confirmed per model</sub></td></tr>
<tr><th scope="row">Generated files and clickable previews</th><td>✅<br><sub>Depends on Codex entry point</sub></td><td>⚠️<br><sub>Files are created; preview not guaranteed</sub></td><td>⚠️<br><sub>Files are created; preview not guaranteed</sub></td><td>⚠️<br><sub>Files are created; preview not guaranteed</sub></td></tr>
<tr><th scope="row">Provider-hosted services<br><sub>File Search, Remote MCP, Code Execution</sub></th><td>✅<br><sub>Varies by entry point</sub></td><td>⬜<br><sub>Depends on the provider; unconfirmed</sub></td><td>🚫<br><sub>No equivalent conversion</sub></td><td>🚫<br><sub>No equivalent conversion</sub></td></tr>
</tbody>
</table>

Local file search, connected MCP tools, and Shell are separate from similar services hosted by a provider. Something marked 🚫 may still be possible with an independent tool. A preview card for an automation does not mean the task was created, let alone run on time.

</details>

### Capabilities by provider

Each plan or API from the same provider has its own row. Chat stands for Chat Completions and Messages for Anthropic Messages. Numbered marks come with conditions, listed in the model table below. The order is not a ranking.

<table id="provider-capability-matrix">
<thead><tr><th>Provider</th><th>Connection</th><th>Files</th><th>Patch</th><th>MCP</th><th>Subtasks</th><th>Images</th><th>History</th></tr></thead>
<tbody><tr><th colspan="8">China-based providers</th></tr></tbody>
<tbody>
<tr><th scope="rowgroup" rowspan="2"><strong>DeepSeek</strong></th><td>API <sup><a href="#provider-scope-1" aria-label="Verified scope 1">1</a></sup><br><sub>Chat</sub></td><td>🔄</td><td>🔄</td><td>🔄</td><td>⚠️<sup><a href="#provider-scope-1">1</a></sup></td><td>🚫<sup><a href="#provider-scope-1">1</a></sup></td><td>🔄</td></tr>
<tr><td>API <sup><a href="#provider-scope-2" aria-label="Verified scope 2">2</a></sup><br><sub>Responses</sub></td><td>🔄<sup><a href="#provider-scope-2">2</a></sup></td><td>🔄</td><td>⚠️<sup><a href="#provider-scope-2">2</a></sup></td><td>⚠️<sup><a href="#provider-scope-2">2</a></sup></td><td>🚫<sup><a href="#provider-scope-2">2</a></sup></td><td>🔄</td></tr>
</tbody>
<tbody>
<tr><th scope="rowgroup" rowspan="2"><strong>Qwen</strong></th><td>Token Plan <sup><a href="#provider-scope-3" aria-label="Verified scope 3">3</a></sup><br><sub>Responses</sub></td><td>🔄<sup><a href="#provider-scope-3">3</a></sup></td><td>🔄</td><td>⬜</td><td>⬜</td><td>✅<sup><a href="#provider-scope-3">3</a></sup></td><td>🔄<sup><a href="#provider-scope-3">3</a></sup></td></tr>
<tr><td>Third-party API <sup><a href="#provider-scope-4" aria-label="Verified scope 4">4</a></sup><br><sub>Responses</sub></td><td>⚠️<sup><a href="#provider-scope-4">4</a></sup></td><td>⚠️<sup><a href="#provider-scope-4">4</a></sup></td><td>⬜</td><td>⬜</td><td>⚠️<sup><a href="#provider-scope-4">4</a></sup></td><td>⚠️<sup><a href="#provider-scope-4">4</a></sup></td></tr>
</tbody>
<tbody>
<tr><th scope="rowgroup" rowspan="1"><strong>Zhipu</strong></th><td>Coding Plan <sup><a href="#provider-scope-5" aria-label="Verified scope 5">5</a></sup><br><sub>Responses</sub></td><td>✅</td><td>✅</td><td>✅</td><td>⚠️<sup><a href="#provider-scope-5">5</a></sup></td><td>⚠️<sup><a href="#provider-scope-5">5</a></sup></td><td>✅</td></tr>
</tbody>
<tbody>
<tr><th scope="rowgroup" rowspan="1"><strong>Moonshot</strong></th><td>API <sup><a href="#provider-scope-6" aria-label="Verified scope 6">6</a></sup><br><sub>Responses</sub></td><td>🔄</td><td>🔄</td><td>🔄</td><td>⚠️<sup><a href="#provider-scope-6">6</a></sup></td><td>✅<sup><a href="#provider-scope-6">6</a></sup></td><td>🔄</td></tr>
</tbody>
<tbody>
<tr><th scope="rowgroup" rowspan="1"><strong>Xiaomi</strong></th><td>Token Plan <sup><a href="#provider-scope-7" aria-label="Verified scope 7">7</a></sup><br><sub>Responses</sub></td><td>🔄</td><td>⬜<sup><a href="#provider-scope-7">7</a></sup></td><td>🔄</td><td>⚠️<sup><a href="#provider-scope-7">7</a></sup></td><td>⚠️<sup><a href="#provider-scope-7">7</a></sup></td><td>🔄</td></tr>
</tbody>
<tbody>
<tr><th scope="rowgroup" rowspan="1"><strong>MiniMax</strong></th><td>Token Plan <sup><a href="#provider-scope-8" aria-label="Verified scope 8">8</a></sup><br><sub>Messages</sub></td><td>🔄</td><td>🔄</td><td>🔄<sup><a href="#provider-scope-8">8</a></sup></td><td>⚠️<sup><a href="#provider-scope-8">8</a></sup></td><td>🔄<sup><a href="#provider-scope-8">8</a></sup></td><td>🔄</td></tr>
</tbody>
<tbody>
<tr><th scope="rowgroup" rowspan="1"><strong>Volcengine</strong></th><td>Coding Plan <sup><a href="#provider-scope-9" aria-label="Verified scope 9">9</a></sup><br><sub>Responses</sub></td><td>🔄</td><td>⚠️<sup><a href="#provider-scope-9">9</a></sup></td><td>🔄<sup><a href="#provider-scope-9">9</a></sup></td><td>⚠️<sup><a href="#provider-scope-9">9</a></sup></td><td>⬜<sup><a href="#provider-scope-9">9</a></sup></td><td>🔄</td></tr>
</tbody>
<tbody><tr><th colspan="8">US-based providers</th></tr></tbody>
<tbody>
<tr><th scope="rowgroup" rowspan="2"><strong>OpenAI</strong></th><td>Official account <sup><a href="#provider-scope-10" aria-label="Verified scope 10">10</a></sup><br><sub>Responses</sub></td><td>✅</td><td>✅</td><td>✅<sup><a href="#provider-scope-10">10</a></sup></td><td>✅</td><td>✅<sup><a href="#provider-scope-10">10</a></sup></td><td>✅</td></tr>
<tr><td>Third-party API <sup><a href="#provider-scope-11" aria-label="Verified scope 11">11</a></sup><br><sub>Responses</sub></td><td>✅</td><td>⬜<sup><a href="#provider-scope-11">11</a></sup></td><td>✅</td><td>⚠️<sup><a href="#provider-scope-11">11</a></sup></td><td>✅<sup><a href="#provider-scope-11">11</a></sup></td><td>✅</td></tr>
</tbody>
<tbody>
<tr><th scope="rowgroup" rowspan="1"><strong>Anthropic</strong></th><td>Third-party API <sup><a href="#provider-scope-12" aria-label="Verified scope 12">12</a></sup><br><sub>Messages</sub></td><td>🔄</td><td>🔄</td><td>⚠️<sup><a href="#provider-scope-12">12</a></sup></td><td>⚠️<sup><a href="#provider-scope-12">12</a></sup></td><td>🔄<sup><a href="#provider-scope-12">12</a></sup></td><td>🔄</td></tr>
</tbody>
<tbody>
<tr><th scope="rowgroup" rowspan="1"><strong>Google</strong></th><td>Third-party API <sup><a href="#provider-scope-13" aria-label="Verified scope 13">13</a></sup><br><sub>Messages</sub></td><td>🔄<sup><a href="#provider-scope-13">13</a></sup></td><td>⚠️<sup><a href="#provider-scope-13">13</a></sup></td><td>⚠️<sup><a href="#provider-scope-13">13</a></sup></td><td>⚠️<sup><a href="#provider-scope-13">13</a></sup></td><td>🔄<sup><a href="#provider-scope-13">13</a></sup></td><td>🔄<sup><a href="#provider-scope-13">13</a></sup></td></tr>
</tbody>
<tbody>
<tr><th scope="rowgroup" rowspan="1"><strong>xAI</strong></th><td>Third-party API <sup><a href="#provider-scope-14" aria-label="Verified scope 14">14</a></sup><br><sub>Responses</sub></td><td>✅</td><td>⚠️<sup><a href="#provider-scope-14">14</a></sup></td><td>⚠️<sup><a href="#provider-scope-14">14</a></sup></td><td>⚠️<sup><a href="#provider-scope-14">14</a></sup></td><td>✅<sup><a href="#provider-scope-14">14</a></sup></td><td>✅</td></tr>
</tbody>
<tbody><tr><th colspan="8">Connection platforms</th></tr></tbody>
<tbody>
<tr><th scope="rowgroup" rowspan="1"><strong>CommandCode</strong><br><small>Platform</small></th><td>API <sup><a href="#provider-scope-15" aria-label="Verified scope 15">15</a></sup><br><sub>Chat</sub></td><td>🔄</td><td>🔄</td><td>⬜</td><td>⬜</td><td>🔄<sup><a href="#provider-scope-15">15</a></sup></td><td>🔄<sup><a href="#provider-scope-15">15</a></sup></td></tr>
</tbody>
<tbody>
<tr><th scope="rowgroup" rowspan="1"><strong>opencode</strong><br><small>Platform</small></th><td>API <sup><a href="#provider-scope-16" aria-label="Verified scope 16">16</a></sup><br><sub>Messages</sub></td><td>🔄</td><td>🔄</td><td>🔄</td><td>🔄</td><td>⬜<sup><a href="#provider-scope-16">16</a></sup></td><td>🔄<sup><a href="#provider-scope-16">16</a></sup></td></tr>
</tbody>
</table>

<details>
<summary>More capabilities</summary>

**Tools and desktop use**

<table id="provider-tools-matrix">
<thead><tr><th>Provider</th><th>Connection</th><th>Skills</th><th>Browser</th><th>Computer use</th><th>Review</th></tr></thead>
<tbody><tr><th colspan="6">China-based providers</th></tr></tbody>
<tbody>
<tr><th scope="rowgroup" rowspan="2"><strong>DeepSeek</strong></th><td>API <sup><a href="#provider-scope-1" aria-label="Verified scope 1">1</a></sup><br><sub>Chat</sub></td><td>🔄</td><td>⚠️<br><sub>Partial</sub></td><td>🔄</td><td>🔄</td></tr>
<tr><td>API <sup><a href="#provider-scope-2" aria-label="Verified scope 2">2</a></sup><br><sub>Responses</sub></td><td>🔄</td><td>⚠️<br><sub>Partial</sub></td><td>🔄</td><td>🔄</td></tr>
</tbody>
<tbody>
<tr><th scope="rowgroup" rowspan="2"><strong>Qwen</strong></th><td>Token Plan <sup><a href="#provider-scope-3" aria-label="Verified scope 3">3</a></sup><br><sub>Responses</sub></td><td>🔄</td><td>⬜</td><td>⬜</td><td>⬜</td></tr>
<tr><td>Third-party API <sup><a href="#provider-scope-4" aria-label="Verified scope 4">4</a></sup><br><sub>Responses</sub></td><td>⬜</td><td>⬜</td><td>⬜</td><td>⬜</td></tr>
</tbody>
<tbody>
<tr><th scope="rowgroup" rowspan="1"><strong>Zhipu</strong></th><td>Coding Plan <sup><a href="#provider-scope-5" aria-label="Verified scope 5">5</a></sup><br><sub>Responses</sub></td><td>✅</td><td>⬜</td><td>⚠️<br><sub>Not passed</sub></td><td>✅</td></tr>
</tbody>
<tbody>
<tr><th scope="rowgroup" rowspan="1"><strong>Moonshot</strong></th><td>API <sup><a href="#provider-scope-6" aria-label="Verified scope 6">6</a></sup><br><sub>Responses</sub></td><td>🔄</td><td>🔄</td><td>⚠️<br><sub>Not passed</sub></td><td>⚠️<br><sub>Not passed</sub></td></tr>
</tbody>
<tbody>
<tr><th scope="rowgroup" rowspan="1"><strong>Xiaomi</strong></th><td>Token Plan <sup><a href="#provider-scope-7" aria-label="Verified scope 7">7</a></sup><br><sub>Responses</sub></td><td>🔄</td><td>⚠️<br><sub>Not passed</sub></td><td>⚠️<br><sub>Not passed</sub></td><td>🔄</td></tr>
</tbody>
<tbody>
<tr><th scope="rowgroup" rowspan="1"><strong>MiniMax</strong></th><td>Token Plan <sup><a href="#provider-scope-8" aria-label="Verified scope 8">8</a></sup><br><sub>Messages</sub></td><td>🔄</td><td>🔄</td><td>⚠️<br><sub>Partial</sub></td><td>⚠️<br><sub>Not passed</sub></td></tr>
</tbody>
<tbody>
<tr><th scope="rowgroup" rowspan="1"><strong>Volcengine</strong></th><td>Coding Plan <sup><a href="#provider-scope-9" aria-label="Verified scope 9">9</a></sup><br><sub>Responses</sub></td><td>🔄</td><td>⬜</td><td>🔄</td><td>⚠️<br><sub>Partial</sub></td></tr>
</tbody>
<tbody><tr><th colspan="6">US-based providers</th></tr></tbody>
<tbody>
<tr><th scope="rowgroup" rowspan="2"><strong>OpenAI</strong></th><td>Official account <sup><a href="#provider-scope-10" aria-label="Verified scope 10">10</a></sup><br><sub>Responses</sub></td><td>✅</td><td>✅<br><sub>Varies by entry point</sub></td><td>✅<br><sub>Varies by entry point</sub></td><td>✅</td></tr>
<tr><td>Third-party API <sup><a href="#provider-scope-11" aria-label="Verified scope 11">11</a></sup><br><sub>Responses</sub></td><td>✅</td><td>✅</td><td>✅</td><td>✅</td></tr>
</tbody>
<tbody>
<tr><th scope="rowgroup" rowspan="1"><strong>Anthropic</strong></th><td>Third-party API <sup><a href="#provider-scope-12" aria-label="Verified scope 12">12</a></sup><br><sub>Messages</sub></td><td>🔄</td><td>🔄</td><td>⚠️<br><sub>Partial</sub></td><td>⚠️<br><sub>Not passed</sub></td></tr>
</tbody>
<tbody>
<tr><th scope="rowgroup" rowspan="1"><strong>Google</strong></th><td>Third-party API <sup><a href="#provider-scope-13" aria-label="Verified scope 13">13</a></sup><br><sub>Messages</sub></td><td>🔄<br><sub>Historical</sub></td><td>🔄<br><sub>Historical</sub></td><td>⬜</td><td>🔄<br><sub>Historical</sub></td></tr>
</tbody>
<tbody>
<tr><th scope="rowgroup" rowspan="1"><strong>xAI</strong></th><td>Third-party API <sup><a href="#provider-scope-14" aria-label="Verified scope 14">14</a></sup><br><sub>Responses</sub></td><td>⚠️<br><sub>Limited</sub></td><td>✅</td><td>✅</td><td>✅</td></tr>
</tbody>
<tbody><tr><th colspan="6">Connection platforms</th></tr></tbody>
<tbody>
<tr><th scope="rowgroup" rowspan="1"><strong>CommandCode</strong><br><small>Platform</small></th><td>API <sup><a href="#provider-scope-15" aria-label="Verified scope 15">15</a></sup><br><sub>Chat</sub></td><td>🔄</td><td>🔄</td><td>🔄</td><td>⬜</td></tr>
</tbody>
<tbody>
<tr><th scope="rowgroup" rowspan="1"><strong>opencode</strong><br><small>Platform</small></th><td>API <sup><a href="#provider-scope-16" aria-label="Verified scope 16">16</a></sup><br><sub>Messages</sub></td><td>🔄</td><td>⬜</td><td>⬜</td><td>⬜</td></tr>
</tbody>
</table>

**Site tools, reasoning, PDF, and search**

<table id="provider-media-matrix">
<thead><tr><th>Provider</th><th>Connection</th><th>Site tools</th><th>Reasoning</th><th>PDF</th><th>Search</th></tr></thead>
<tbody><tr><th colspan="6">China-based providers</th></tr></tbody>
<tbody>
<tr><th scope="rowgroup" rowspan="2"><strong>DeepSeek</strong></th><td>API <sup><a href="#provider-scope-1" aria-label="Verified scope 1">1</a></sup><br><sub>Chat</sub></td><td>🔄</td><td>🔄<br><sub>API only</sub></td><td>🚫<br><sub>Not in the standard API</sub></td><td>⬜<br><sub>Use unconfirmed</sub></td></tr>
<tr><td>API <sup><a href="#provider-scope-2" aria-label="Verified scope 2">2</a></sup><br><sub>Responses</sub></td><td>🔄</td><td>⬜<br><sub>Levels not checked separately</sub></td><td>⚠️<br><sub>Usability unconfirmed</sub></td><td>⬜<br><sub>Use unconfirmed</sub></td></tr>
</tbody>
<tbody>
<tr><th scope="rowgroup" rowspan="2"><strong>Qwen</strong></th><td>Token Plan <sup><a href="#provider-scope-3" aria-label="Verified scope 3">3</a></sup><br><sub>Responses</sub></td><td>⬜</td><td>⬜<br><sub>Levels not checked separately</sub></td><td>⬜</td><td>⬜</td></tr>
<tr><td>Third-party API <sup><a href="#provider-scope-4" aria-label="Verified scope 4">4</a></sup><br><sub>Responses</sub></td><td>⬜</td><td>⚠️<br><sub>API passed earlier, later blocked</sub></td><td>⚠️<br><sub>Not passed</sub></td><td>⬜</td></tr>
</tbody>
<tbody>
<tr><th scope="rowgroup" rowspan="1"><strong>Zhipu</strong></th><td>Coding Plan <sup><a href="#provider-scope-5" aria-label="Verified scope 5">5</a></sup><br><sub>Responses</sub></td><td>⚠️<br><sub>Not passed</sub></td><td>✅<br><sub>API only</sub></td><td>⚠️<br><sub>Content not recognized</sub></td><td>⬜<br><sub>Use unconfirmed</sub></td></tr>
</tbody>
<tbody>
<tr><th scope="rowgroup" rowspan="1"><strong>Moonshot</strong></th><td>API <sup><a href="#provider-scope-6" aria-label="Verified scope 6">6</a></sup><br><sub>Responses</sub></td><td>🔄</td><td>✅<br><sub>API only</sub></td><td>⚠️<br><sub>Rejected by provider</sub></td><td>⬜</td></tr>
</tbody>
<tbody>
<tr><th scope="rowgroup" rowspan="1"><strong>Xiaomi</strong></th><td>Token Plan <sup><a href="#provider-scope-7" aria-label="Verified scope 7">7</a></sup><br><sub>Responses</sub></td><td>🔄</td><td>✅<br><sub>API only</sub></td><td>⚠️<br><sub>Rejected by provider</sub></td><td>⬜</td></tr>
</tbody>
<tbody>
<tr><th scope="rowgroup" rowspan="1"><strong>MiniMax</strong></th><td>Token Plan <sup><a href="#provider-scope-8" aria-label="Verified scope 8">8</a></sup><br><sub>Messages</sub></td><td>⚠️<br><sub>Partial</sub></td><td>⚠️<br><sub>high passed; none deviated</sub></td><td>🔄<br><sub>API only</sub></td><td>⬜</td></tr>
</tbody>
<tbody>
<tr><th scope="rowgroup" rowspan="1"><strong>Volcengine</strong></th><td>Coding Plan <sup><a href="#provider-scope-9" aria-label="Verified scope 9">9</a></sup><br><sub>Responses</sub></td><td>🔄</td><td>✅<br><sub>API only; actual level unconfirmed</sub></td><td>✅<br><sub>API only</sub></td><td>⬜</td></tr>
</tbody>
<tbody><tr><th colspan="6">US-based providers</th></tr></tbody>
<tbody>
<tr><th scope="rowgroup" rowspan="2"><strong>OpenAI</strong></th><td>Official account <sup><a href="#provider-scope-10" aria-label="Verified scope 10">10</a></sup><br><sub>Responses</sub></td><td>✅<br><sub>Varies by entry point</sub></td><td>✅<br><sub>Varies by model</sub></td><td>✅<br><sub>Varies by entry point</sub></td><td>✅<br><sub>Varies by service</sub></td></tr>
<tr><td>Third-party API <sup><a href="#provider-scope-11" aria-label="Verified scope 11">11</a></sup><br><sub>Responses</sub></td><td>⚠️<br><sub>Partial</sub></td><td>⚠️<br><sub>Higher levels deviate</sub></td><td>✅<br><sub>API only</sub></td><td>⬜<br><sub>Use unconfirmed</sub></td></tr>
</tbody>
<tbody>
<tr><th scope="rowgroup" rowspan="1"><strong>Anthropic</strong></th><td>Third-party API <sup><a href="#provider-scope-12" aria-label="Verified scope 12">12</a></sup><br><sub>Messages</sub></td><td>⚠️<br><sub>Not passed</sub></td><td>🔄<br><sub>Converted at the API</sub></td><td>🔄<br><sub>API only</sub></td><td>🔄<br><sub>Search flow tested; varies by gateway</sub></td></tr>
</tbody>
<tbody>
<tr><th scope="rowgroup" rowspan="1"><strong>Google</strong></th><td>Third-party API <sup><a href="#provider-scope-13" aria-label="Verified scope 13">13</a></sup><br><sub>Messages</sub></td><td>⬜</td><td>🔄<br><sub>API only; gateway limited</sub></td><td>⚠️<br><sub>Content not recognized</sub></td><td>⬜</td></tr>
</tbody>
<tbody>
<tr><th scope="rowgroup" rowspan="1"><strong>xAI</strong></th><td>Third-party API <sup><a href="#provider-scope-14" aria-label="Verified scope 14">14</a></sup><br><sub>Responses</sub></td><td>⚠️<br><sub>Partial</sub></td><td>✅<br><sub>API only</sub></td><td>⚠️<br><sub>Rejected by provider</sub></td><td>⚠️<br><sub>Varies by gateway and search method</sub></td></tr>
</tbody>
<tbody><tr><th colspan="6">Connection platforms</th></tr></tbody>
<tbody>
<tr><th scope="rowgroup" rowspan="1"><strong>CommandCode</strong><br><small>Platform</small></th><td>API <sup><a href="#provider-scope-15" aria-label="Verified scope 15">15</a></sup><br><sub>Chat</sub></td><td>⬜</td><td>⬜<br><sub>Levels not checked separately</sub></td><td>🚫<br><sub>Not in the standard API</sub></td><td>⬜</td></tr>
</tbody>
<tbody>
<tr><th scope="rowgroup" rowspan="1"><strong>opencode</strong><br><small>Platform</small></th><td>API <sup><a href="#provider-scope-16" aria-label="Verified scope 16">16</a></sup><br><sub>Messages</sub></td><td>⬜</td><td>⬜<br><sub>Levels not checked separately</sub></td><td>⬜</td><td>🔄<br><sub>Separate search service</sub></td></tr>
</tbody>
</table>

</details>

**Verified models and conditions**

The numbers match the marks in the tables above. Results apply only to the listed model and the platform tested at the time, not to a vendor’s other models. “API only” means the API request was verified without the full desktop flow. “Historical” means it passed in the past and may not work today.

<table id="provider-scope-table">
<thead><tr><th>No.</th><th>Provider / connection</th><th>Verified model</th><th>Conditions</th></tr></thead>
<tbody><tr><th colspan="4">China-based providers</th></tr></tbody>
<tbody>
<tr id="provider-scope-1"><td>1</td><td><strong>DeepSeek</strong><br>API<br><sub>Chat Completions</sub></td><td><code>deepseek-v4-pro</code></td><td>Subtasks partly passed. The tested model is text-only and does not support images.</td></tr>
<tr id="provider-scope-2"><td>2</td><td><strong>DeepSeek</strong><br>API<br><sub>Responses</sub></td><td><code>deepseek-v4-pro</code></td><td>File operations go through tool conversion. MCP tools and authentication vary. Subtasks partly passed. The tested model is text-only and does not support images.</td></tr>
<tr id="provider-scope-3"><td>3</td><td><strong>Qwen</strong><br>Token Plan<br><sub>Responses</sub></td><td><code>qwen3.8-flash</code></td><td>Judged separately from the third-party API; the requests rejected by that gateway do not apply here. File operations go through tool conversion. Images were read on the desktop. History was tested with a change of model partway through.</td></tr>
<tr id="provider-scope-4"><td>4</td><td><strong>Qwen</strong><br>Third-party API<br><sub>Responses</sub></td><td><code>qwen3.7-plus</code></td><td>Files, patches, and history were blocked on the provider’s side. The image API check passed earlier and was later blocked too.</td></tr>
<tr id="provider-scope-5"><td>5</td><td><strong>Zhipu</strong><br>Coding Plan<br><sub>Responses</sub></td><td><code>glm-5.3</code></td><td>Subtasks partly passed. Image content was not recognized correctly.</td></tr>
<tr id="provider-scope-6"><td>6</td><td><strong>Moonshot</strong><br>API<br><sub>Responses</sub></td><td><code>kimi-k2.7-code-highspeed</code></td><td>Subtasks partly passed. Images were verified at the API only.</td></tr>
<tr id="provider-scope-7"><td>7</td><td><strong>Xiaomi</strong><br>Token Plan<br><sub>Responses</sub></td><td><code>mimo-v2.5-pro</code></td><td>Patching on the desktop is not confirmed. Subtasks partly passed. The provider rejected images. A conversation containing images can continue, but that does not show the model understood them.</td></tr>
<tr id="provider-scope-8"><td>8</td><td><strong>MiniMax</strong><br>Token Plan<br><sub>Anthropic Messages</sub></td><td><code>MiniMax-M3</code></td><td>MCP covers only the tools tested. Subtasks partly passed. Small images passed on the desktop; large ones hit a provider limit, so the result does not extend to every image.</td></tr>
<tr id="provider-scope-9"><td>9</td><td><strong>Volcengine</strong><br>Coding Plan<br><sub>Responses</sub></td><td><code>ark-code-latest</code></td><td>Some patch tasks passed. MCP covers only the tools tested. Subtasks partly passed. Images are not confirmed for this entry.</td></tr>
</tbody>
<tbody><tr><th colspan="4">US-based providers</th></tr></tbody>
<tbody>
<tr id="provider-scope-10"><td>10</td><td><strong>OpenAI</strong><br>Official account<br><sub>Responses</sub></td><td>Account-available models</td><td>MCP varies by connection, and images vary by model.</td></tr>
<tr id="provider-scope-11"><td>11</td><td><strong>OpenAI</strong><br>Third-party API<br><sub>Responses</sub></td><td><code>gpt-5.6-sol</code></td><td>Patching on the desktop is not confirmed. Subtasks partly passed. Images were verified at the API only.</td></tr>
<tr id="provider-scope-12"><td>12</td><td><strong>Anthropic</strong><br>Third-party API<br><sub>Anthropic Messages</sub></td><td><code>claude-sonnet-4-6</code></td><td>These results are for Claude through third-party gateways and say nothing about Anthropic’s official API. MCP and search vary by gateway. Subtasks partly passed. Images were verified at the API only.</td></tr>
<tr id="provider-scope-13"><td>13</td><td><strong>Google</strong><br>Third-party API<br><sub>Anthropic Messages</sub></td><td><code>gemini-3.1-pro</code></td><td>Files and history are historical results. Patches, MCP, and subtasks did not pass. Images were verified at the API only. This gateway also has quota and rate limits, so past results may not hold today.</td></tr>
<tr id="provider-scope-14"><td>14</td><td><strong>xAI</strong><br>Third-party API<br><sub>Responses</sub></td><td><code>grok-4.6</code></td><td>Patching did not pass on the desktop. MCP and subtasks did not pass. Images were verified at the API only.</td></tr>
</tbody>
<tbody><tr><th colspan="4">Connection platforms</th></tr></tbody>
<tbody>
<tr id="provider-scope-15"><td>15</td><td><strong>CommandCode</strong><br>API<br><sub>Chat Completions</sub></td><td><code>z-ai/glm-5.3-flash</code></td><td>Images were read on the desktop. History was tested with a change of model partway through. A conversation containing images can continue, but that does not show subtasks work. Computer use was tested only with Calculator.</td></tr>
<tr id="provider-scope-16"><td>16</td><td><strong>opencode</strong><br>API<br><sub>Anthropic Messages</sub></td><td><code>qwen3.8-flash</code></td><td>A parent task can wait for its subtasks and gather their results, and it recovers after generation is stopped. Search runs through a separate service and does not count as the provider’s own. Images were read by a separate tool. History was tested with a change of model partway through.</td></tr>
</tbody>
</table>

<details>
<summary>How to read these results</summary>

- Each result applies only to the listed model, plan, gateway, and test platform.
- Images and PDFs were tested with a limited set of content. Sending a PDF directly and reading one with a local tool are judged separately.
- Multi-turn conversations were tested with short contexts or with a change of model partway through, which does not imply unlimited context. Computer use was tested only with Calculator, not with arbitrary desktop software.
- Subtasks are judged on creation, execution, returned results, and whether they stay on the original model; anything that manages only part of this stays ⚠️. Search done by a separate service does not count as the provider’s own.

Interrupting and resuming a terminal (PTY) was tested with both DeepSeek protocols, GLM, GPT through a third-party gateway, and Volcengine. Stopping a reply while it is being generated is a different case. Scheduled triggers, voice delegation, persistent memory, and full file previews are not confirmed, so they are not listed by provider.

Strict structured output, dynamic tool discovery, hosted tools, and private state depend on the exact connection, so check the protocol tables as well. Neither these tables nor the pelican test is meant to rank models.

</details>

</details>

## Feedback and license

If something goes wrong, or there is a feature you would like, open an [issue](https://github.com/ShawnZhuge/aiotto/issues). Check your screenshots and logs first, and remove account credentials, API keys, tokens and personal information. Before using a third-party provider, please also read its pricing, data handling policy and terms of service.

If you like Aiotto, a Star is welcome.

Aiotto is released under the [Apache License 2.0](LICENSE). It is an independent project and is not affiliated with, endorsed by or sponsored by OpenAI.
