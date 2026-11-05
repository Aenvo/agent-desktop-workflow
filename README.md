<p align="center">
  <img src="docs/assets/logo.png" alt="Agent Desktop Workflow 标志" width="108" />
</p>

<h1 align="center">Agent Desktop Workflow</h1>

<p align="center">
  <strong>给 AI Agent 一套清楚的桌面操作流程。</strong><br>
  语义优先 · 按需视觉 · 核验结果 · 有界恢复
</p>

<p align="center">简体中文 · <a href="README.en.md">English</a></p>

<p align="center">
  <img src="docs/assets/workflow.png" alt="观察、操作、核验：读取无障碍树或窗口截图，通过语义控件或物理输入操作，再检查实际状态或保存结果" width="960" />
</p>

**Agent Desktop Workflow** 是配合 [agent-desktop](https://github.com/vercel-labs/agent-desktop) 使用的轻量 skill。它帮 Agent 理清几个问题：本机环境是否就绪、界面该怎么看、该选哪条操作路线，以及做完之后怎么确认结果。

比如，点击“导出”之后，还要检查文件是否真的保存；遇到读不全的界面，先换一种观察方式；尝试恢复仍没有进展，就及时停下这条路线。

这是独立的社区工作流，非 Vercel 官方项目。配图用于解释流程，不是运行截图或效果证明。

## 快速开始

### 1. 发给 Agent 安装

把下面整段发给能执行本机命令的 Agent，让它完成探测、按需安装和验证。桌面操作还需要访问本机图形会话；使用视觉路线时，Agent 也需要能读图。

```text
请为当前 Agent 安装并配置 Agent Desktop Workflow：
https://github.com/Aenvo/agent-desktop-workflow

1. 检查本机 agent-desktop CLI，已有可用版本就复用；
   缺失时按官方说明安装：
   https://github.com/vercel-labs/agent-desktop
2. 将工作流仓库内的 agent-desktop-workflow/ 完整安装到
   当前 Agent 可发现的 skill 目录，保留已有自定义内容。
3. 读取已安装的 SKILL.md，运行 agent-desktop version
   和 agent-desktop status，并检查宿主是否已发现该 skill。
4. 报告 CLI 版本、skill 安装位置和验证结果。
   需要我授予系统权限或刷新会话时，请说明具体步骤。
```

<details>
<summary>手动安装与排查</summary>

**第一步：安装 CLI。** 已有可用版本就直接复用。具备 Node.js 18+ 与 npm 时，可以使用上游提供的命令：

```bash
npm install -g agent-desktop
```

其他安装方式、平台要求和安装脚本限制，见 [agent-desktop 安装指南](https://agent-browser.dev/desktop/installation)。

**第二步：安装 skill。** 下载或克隆本仓库，将 **`agent-desktop-workflow/` 目录**完整复制到当前 Agent 支持的 skill 目录，保留 `SKILL.md`、`agents/` 和 `references/`。已有同名目录时，先比较并保留自定义内容。

**第三步：检查结果。** 读取已安装的 `SKILL.md`，运行：

```bash
agent-desktop version
agent-desktop status
```

再检查宿主是否已发现这个 skill。文件复制完成和宿主加载成功需要分别确认；必要时刷新 skill 列表或开启新会话。桌面权限和支持的动作，以本机 CLI 返回的版本匹配指南为准；需要的系统授权由用户按平台要求完成。

无需额外编写全局 `AGENTS.md` 规则，也无需强制配置 MCP。宿主需要支持 skill 加载和本机命令执行；视觉路线还需要读图能力。

</details>

### 2. 给它一个具体任务

安装完成后，可以这样发起一次导出任务：

```text
请使用 agent-desktop-workflow 检查当前绘图软件，
找到导出入口，把这份测试设计稿导出为 PNG 并保存到桌面，
最后确认文件确实保存成功。
```

支持显式 skill 调用的宿主，也可以使用 `$agent-desktop-workflow`。

### 3. 检查与更新 skill

把下面这段发给 Agent，就可以让它去项目仓库检查更新：

```text
请检查 agent-desktop-workflow 是否有更新，使用项目仓库：
https://github.com/Aenvo/agent-desktop-workflow
比较本地安装和远端内容，报告版本、变化及本地改动；
这次只检查，不修改文件。
```

当前对话已经明确是在讨论这个 skill 时，也可以直接说“检查更新”。对象不明确时，先确认检查的是哪个软件或 skill。

需要安装新版时，再发：

```text
请更新 agent-desktop-workflow，保留已有自定义内容。
完成后报告来源版本、安装位置和加载验证结果。
```

检查时优先对照最新正式 Release；没有 Release 时，对照默认分支并报告对应提交。即使版本号相同，也会比较文件内容；没有版本号的旧安装会标为“未标注版本”。网络失败或信息不足时，会说明未能完成检查，不把失败当作没有更新。

更新沿用现有安装方式：有管理器来源记录时按记录处理，手动复制安装则更新对应目录，并保留恢复副本和本地改动。这个入口只维护本 skill；升级 agent-desktop CLI 需要单独提出。日常桌面任务不会触发后台更新检查。

详细流程放在按需读取的 [更新模块](agent-desktop-workflow/references/updates.md)；主 `SKILL.md` 只保留简短入口。

## 它会提醒 Agent 做哪些检查

上游已经提供局部读取、语义操作和重试指导。这个 skill 把环境发现、路线选择、结果核验和失败恢复整理成一套可复用的流程，方便 Agent 在同一个任务里持续遵循。

1. **先确认环境。** 从当前 shell 找到 CLI，确认版本、权限和内嵌指南；可执行文件、版本和平台未变时，复用已加载的指南。

2. **有目标地读界面。** 知道控件名称时用 `find`，复杂界面先看骨架或局部区域；保留完整性、截断和目标身份信息，避免把没读全当成没有。

3. **选合适的路线。** 普通控件优先用无障碍语义；需要时评估窗口截图与受支持的物理输入，或兼容的 CDP 客户端。

4. **检查实际结果。** 命令返回成功后，继续检查最新界面、截图或实际保存的文件。动作送达与任务完成需要分别核验。

5. **有依据地恢复。** 先检查动作副作用和能否安全重试；同一路线经过两次恢复尝试仍无实质进展，就停止该路线。只有相关状态或前提已确认发生变化，才重新评估它。

## 需要看图时，怎么操作

**窗口截图 → 读图定位 → 核对坐标与窗口 → 单步物理输入 → 核验结果**

图层面板等语义入口可用时，先评估这些入口。确实需要看图定位时，优先使用 `agent-desktop` 的窗口截图和宿主读图能力，再根据当前版本、平台支持和任务授权选择物理输入。

操作前，要确认截图中的位置与屏幕坐标对应，考虑截图偏移、显示缩放、负坐标和多个显示器。截图已经使用物理像素时，不要再乘一次 DPI。每次有意义的操作后，都要检查新画面或可访问状态。

移动或调整窗口大小、改变画布或显示缩放、跨显示器、滚动等几何变化发生后，要重新截图并确认坐标映射。画面与窗口位置没有变化时，可以复用上一步的结果图；按需截图即可，无需常驻截图循环或额外 OCR。

Computer Use 是存在具体能力缺口时的可选补充。CDP 也需要兼容的应用、端点和客户端。选择前先确认这些条件，详细说明见 [视觉与高级路线](agent-desktop-workflow/references/advanced.md)。

## 使用条件与验证范围

- **可以迁移到其他宿主。** skill 使用 Markdown 和 CLI，`agents/openai.yaml` 是可选的 Codex 界面元数据。实际加载方式由各宿主决定，需要在目标环境确认。
- **本身不新增运行时依赖。** 核心是 5 个文本文件，主入口保持简短，运行时、视觉和更新细节分放在三份参考文档中按需读取。桌面操作仍需要 agent-desktop、宿主能力和相应系统权限。
- **运行时寻找环境信息。** CLI、应用、窗口、会话和临时文件位置不会写死为某台机器的路径。换一台电脑后，仍要检查新环境是否满足条件。
- **Canvas 仍有边界。** 原始坐标输入只适用于已确认窗口身份和坐标映射的具体场景，不会给画布自动补上语义，也不保证所有自绘界面都能操作。
- **目前的实测范围有限。** 本机实验使用 Windows 与 agent-desktop `1.1.0`；macOS、Linux、多显示器和其他缩放组合未在这轮实验覆盖。没有通用成功率或 token 节省结论。
- **继续遵守任务授权。** skill 不增加桌面权限，也不绕过宿主策略。README 提供安装指引；skill 本身的日常操作流程不包含 CLI 安装或持久配置。

## 内容与许可

实际安装的目录是 [agent-desktop-workflow/](agent-desktop-workflow/)，[SKILL.md](agent-desktop-workflow/SKILL.md) 是入口。仓库不包含实验截图、日志、测试文件或本机配置。

命令行为以上游 [agent-desktop 文档](https://agent-browser.dev/desktop) 与本机内嵌指南为准。

[MIT License](LICENSE)
