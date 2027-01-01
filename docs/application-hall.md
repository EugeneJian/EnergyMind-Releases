# 应用大厅

打开 EnergyMind，创建或解锁[本机密钥库](user-guide.md#本机密钥库)后进入大厅。点 **Harness** 开始对话，或从「全部应用」打开子 App。可以在顶部搜索应用名称，也可以从「常用与运行中」回到已有窗口。

![EnergyMind 应用大厅示例](media/app-hall.png)

## 主要入口

| 入口 | 用途 |
| --- | --- |
| [Harness](user-guide.md#harness) | 开始或继续会话，用「＋」选择文件、技能、MCP 或 CLI。点顶栏的[AI 搜索](user-guide.md#查找和提炼会话)找回历史讨论，搜索和追问不保存为新会话。 |
| [密钥库](user-guide.md#本机密钥库) | 查看授权状态、轮换密钥或撤销本机授权。在「模型」中可[添加自定义模型](user-guide.md#自定义模型)，也可先保存草稿，稍后补录密钥。 |
| [示波器](user-guide.md#示波器) | 打开录波文件，对比通道、测量游标间的变化或查找事件。 |
| [可视化](user-guide.md#可视化) | 导入表格，分组汇总、下钻复核、标注图表并导出 PNG。 |
| [邮件](user-guide.md#邮件) | 连接邮箱、查阅邮件、处理附件和起草回复。 |
| [技能](user-guide.md#技能) | 查看和启停技能，导入、编辑和恢复自己的技能。 |
| [飞书连接](user-guide.md#飞书) | 用 `lark-cli` 登录并开启远程桥接。离开电脑时，可在对话的「···」里选[飞书接力](user-guide.md#任务排队与交付)。桌面审批和[已绑定话题的问答同步](user-guide.md#任务排队与交付)默认开启，可分别关闭。 |
| [MCP 连接](user-guide.md#mcp-连接) | 添加服务、检查工具、导入或导出不含密钥的连接清单。支持无需认证、自动或预注册 OAuth、查询参数 API Key、Bearer Token 和自定义 HTTP 请求头。 |
| [定时任务](user-guide.md#定时任务) | 管理本机定时计划，查看运行历史。 |

## 可选内置插件

在「应用 → 内置插件」中勾选需要的插件，重启 EnergyMind 后从大厅打开。

- [多媒体](user-guide.md#会话内生图与语音)用来设置生图、语音识别和朗读的服务与密钥，并支持语音输入。图片和语音直接在会话里请 Harness 生成。

读取 Modbus 等设备时，[连接相应的 MCP 服务](user-guide.md#从旧版-modbus-tcp-迁移)。

## 与 Harness 协同

分析录波或图表时，可以请 Harness [操作当前窗口](user-guide.md#harness-操作窗口)，自己拖动游标或调整图表，再让它按新状态复核。也可以直接在会话中交代任务，由 Harness 调用子 App 提供的能力并带回结果。

在「应用」菜单中可切换窗口或返回大厅。[了解窗口关闭后的行为](user-guide.md#启动与切换)

[返回产品首页](../README.md) · [完整功能清单](features.md) · [查看使用指南](user-guide.md)
