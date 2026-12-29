# EnergyMind（EM）

<!-- core-versions -->
![EM 1.0.0-rc.12](https://img.shields.io/badge/EM-1.0.0--rc.12-087f8c) ![Pi 1.12.0](https://img.shields.io/badge/Pi-1.12.0-6750a4) ![Qt & PySide6 6.12.1](https://img.shields.io/badge/Qt%20%26%20PySide6-6.12.1-217346) ![pyqtgraph 0.14.0](https://img.shields.io/badge/pyqtgraph-0.14.0-1565c0) ![Mermaid 13.0.0](https://img.shields.io/badge/Mermaid-13.0.0-b62669)

EnergyMind（EM）是面向能源工作的本地优先桌面助手。你可以在 Harness 里交代任务，在同一个专业窗口接手复核，也可以通过飞书本人私聊让工位电脑继续工作。

[下载 macOS 版](https://github.com/EugeneJian/EnergyMind-Releases/releases/tag/v1.0.0-rc.12) · [使用指南](docs/user-guide.md) · [完整功能清单](docs/features.md) · [产品与架构复盘](docs/articles/2026-12-07-energymind-local-first-desktop-agent.md)

EnergyMind 1.0.0-rc.12 · Apple 芯片 · macOS 26 及以上 · 桌面应用免费使用（按所选模型与第三方服务计费）

**从 rc.10 或更早版本升级前，请先退出 EM，备份[桥接库](docs/user-guide.md#升级前备份)和[计划库](docs/user-guide.md#升级前备份计划库)。** 回退旧版需要恢复对应的备份。

## 直接问 Harness

在搭载 Apple 芯片、运行 macOS 26 或更高版本的 Mac 上，下载并解压安装包，将 `EnergyMind.app` 放进「应用程序」后打开。当前仅提供 Apple 芯片 macOS 安装包；桌面应用免费，模型与第三方服务按所选服务计费。个人和组织内部使用请参阅[使用许可](LICENSE)。

1. 创建或解锁[本机密钥库](docs/user-guide.md#本机密钥库)。安装包已内置 Pi，EM 的模型与 MCP 连接需单独授权。
2. 从大厅打开 Harness，在底部菜单登录模型服务，或[连接自己的模型网关](docs/user-guide.md#自定义模型)。
3. 试着问「[EM 怎么工作](docs/user-guide.md#认识-energymind)？」「会话加密在哪里开启？请配图说明。」内置的 [`energymind-help`](docs/user-guide.md#直接问-harness) 按需查阅随包指南，可以用你的语言回答，也可以画流程图。

![EM 的应用大厅，显示 Harness、示波器、可视化、飞书连接、MCP 连接、邮件、技能、定时任务、多媒体和密钥库](docs/media/app-hall.png)

## 日常工作

| 你想做什么 | 从哪里开始 |
| --- | --- |
| 找回讨论和原文 | Harness 顶栏的 [AI 搜索](docs/user-guide.md#查找和提炼会话)可以按意图找回讨论。只想在本机查找时选择「原文搜索」。 |
| 整理报告、起草回信 | 将文件放入对话，或在[邮件](docs/user-guide.md#邮件)底栏点「回到 Harness」。可以生成[办公文档](docs/user-guide.md#办公文件)和 [Mermaid 图示](docs/user-guide.md#mermaid)。 |
| 复用工作方法 | 在「技能」审核并保存[受托版本](docs/user-guide.md#受托技能)。原件后来有改动，重新审核才会更新受托版本。高风险操作仍须审批。 |
| 查询企业服务 | 在 [MCP 连接](docs/user-guide.md#mcp-连接)配置服务。在输入框的「＋」中选择技能、MCP 或本机 CLI。 |
| 安排重复工作 | 在 Harness 提出[定时任务](docs/user-guide.md#定时任务)，核对内容、范围和时间后批准。 |

## 专业工作

### 在示波器里复核一次功率跌落

在「示波器」中打开一份含时间、光伏功率和电网功率的百万行逆变器 CSV 或 Excel 录波，点底栏「回到 Harness」。按设备选定阈值，并说明文件中电网功率的正负方向。假设正值代表取电，可以直接交代：

> 找出光伏功率低于 45 kW 且电网功率为正的时段。逐段列出起止时间、持续时长和取电量（kWh），把明细存成 CSV。如果有匹配时段，请在示波器里显示光伏功率和电网功率，把视图缩放到最长的一段，再把两根游标放在起止点，留给我接手复核。

你随时可以拖动游标，再问「按现在两根游标的位置重算这段取电量」。EM 读取当前窗口的通道、区间和游标，不接管鼠标。[复核卡片](docs/user-guide.md#复核卡片)会核对文件版本，避免拿变更后的文件复核旧结果。

![左侧 Harness 根据用户手动调整后的游标更新测量结果，右侧示波器显示双游标和电池 SOC 读数](docs/media/harness-scope-collaboration.png)

还可以在[可视化](docs/user-guide.md#可视化)中汇总多张表，或结合[客户投诉、现场照片和邮件](docs/user-guide.md#从客户投诉到报告和回信)整理调查报告。需要读取设备时，在「应用 → 内置插件」启用 [Modbus TCP](docs/user-guide.md#modbus-tcp) 并重启。

### 在手机派工，回到桌面接手

在工位电脑的「飞书连接」里用自己的 `lark-cli` 登录并开启[远程桥接](docs/user-guide.md#远程桥接bridge)。电脑需保持在线、唤醒，EM 和 Bridge 需保持运行。在本人的飞书私聊里发一张表，再交代任务。

> 按区域和月份汇总这份交付表，找出波动最大的 3 个区域，画出趋势图并把明细汇总表发回给我。

桌面和飞书共用同一会话。独立任务按登记顺序排队，打开会话查看不会阻塞任务。两端同时处理同一张审批卡时，首个有效决定生效。

在桌面展开[工具调用](docs/user-guide.md#回答与对话窗口)可查看每次尝试。附件未收到时，在飞书主私聊发 [`/status`](docs/user-guide.md#任务排队与交付)，核对逐项回执再补送。遇到[受控副本](docs/user-guide.md#受控文件副本)结果不明，先用 `/copies` 核实，避免重复创建。

![在工位使用桌面工作台，离开后通过飞书委派任务、查看进度和审批](docs/media/desk-and-remote-concierge.jpg)

## 数据与升级

- **数据去向。** 本地测量与离线图表可以在电脑上完成。使用在线模型时，问题、附件和工具读取的相关内容会发给所选服务商。见[数据与安全](docs/user-guide.md#数据与安全)。
- **会话加密。** 可在「密钥库」中[单独开启](docs/user-guide.md#会话加密)。工作区文件不在保护范围内。多台 Mac [同步会话](docs/user-guide.md#在多台-mac-间同步会话试验)时，独立附件与交付文件仍以明文同步。
- **桌面锁定。** [锁定 EM](docs/user-guide.md#启动与切换)隐藏窗口，已开启的 Bridge 仍可处理任务。退出 EM 才结束后台服务并锁定密钥库。
- **版本更新。** 在「帮助 → 关于 EnergyMind」[检查更新](docs/user-guide.md#检查更新)。正式版通道跳过 Beta 和 RC。共用会话的 Mac 请升级到同一版本。从 rc.7 或更早版本升级时，网关会话原来的「默认」思考档会改为该型号最低档，可在模型菜单调整。

---

[使用指南](docs/user-guide.md) · [完整功能清单](docs/features.md) · [应用大厅](docs/application-hall.md) · [产品与架构复盘](docs/articles/2026-12-07-energymind-local-first-desktop-agent.md) · [问题反馈](docs/user-guide.md#问题反馈) · [发行许可](LICENSE) · [第三方组件与对应源码](THIRD-PARTY.md)
