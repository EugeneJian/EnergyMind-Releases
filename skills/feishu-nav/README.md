# 飞书工作导航（Project Management）

用自己的飞书多维表格管理工作入口。在 Harness 中选中 `feishu-nav`，就可以通过导航定位项目简报、查询原始记录或核对资料更新时间。

## 首次使用

1. 在 Mac 上检查 `SKILL.md` 和配套文件，把完整的 `feishu-nav` 文件夹拖入「技能」，保存到「我的技能」。从 5.2.48 起，EnergyMind 不再从 GitHub 自动更新这份副本。更新时请先核对本地改动。
2. 在「飞书连接」完成 `lark-cli` 登录，确认该账号能访问导航表和要查询的原始资料。
3. 在会话中提供自己的导航表链接。需要反复使用时，可在个人副本中填写[导航表入口](SKILL.md#导航表入口)。共享技能前请移除私有链接和标识符。

## 使用示例

- 「这是我的导航表，帮我找到项目简报，核对最新进度并注明查询日期。」
- 「核对导航里这三份资料的实际更新时间，先列出差异，等我确认再更新。」

默认只读。字段映射和更新约定见 [SKILL.md](SKILL.md)。随附的[拓扑审计脚本](references/ssot-audit.md)供上游多工具部署使用，在 EnergyMind 中导入和使用技能无需运行。

## 来源

本技能于 2026-11-26 从 [EugeneJian/grt-agent-skills 的 feishu-nav](https://github.com/EugeneJian/grt-agent-skills/tree/main/feishu-nav) 导入，提交 `49dc345`。本公开版本由使用者自行指定导航表和资源。

License：MIT
