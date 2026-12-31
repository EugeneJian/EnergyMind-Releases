# EnergyMind（EM）

**把工作交给 AI，决定权留在自己手里。**

EnergyMind 是面向各行业专业人士的个人 AI 助手，运行在你的电脑上。打开对话窗口 **Harness**，说清目标，决定把哪些资料交给哪个模型。助手在授权范围内安排步骤、选用工具。你可以随时接手，也可以几周后回到原会话，核实结果，继续工作。

[下载 macOS 版](https://github.com/EugeneJian/EnergyMind-Releases/releases/tag/v1.0.0-rc.13) · [使用指南](docs/user-guide.md) · [完整功能清单](docs/features.md) · [产品与架构复盘](docs/articles/2026-12-07-energymind-local-first-desktop-agent.md)

EnergyMind 1.0.0-rc.13 · Apple 芯片 · macOS 26 及以上 · 桌面应用免费使用（按所选模型与第三方服务计费）

## 从一封客户来信开始

> 客户说上月有三笔订单延期。请对照合同约定的交付日期和签收记录，逐笔列出依据。缺少记录的标为待核实。起草一封回信，先不要发。

**缺一份签收单，明天接着查。** 在[邮件窗口](docs/user-guide.md#与-harness-协同)点「回到 Harness」，附上合同和签收表。第三笔订单的签收单到手后，在原会话里补上文件，直接说「更新第三笔的结论和回信」。

**你决定发给谁、发哪一版。** 助手把回复存为草稿。你在[邮件窗口](docs/user-guide.md#草稿与发送)核对发件账号、收件人、正文和附件，再确认发送。

**工作方法由你保留。** 把核对步骤和回信模板保存为[技能](docs/user-guide.md#技能)，换模型后仍能复用。即使离开 EM，也能[带走自己的积累](docs/user-guide.md#导出会话记忆和技能)。

## 直接问 Harness

「[EM 能帮我做什么](docs/user-guide.md#认识-energymind)？」「会话加密在哪里开启？请配图说明。」内置的 [Help](docs/user-guide.md#直接问-harness) 会按需查阅随包指南，用你的语言回答，也可以画流程图。

### 安装与登录

**从 rc.10 或更早版本升级前，请先退出 EM，备份[桥接库](docs/user-guide.md#升级前备份)和[计划库](docs/user-guide.md#升级前备份计划库)。** 回退旧版需要恢复对应的备份。

在搭载 Apple 芯片、运行 macOS 26 或更高版本的 Mac 上，下载并解压安装包，将 `EnergyMind.app` 放进「应用程序」后打开。当前仅提供 Apple 芯片 macOS 安装包；桌面应用免费，模型与第三方服务按所选服务计费。个人和组织内部使用请参阅[使用许可](LICENSE)。

创建或解锁[本机密钥库](docs/user-guide.md#本机密钥库)，从大厅打开 Harness，在底部菜单登录模型服务，或[连接自己的模型网关](docs/user-guide.md#自定义模型)。安装包已内置 Pi，模型和 MCP 连接需在 EM 中单独授权。

![EM 的应用大厅，显示 Harness、示波器、可视化、飞书连接、MCP 连接、邮件、技能、定时任务、多媒体和密钥库](docs/media/app-hall.png)

## 日常工作

| 你想做什么 | 从哪里开始 |
| --- | --- |
| 找回上次的决定 | 用顶栏的 [AI 搜索](docs/user-guide.md#查找和提炼会话)找回讨论，点「生成提炼」整理带出处的要点。只在本机查找时选「原文搜索」。 |
| 查资料 | 让助手[读取网页](docs/user-guide.md#网页阅读)并附上来源。需要登录时由你登录。仅限 macOS。 |
| 整理报告 | 在 Harness 附上材料，说明交付要求，如生成可编辑的 [Word 报告](docs/user-guide.md#办公文件)或 [Mermaid 流程图](docs/user-guide.md#mermaid)。 |
| 固定技能版本 | 在「技能」中审核并保存[受托版本](docs/user-guide.md#受托技能)。原件改动后，查看差异再决定是否更新。受托不会扩大操作权限。 |
| 使用已有工具 | 在 [MCP 连接](docs/user-guide.md#mcp-连接)配置服务。点输入框的「＋」选用技能、MCP 或已授权的本机命令行工具（CLI）。 |
| 安排重复工作 | 让助手拟定[定时任务](docs/user-guide.md#定时任务)。核对内容、范围和时间后批准，之后可查看运行结果或暂停计划。 |

### 用飞书交代任务，回到桌面接手

在电脑的「飞书连接」中用自己的 `lark-cli` 登录并开启[远程桥接](docs/user-guide.md#远程桥接bridge)。电脑需保持唤醒和联网，EM 与远程桥接需持续运行。

用本人的飞书账号私聊机器人，发一份含日期、地区、产品和销售额的明细表。若未指定接收附件的模型，在原消息的卡片上选一次。

> 按地区和月份汇总销售额，标出上月环比降幅最大的三个地区。把 Excel 汇总表和趋势图发给我。

桌面和飞书共用同一会话。查看进度不会打断任务，独立任务依次排队。远程桥接在线时，桌面的提问和最终回答默认同步到已绑定的飞书话题。[问答同步](docs/user-guide.md#任务排队与交付)可以关闭。桌面回答中的本地文件只显示名称，需在话题里另行索取。

- **核对结果**　在桌面打开汇总表检查数据，展开[工具调用](docs/user-guide.md#回答与对话窗口)查看过程。
- **核对送达**　在飞书主私聊发 [`/status`](docs/user-guide.md#任务排队与交付)，查看已登记的正文和附件回执。只补送确定漏发的项目，回执不明时先查原话题。

![在工位使用桌面工作台，离开后通过飞书委派任务、查看进度和审批](docs/media/desk-and-remote-concierge.jpg)

## 专业工作

你和助手可以在同一个专业窗口里交替操作。比如打开原始销售明细表，让助手在[可视化](docs/user-guide.md#可视化)里画出月度趋势。你选中某个地区，再问「上月的降幅主要来自哪些产品？」助手能沿用当前视图继续分析。

### 在示波器里复核一次功率跌落

电站现场反馈逆变器可能停机。你可以在「示波器」里打开 CSV 或 Excel 录波，点「回到 Harness」，按设备选定排查阈值。

> 这份录波里，电网功率为正表示取电。找出昨天下午光伏功率低于 45 kW 且从电网取电的时段。把每段的起止时间、时长和取电量（kWh）存成 CSV。在示波器里放大最长的一段，用两根游标标出起止点。

拖动游标，再问「按现在的范围重算取电量」。助手直接读取你调整后的区间。之后从[复核卡片](docs/user-guide.md#复核卡片)重新打开录波时，EM 会核对文件版本。

![左侧 Harness 根据用户手动调整后的游标更新测量结果，右侧示波器显示双游标和电池 SOC 读数](docs/media/harness-scope-collaboration.png)

功率下降只是排查线索。对照设备运行记录核实是否停机后，再让助手整理[调查报告](docs/user-guide.md#从客户投诉到报告和回信)。要读取设备数据，可在「应用 → 内置插件」启用 [Modbus TCP](docs/user-guide.md#modbus-tcp) 并重启。

## 资料与权限

EM 采用**本地优先**的设计。测量和画图可以在本机完成。使用在线模型时，服务商会收到提问、附件和相关工具结果。外部服务也会收到调用所需的资料。

- **选择模型**　发送前核对模型和服务商。换模型时可选择是否带上历史，仅限原模型的内容不能转交。AI 搜索和跨会话引用需另行核对[资料去向](docs/user-guide.md#数据与安全)。
- **先看工具结果**　在桌面提问时单独加一句「注意保密」，再选「发送，工具结果先给我看」。你可以逐项决定哪些工具结果发给模型，提问和附件可能已先发出。
- **核对命令**　通过命令对外发送时，[审批卡](docs/user-guide.md#需要你确认的操作)上可能只有文件路径，请另行核对账号和内容。[macOS 命令沙箱](docs/user-guide.md#macos-命令沙箱)生效时，额外写入权限只覆盖获批的文件或目录。
- **会话加密**　在「密钥库」中[单独开启](docs/user-guide.md#会话加密)。工作区文件不在保护范围内。多台 Mac [同步会话](docs/user-guide.md#在多台-mac-间同步会话试验)时，独立附件与交付文件仍以明文同步。
- **锁定桌面**　[锁定 EM](docs/user-guide.md#启动与切换) 会隐藏窗口，已开启的远程桥接仍可处理任务。退出 EM 才会结束后台服务并锁定密钥库。
- **带走数据**　在 Harness「文件」菜单导出本机会话和已提炼的要点。macOS 还会导出「我的技能」的当前版本。请按清单核对缺项，妥善保管导出的明文文件。

## 版本与升级

在「帮助 → 关于 EnergyMind」[检查更新](docs/user-guide.md#检查更新)。正式版通道跳过 Beta 和 RC。共用会话的 Mac 请升级到同一版本。从 rc.7 或更早版本升级时，网关会话原来的「默认」思考档会改为该型号最低档，可在模型菜单调整。

<!-- core-versions -->
![EM 1.0.0-rc.13](https://img.shields.io/badge/EM-1.0.0--rc.13-087f8c) ![Pi 1.12.0](https://img.shields.io/badge/Pi-1.12.0-6750a4) ![Qt & PySide6 6.12.1](https://img.shields.io/badge/Qt%20%26%20PySide6-6.12.1-217346) ![pyqtgraph 0.14.0](https://img.shields.io/badge/pyqtgraph-0.14.0-1565c0) ![Mermaid 13.0.0](https://img.shields.io/badge/Mermaid-13.0.0-b62669)

---

[使用指南](docs/user-guide.md) · [完整功能清单](docs/features.md) · [应用大厅](docs/application-hall.md) · [产品与架构复盘](docs/articles/2026-12-07-energymind-local-first-desktop-agent.md) · [问题反馈](docs/user-guide.md#问题反馈) · [发行许可](LICENSE) · [第三方组件与对应源码](THIRD-PARTY.md)
