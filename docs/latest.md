# 固收+ 多资产温度计 · 2026-12-14

**综合温度：53.2（中性）**　20个交易日前：58.8

温度 0–100，越高越贵 / 越拥挤 / 未来预期回报越低。

| 资产 | 温度 | 状态 |
|---|---|---|
| 股票 | 16.6 | 极冷 |
| 纯债 | 79.0 | 偏热 |
| 转债 | 67.3 | 偏热 |
| 均值回归(偏债混基) | 52.5 | 中性 |
| 股债相对温度（股−债） | -62.4 | 股票相对便宜 |

## 因子明细

| 因子 | 原始值 | 温度 |
|---|---|---|
| 股权风险溢价 ERP | 3.55 | 23.0 |
| 股债利差(股息率−10Y) | 1.45 | 10.2 |
| 10Y国债收益率 | 1.51 | 100.0 |
| 10Y−7天逆回购 | 0.11 | 97.4 |
| 信用利差 | 25.51 | 51.8 |
| 等级利差 AA+−AAA | 13.70 | 44.1 |
| 转股溢价率 | 37.83 | 89.0 |
| 偏债混基3年年化 | 3.86 | 52.5 |

## 本次取数告警

- EDB利率 2026-11-26~2026-12-16: LEGACY_USAGE: wind-mcp-skill 已更新到 4.0.0：不再按 server_type 调用，也不再提供 list-tools / list-servers。请重新读取本 Skill 的 SKILL.md，改用两步：node scripts/cli.mjs search "<要查的数据>" 找到工具，再 node scripts/cli.mjs call <toolName> '<参数JSON>' 取数。
- PE 2026-11-26~2026-12-16: LEGACY_USAGE: wind-mcp-skill 已更新到 4.0.0：不再按 server_type 调用，也不再提供 list-tools / list-servers。请重新读取本 Skill 的 SKILL.md，改用两步：node scripts/cli.mjs search "<要查的数据>" 找到工具，再 node scripts/cli.mjs call <toolName> '<参数JSON>' 取数。
- 股息率 2026-11-26~2026-12-16: LEGACY_USAGE: wind-mcp-skill 已更新到 4.0.0：不再按 server_type 调用，也不再提供 list-tools / list-servers。请重新读取本 Skill 的 SKILL.md，改用两步：node scripts/cli.mjs search "<要查的数据>" 找到工具，再 node scripts/cli.mjs call <toolName> '<参数JSON>' 取数。
- 偏债混基 2026-11-26~2026-12-16: LEGACY_USAGE: wind-mcp-skill 已更新到 4.0.0：不再按 server_type 调用，也不再提供 list-tools / list-servers。请重新读取本 Skill 的 SKILL.md，改用两步：node scripts/cli.mjs search "<要查的数据>" 找到工具，再 node scripts/cli.mjs call <toolName> '<参数JSON>' 取数。
- 转债溢价率 2026-11-26~2026-12-16: LEGACY_USAGE: wind-mcp-skill 已更新到 4.0.0：不再按 server_type 调用，也不再提供 list-tools / list-servers。请重新读取本 Skill 的 SKILL.md，改用两步：node scripts/cli.mjs search "<要查的数据>" 找到工具，再 node scripts/cli.mjs call <toolName> '<参数JSON>' 取数。

![温度走势](temperature.png)

数据来源于万得 Wind 金融数据服务。
