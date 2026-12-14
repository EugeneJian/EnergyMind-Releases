# EnergyMind（EM）功能清单（通用 / 专业分类）

本文是 EnergyMind 公开版的功能目录：每项一句话说明能做什么、边界在哪里，并链接到说明它怎么用的地方。用法、数量上限和操作步骤只写在[使用指南](user-guide.md)；产品介绍和场景见 [README](../README.md)；产品与架构设计思路见[产品与架构复盘](articles/2026-12-07-energymind-local-first-desktop-agent.md)。

**Alpha · 当前公开版本 5.2.52（Apple 芯片 · macOS 26 及以上）。** 安装包的功能范围见所下载版本的发布说明。

- **公开安装包**：仅提供 Apple 芯片 macOS（macOS 26 及以上），已通过 Apple Developer ID 签名并公证。见 [Latest](https://github.com/EugeneJian/EnergyMind-Releases/releases/latest)。
- **支持范围**：当前不提供 Intel Mac、Windows 或 Linux 安装包。

**标记说明。** 「试验」：已有实现，部分真实环境或双机场景仍在持续完善。「可选插件」：在「应用 → 内置插件」中单独启停，重启后生效。

### 总览导航

| 类别 | 模块 |
|---|---|
| **一、通用能力** | 01 桌面外壳 · 02 Harness · 03 会话 · 04 技能 · 05 办公与多媒体 · 06 邮件、飞书、MCP 与定时任务 |
| **二、专业能力** | 07 同窗协同（Semantic Computer Use） · 08 示波器 · 09 数据可视化 · 10 Modbus TCP |
| **三、底座与边界** | 11 架构、数据去向与安全 · 12 暂不支持 |

---

# 一、通用能力（General）

## 01｜桌面外壳、大厅与系统集成

| 编号 | 功能 | 说明与边界 |
|---|---|---|
| DES-01 | 应用大厅与内置插件 | 大厅列出已启用的子 App，子 App 第一次打开时才加载。「多媒体」和「Modbus TCP」可在内置插件中启停，Modbus TCP 默认关闭。 [启动与切换](user-guide.md#启动与切换) |
| DES-02 | 后台运行与 macOS 菜单栏 | 关闭窗口时，进行中的任务转到后台；关闭大厅后留在菜单栏并从 Dock 隐藏。 [启动与切换](user-guide.md#启动与切换) |
| DES-03 | 语言与外观 | 简体中文和 English；浅色、深色或跟随系统。 |
| DES-04 | 安装、更新与退出 | 应用内检查、下载和校验更新，可回退手动换包。仅提供 Apple 芯片 macOS 26+ 安装包。核心依赖版本见 [README](../README.md)。第三方组件与许可见[第三方组件与对应源码](../THIRD-PARTY.md)。 [安装](user-guide.md#安装) · [检查更新](user-guide.md#检查更新) |
| DES-05 | 错误提示 | 失败时用界面语言说明原因，原始堆栈只写日志。 [问题反馈](user-guide.md#问题反馈) |
| DES-06 | 本机密钥库 | macOS 安装包启动时先解锁。可导入配置和静态密钥、查看授权状态、轮换密钥和撤销本机授权。OAuth 与终端 Pi 分开管理。 [本机密钥库](user-guide.md#本机密钥库) |

## 02｜Harness 对话、多会话与模型

| 编号 | 功能 | 说明与边界 |
|---|---|---|
| HAR-01 | Agent 编排 | 多轮任务共享上下文，串联查找、计算、出图、制作文档和起草。随包 Runtime 是 Pi，暂无其他生产 Runtime。 [Harness](user-guide.md#harness) |
| HAR-02 | 多会话并行与只读浏览 | 多个会话同时运行；其余历史会话可只读浏览。 [Harness](user-guide.md#harness) |
| HAR-03 | 交互控制与后台运行 | 流式回答、插话、排队追问、Esc 立即中断；关闭窗口后任务留在后台。 [Harness](user-guide.md#harness) |
| HAR-04 | 多模型与企业网关 | Pi 服务商登录，以及 OpenAI 兼容的自定义模型（企业网关）。 [自定义模型](user-guide.md#自定义模型) |
| HAR-05 | 视觉、附件与渲染 | 图片和文件附件、视觉能力验证、Markdown 输入与渲染；把 Harness 窗口保存为 PNG。 [Harness](user-guide.md#harness) |
| HAR-06 | 技能 / MCP / CLI 选择、工具额度与工作区 | 在「＋」菜单为单条提问各选一项技能、MCP 和 CLI，用 `@` 引用文件；每个问题有工具调用额度；每个会话有自己的文件夹，不自动清理。 [Harness](user-guide.md#harness) · [对话文件夹](user-guide.md#对话文件夹) |

## 03｜会话检索、整理与多设备同步

| 编号 | 功能 | 说明与边界 |
|---|---|---|
| SES-01 | 历史侧栏与批量整理 | 搜索、排序、文件夹、星标、归档和批量操作；运行中或等待确认的会话不能删除。 [Harness](user-guide.md#harness) |
| SES-02 | 用自然语言整理 | 让 Harness 盘点、分类、改名和归档会话。 [查找和提炼会话](user-guide.md#查找和提炼会话) |
| SES-03 | 离线全文检索与 AI 提炼 | 离线检索会话全文；提炼决定、待办和产物，每项可跳回原句。 [查找和提炼会话](user-guide.md#查找和提炼会话) |
| SES-04 | 稳定会话 ID | 改名、归档和同步后 ID 不变，可在其他对话中引用。 [查找和提炼会话](user-guide.md#查找和提炼会话) |
| SES-05 | iCloud 会话同步（试验） | 签名 macOS 版可用，默认关闭；不是整个工作区的备份。 [多台 Mac 同步](user-guide.md#在多台-mac-间同步会话试验) |

## 04｜Skills 技能体系

| 编号 | 功能 | 说明与边界 |
|---|---|---|
| SKL-01 | 技能来源与启停 | 内置、我的和本机技能，可单独启停。 [技能](user-guide.md#技能) |
| SKL-02 | AI 管理与跨 Agent 复用 | 在对话中把流程存为技能；「我的技能」可与其他本机 Agent 共用。 [技能](user-guide.md#技能) |
| SKL-04 | 我的技能 iCloud 同步（试验） | 双向同步、冲突处理、历史版本和删除恢复。 [技能](user-guide.md#技能) |
| SKL-05 | Markdown 与本地资源 | 技能正文和历史版本按富文本显示，源码可编辑。 [技能](user-guide.md#技能) |

## 05｜通用办公文件、图示与多媒体创作

| 编号 | 功能 | 说明与边界 |
|---|---|---|
| OFF-01 | Word | 读取和生成可编辑的 DOCX。 [办公文件](user-guide.md#办公文件) |
| OFF-02 | Excel | 读取 XLSX、XLSM、XLS；生成和更新 XLSX。公式的值由 Excel 计算。 [办公文件](user-guide.md#办公文件) |
| OFF-03 | PowerPoint | 读取和生成可编辑的 PPTX，支持模板版式。 [办公文件](user-guide.md#办公文件) |
| OFF-04 | PDF 与 HTML 打印 | 提取、拆分、合并、填表，扫描页交给视觉模型；HTML 打印为 PDF。只处理未加密的 PDF，不改写已有正文。 [办公文件](user-guide.md#办公文件) |
| OFF-05 | Mermaid 离线绘图 | 用自然语言画图和改图，离线预览和导出。 [Mermaid](user-guide.md#mermaid) |
| MED-01 | 多媒体工作室（可选插件） | OpenAI 和 OpenAI 兼容服务的生图、参考图编辑和语音合成；收费生成需确认。 [会话内生图与语音](user-guide.md#会话内生图与语音) |
| MED-02 | Harness 语音输入（可选插件） | 系统录音，由 ASR 接口转写后插入输入框；未配置 ASR 时不显示。暂无离线语音识别。 |

## 06｜通用办公连接与本地定时任务

| 编号 | 功能 | 说明与边界 |
|---|---|---|
| CON-01 | 企业邮箱接入 | IMAP/SMTP、Exchange 365（Microsoft Graph）和 Exchange Server（EWS），多账号。 [邮件](user-guide.md#邮件) |
| CON-02 | 邮件桌面工作流与离线副本 | 收信、搜索、归档、关注和加密的离线副本。 [邮件](user-guide.md#邮件) |
| CON-03 | 邮件交给 Harness 与带附件草稿 | 附件先经安全检查再交给 Harness；Harness 只起草，发送须在邮件窗口确认。 [邮件](user-guide.md#邮件) |
| CON-04 | 飞书连接与远程桥接 | 用你自己的 `lark-cli` 账号，在个人飞书私聊中委派任务、追问和审批。 [飞书](user-guide.md#飞书) |
| CON-05 | 飞书任务卡与会话命令 | 任务卡显示设备与模型；`/model`、`/thinking`、`/sessions` 命令。 [飞书](user-guide.md#飞书) |
| CON-06 | MCP 连接 | 添加远程服务，按中文名或用途从 Harness「＋ → MCP」选择。支持自动 OAuth、预注册 OAuth、查询参数 API Key、Bearer Token 和自定义 HTTP 请求头。可按连接设置免确认工具。Harness 可预填连接草稿、修改名称和用途说明。连接清单可导入、导出，凭据由本机管理。 [MCP 连接](user-guide.md#mcp-连接) |
| BIZ-01 | 企业服务接入 | 为不同环境分别添加 MCP 连接，按需搭配个人技能查询产品和配置方案。 [MCP 连接](user-guide.md#mcp-连接) |
| SCH-01 | 本地定时任务（试验） | 在对话中申请、逐项确认后按时运行；无人值守时权限受限。不是关机后仍运行的云端调度。 [定时任务](user-guide.md#定时任务) |

---

# 二、专业能力（Domain & Specialized）

## 07｜同窗协同（Semantic Computer Use）

Harness 在 EM 进程内读取和操作内置子 App 的窗口，你随时在同一窗口接手。不需要屏幕录制或辅助功能权限，不移动鼠标，不操作 EM 以外的应用。

| 编号 | 功能 | 说明与边界 |
|---|---|---|
| SCU-01 | 读取窗口状态 | 读取已打开子 App 的结构化状态：通道、区间、游标读数、图表配置、选中对象。状态不含凭据和邮件正文。 [Harness 操作窗口](user-guide.md#harness-操作窗口) |
| SCU-02 | 语义动作 | 调整示波器与可视化视图，给单系列柱图添加标注、按指定主题导出图表 PNG，选中邮件或计划，预填 MCP 连接、修改名称和用途说明或经本机确认导入清单。 [窗口操作与保存范围](user-guide.md#harness-操作窗口) |
| SCU-03 | 窗口截图 | 应用内截取窗口或画布，交给支持图片的模型核对。截图是原样画面，不脱敏。 [窗口截图](user-guide.md#窗口截图) |
| SCU-04 | 同窗接手 | 底栏提示「Harness 正在调整」；桌面对话中，你调整后的视图随下一个问题带回 Harness。 [你随时接手](user-guide.md#你随时接手) |
| SCU-05 | 回到 Harness 与复核卡片 | 子 App 底栏「回到 Harness」带入窗口和当前对象；示波器、可视化和邮件草稿的结果出复核卡片，一键还原视图。 [回到 Harness](user-guide.md#回到-harness) · [复核卡片](user-guide.md#复核卡片) |

定时任务不使用窗口工具；飞书任务打开窗口时不抢焦点。外部事件自动唤起会话尚未提供。

## 08｜示波器与录波波形分析

| 编号 | 功能 | 说明与边界 |
|---|---|---|
| SCP-01 | 示波器窗口 | 百万行录波的多设备、多通道对比，最多 6 条泳道、通道数不限，游标测量和导出；Harness 可在窗口中摆好通道、区间和游标。 [示波器](user-guide.md#示波器) |
| SCP-02 | 录波概况与时间保真 | 按文件记录的时刻显示，不做时区换算，不插补空档。 [示波器](user-guide.md#示波器) |
| SCP-03 | Harness 特征统计与波形图 | 经 App2App 计算统计值并画波形。 [分析、测量与画图](user-guide.md#分析测量与画图) |
| SCP-04 | Harness 电量积分与条件事件 | 积分、越限时长和事件识别，明细导出 CSV，并出复核卡片在示波器中还原区间。示波器读数区的「积分」页签尚未实现。 [分析、测量与画图](user-guide.md#分析测量与画图) |

## 09｜工业数据可视化与表格分析

| 编号 | 功能 | 说明与边界 |
|---|---|---|
| VIS-01 | 数据导入与读表缓存 | Excel、CSV、文件夹和粘贴表格；读表结果本地缓存。飞书多维表格由 Harness 读取后出图，其他外部数据源经 MCP 或 CLI 接入。 [可视化](user-guide.md#可视化) |
| VIS-02 | 交互式图表分析 | 支持汇总、筛选、下钻和多种图表。最大化图表时，Harness 仍可在同一窗口改图和下钻。 [可视化](user-guide.md#可视化) |
| VIS-03 | Harness 关联与批量出图 | 多表合并、多系列图和柱线组合图；筛选和 XY 散点在窗口中操作。 [分析、测量与画图](user-guide.md#分析测量与画图) |

## 10｜工业设备直连（Modbus TCP）

可选插件，默认关闭。在「应用 → 内置插件」勾选后重启 EM。

| 编号 | 功能 | 说明与边界 |
|---|---|---|
| MOD-01 | 设备与点表配置 | CSV 导入或窗口填写，含内置电表预设。 [Modbus TCP](user-guide.md#modbus-tcp) |
| MOD-02 | 窗口内只读采集 | 读取线圈和离散输入的布尔值（FC01、FC02），读取并解码保持寄存器和输入寄存器（FC03、FC04）。 [Modbus TCP](user-guide.md#modbus-tcp) |
| MOD-03 | Harness 点表查询与定时巡检 | Harness 查询读数，已批准的定时任务可巡检。不支持写寄存器。 [Modbus TCP](user-guide.md#modbus-tcp) |

---

# 三、架构、数据安全与发布边界

## 11｜架构、数据去向与安全

| 编号 | 功能 | 说明与边界 |
|---|---|---|
| ARC-01 | 分层与隔离 | 外壳、Harness、Runtime 适配器和 App2App 工作进程分层隔离。子 App 窗口经统一契约接入（[与子 App 协同](user-guide.md#三与子-app-协同)）。外部 MCP 服务通过内置 Pi 客户端连接，逐次调用经 Harness 守卫判定（[MCP 连接](user-guide.md#mcp-连接)）。 |
| SEC-01 | 数据去向 | 本地分析在本机完成；在线模型和外部服务会收到必要的内容，包括 Harness 查看的子 App 窗口状态和截图。 [数据与安全](user-guide.md#数据与安全) |
| SEC-02 | 人工确认与凭据保护 | 凭据按连接来源分别保存。宿主识别的高风险操作需要确认；读过邮件、附件或子 App 窗口等外部内容后，联网操作另行确认。Harness 仍以用户权限运行。 [数据与安全](user-guide.md#数据与安全) |
| SEC-03 | 调用审计与被动打开 | 宿主工具调用和审批结果写入审计日志，MCP 执行记录保留在会话中。点击文件时不自动运行程序和脚本。 [数据与安全](user-guide.md#数据与安全) |

## 12｜暂不支持

- Intel Mac、Windows 和 Linux 公开安装包。
- Modbus 写寄存器和离线语音转文字。
- 飞书任务挂起和跨重启自动续跑（待排期）、示波器窗口的「积分」页签、定时任务读取邮件或飞书、无窗口的常驻后台服务。
