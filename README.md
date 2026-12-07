# EnergyMind

**本地优先的个人桌面 AI 工作台（Local-First Personal Desktop）—— 让任务就在你工作发生的地方运行。**

把整件事交给 **Harness**：无论是办公文件、客户邮件、企业知识库与授权系统，还是能源录波与工业设备数据，任务都在你自己的电脑上运行，由你掌控数据去向与高风险审批；只要电脑在线，离开工位也能通过手机飞书随时委派、追问和审批。即便去掉所有专业子应用，它依然是一个顺手的通用个人桌面 Harness。

[下载 macOS 版](https://github.com/EugeneJian/EnergyMind-Releases/releases/latest) · [产品与架构复盘](docs/articles/2026-12-07-energymind-local-first-desktop-agent.md) · [完整功能规格](docs/features.md) · [使用指南](docs/user-guide.md) · [发行许可](https://github.com/EugeneJian/EnergyMind-Releases/blob/main/LICENSE)

Alpha · Apple 芯片 · macOS 14 及以上 · 免费使用（无 EnergyMind 订阅费，仅按需使用自己的模型 API）

> **深度阅读**：[《比 Agent 更难的是底盘：EnergyMind 本地优先桌面 Harness 架构复盘》](docs/articles/2026-12-07-energymind-local-first-desktop-agent.md) — 完整复盘本地优先 Harness 底盘定位、手机飞书远程管家体验、Skill / Session / Artifact 同步、Pi 抽象解耦、三层扩展与自动化架构门禁。

---

## 为什么选择 Local-First Agents？

![Why Local-First Agents? Run tasks where your work already lives.](docs/media/why-local-first-agents.jpg)

1. **使用你自己的真实上下文**：直接衔接本机文件、命令行/原生工具、内部知识库，以及经你授权的邮箱、飞书与工业设备——无需把工作环境搬上陌生云端。
2. **随时随地远程委派**：办公电脑保持在线（macOS 关窗后常驻菜单栏运行），出门在外直接用个人飞书私聊派活、查进度、话题追问与 24 小时可审计审批，无需公网服务器或 VPN。
3. **数据去向由你掌控**：任务在你的电脑上执行；接入哪个模型服务商、连接哪些外部服务均由你决定，凭据存于本机系统凭据库，高风险操作逐次人工确认（HITL）。
4. **无 EnergyMind 订阅费**：桌面应用本身免费使用；你只需按需为自己选用的模型 API 或第三方服务付费。
5. **多设备协同与跨端阅读**：签名 macOS 版支持通过同一 Apple 账号的 iCloud 在多台 Mac 间同步 Skills 与会话；结合本机 CLI 把产物写入 Obsidian 笔记库，在手机与 iPad 上随时跨端阅读。
6. **把工作沉淀为可复用资产**：把跑通的流程、模板与脚本沉淀为 Skill，把每件事完整留在可离线检索、可 AI 提炼、可按文件夹整理的会话里，持续复利而非一问一抛。

---

## 典型场景一：工位协作，离开工位也不中断（桌面 × 飞书管家 × Obsidian）

![EnergyMind Personal Desktop: Work together at your desk, keep work moving when you leave via Feishu Remote Concierge inside your enterprise security boundary.](docs/media/desk-and-remote-concierge.jpg)

在工位时与桌面 Harness 协同推进，离开工位后通过个人飞书远程委派、追踪进度与卡片审批，回到工位在同一条会话无缝接手复核；任务由工位上的电脑执行，按你的授权访问内部系统、本地 CLI 与企业模型网关。本机和飞书桥接需保持运行。

![EnergyMind × Feishu × Obsidian Use Case: Assign from your phone, run on your computer, read across devices.](docs/media/feishu-obsidian-use-case.jpg)

在「飞书连接」中开启 **远程桥接（Bridge）**（基于本机 `lark-cli` 出向长连接，支持随应用自启、macOS 菜单栏一键启停及休眠唤醒自动重连），个人飞书私聊就成为本机 Harness 的移动入口：

- **飞书管家（Concierge）+ 3 路并发 Worker**：热常驻轻量管家负责秒级回复、四分流路由、状态查询、审批协调与异步委派；业务任务在 3 路并发后台 Worker 池执行并完整沉淀在桌面可见会话里，互不阻塞。
- **私聊任务话题与在途纠偏**：管家派发后台任务时，主私聊自动发出进度卡并开启话题。话题内追问直达绑定会话，运行中的回复用作在途纠偏（`steer`）。话题回复兼容中文 Markdown 加粗。卡片页脚以行内代码突出设备、最近更新时间、已确认的模型和思考级别。会话空闲后，可用 `/model` 或 `/thinking` 调整该会话的下一轮。
- **面向手机端打磨的交互与可靠性**：支持 1.5 秒短连发聚合与纯素材暂存、语音 ASR 转写、图片与 30 MB 文件附件、合并转发消息展开、10 分钟无进展看门狗与实时思考/重试进度刷新，以及配置可选 `App Secret` 启用 OpenAPI 直连（自动回退 `lark-cli`）。
- **24 小时可审计审批与独立默认模型**：高风险操作与定时任务审批有效期 24 小时，批准、拒绝或超时后，卡片原地更新为可审计结果，显示原操作摘要、请求与决定时间、渠道和单号。桌面与管家审批同步回写。可分别配置「飞书管家模型」和「任务默认模型」，空白项各自跟随桌面最近一次设置。
- **衔接本地 CLI 与 Obsidian 跨端阅读**：任务在本机运行完成后，可直接将报告、图表或文件回传飞书，或经本机 CLI 写入你的 Obsidian 笔记库，通过 iCloud 同步到手机、iPad 与另一台 Mac 上随时查阅。

---

## 典型场景二：把整件事交给 Harness（多任务办公与知识沉淀）

![一封客户投诉交给 Harness，它调度工作流技能、办公工具、飞书和邮件，生成报告、同步进展并起草回信](docs/media/harness-8d-workflow.png)

收到客户投诉或订单异常，在邮件里点 **「交给 Harness」**，它可自动读取合规附件证据、调用你的工作流技能、生成可编辑 Word / Excel / PowerPoint / PDF / 离线 Mermaid 图表，再帮你起草客户回信（核对收件人、正文与附件后再发送）或确认后同步到飞书。前一步的结果直接用于下一步，整件事留在同一条会话里。[按此场景试一次](docs/user-guide.md#从客户投诉到报告和回信)

- **3 路并行会话与无锁只读浏览**：同一 Harness 窗口最多支持 **3 个会话同时并行运行**（侧栏以蓝色/琥珀色圆点标出运行与待确认状态，后台审批可一键跳转），运行期间可自由切换只读浏览其余历史会话，桌面与飞书共用单写者锁互不踩踏。
- **会话找回、提炼与双机同步**：支持离线全文检索、AI 结构化提炼（每一条决定和待办都可点回原文）、稳定会话 ID 跨对话引用、自然语言建文件夹与批量整理；签名 macOS 版支持通过 iCloud 在多台 Mac 间按「同步 / 本机」分区同步会话。[会话操作指南](docs/user-guide.md#查找和提炼会话)
- **通用办公与多媒体创作**：内置 Word / Excel / PowerPoint / PDF / HTML 打印与离线 Mermaid 12.4.1 绘图；可选内置「多媒体」插件支持多 Provider 生图、参考图编辑、语音合成（TTS）与零依赖原生语音输入（ASR）。[多媒体配置与用法](docs/user-guide.md#会话内生图与语音)
- **Skills 与本地定时任务**：在对话中把成熟流程与脚本沉淀为 Skill。团队技能的 GitHub 同步默认关闭，可在「技能」菜单按需开启。签名 macOS 版的「我的技能」支持 iCloud 同步与 50 版历史恢复。固定周期任务可交给本地定时任务（试验），通过卡片逐项确认时间、模型、文件与权限边界。[技能管理](docs/user-guide.md#管理和同步技能) · [定时任务](docs/user-guide.md#定时任务)

---

## 典型场景三：能源工程分析与可插拔专业子 App

![从逆变器 Excel 或 CSV 开始，Harness 调度示波器计算电量、可视化出图、办公工具生成 Word 周报，并衔接飞书群和邮件回复](docs/media/harness-engineering-workflow.png)

所有专业子 App 既能由 Harness 经 App2App 隔离进程编排调用，也能**脱离 AI 独立使用**；在示波器、可视化或邮件中均可一键 **「交给 Harness」**，把当前上下文带入对话：

- **示波器（Scope）**：面向百万行逆变器/储能 Excel & CSV 录波文件的高性能波形分析（pyqtgraph，时间按不带时区的本地时刻严格保真），支持双游标测差、极值追踪、可见区间统计、电量积分与条件事件识别，工程师可随时从结论回到原始录波复核。[查看示波器复核示例](docs/media/scope-cursors.png)
- **数据可视化（Visualizer）**：支持 Excel / CSV、文件夹合并与粘贴表格的多维交互出图（柱/折/饼/散点/帕累托/瀑布/雷达/组合图）、下钻与大表缓存，飞书表格数据统一由 Harness 经飞书技能读取并调度出图。
- **工业设备直连（Modbus TCP）**：导入设备与寄存器点表，实时只读采集解码数值，或通过 Harness 点表查询与已批准定时任务巡检读取。[Modbus TCP 配置与用法](docs/user-guide.md#modbus-tcp)
- **可扩展插件机制（按需启停）**：参考 Harness 扩展思路，多媒体等可选模块及定制化企业集成插件均支持在「应用 → 内置插件」中按需启停并重启生效，默认按需懒加载，与其他子 App 保持严格解耦。

---

## 多模型、系统集成与数据安全

- **模型自由与企业网关**：支持 Pi 服务商登录切换，也可接入企业 OpenAI 兼容模型网关（支持独立验证、视觉探针测试与最近使用记忆）。每个独立问题最多调用工具 80 次（其中可能改变数据的写入操作最多 40 次）。[设置自定义模型](docs/user-guide.md#自定义模型)
- **后台驻留与轻量切换**：从应用大厅或「应用」菜单按需懒加载子 App；空闲关窗释放资源，在途任务转入后台继续运行；关闭大厅后 macOS 常驻顶部菜单栏并隐藏 Dock，可随时唤回窗口、一键启停飞书桥接或安全退出。[启动与切换](docs/user-guide.md#启动与切换)
- **透明的数据去向**：录波分析、表格可视化、Modbus 局域网读数与本地办公文件处理均在本机离线完成；使用在线模型或连接飞书、邮箱、多媒体、iCloud 与外部接口时，必要上下文会发往你选择的服务商。高风险 Shell、外部写入、技能修改与收费生成需人工确认。同一问题处理过邮件、办公文件或外部接口返回等内容后，命中联网规则的 Shell 操作还会按目标域名要求确认。[数据与安全](docs/user-guide.md#数据与安全) · [第三方组件与对应源码](THIRD-PARTY.md)

## 文档

- [产品与架构复盘（2026-12-07）](docs/articles/2026-12-07-energymind-local-first-desktop-agent.md) · [完整功能规格](docs/features.md) · [使用指南](docs/user-guide.md) · [应用大厅图解](docs/application-hall.md)
- [数据与安全](docs/user-guide.md#数据与安全) · [问题反馈](docs/user-guide.md#问题反馈) · [第三方组件与许可](THIRD-PARTY.md) · [发行许可](LICENSE)
