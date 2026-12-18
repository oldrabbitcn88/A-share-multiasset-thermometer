# 固收+ 多资产温度计 · 2026-12-18

**综合温度：53.8（中性）**　20个交易日前：56.8

温度 0–100，越高越贵 / 越拥挤 / 未来预期回报越低。

| 资产 | 温度 | 状态 |
|---|---|---|
| 股票 | 16.9 | 极冷 |
| 纯债 | 79.0 | 偏热 |
| 转债 | 64.9 | 偏热 |
| 均值回归(偏债混基) | 56.5 | 中性 |
| 股债相对温度（股−债） | -62.1 | 股票相对便宜 |

## 因子明细

| 因子 | 原始值 | 温度 |
|---|---|---|
| 股权风险溢价 ERP | 3.58 | 23.2 |
| 股债利差(股息率−10Y) | 1.37 | 10.6 |
| 10Y国债收益率 | 1.51 | 100.0 |
| 10Y−7天逆回购 | 0.11 | 98.8 |
| 信用利差 | 31.16 | 52.6 |
| 等级利差 AA+−AAA | 17.42 | 38.8 |
| 转股溢价率 | 31.17 | 85.4 |
| 偏债混基3年年化 | 3.95 | 56.5 |

## 本次取数告警

- 偏债混基 2026-11-29~2026-12-19: LEGACY_USAGE: wind-mcp-skill 已更新到 4.0.0：不再按 server_type 调用，也不再提供 list-tools / list-servers。请重新读取本 Skill 的 SKILL.md，改用两步：node scripts/cli.mjs search "<要查的数据>" 找到工具，再 node scripts/cli.mjs call <toolName> '<参数JSON>' 取数。
- 转债溢价率 2026-11-29~2026-12-19: LEGACY_USAGE: wind-mcp-skill 已更新到 4.0.0：不再按 server_type 调用，也不再提供 list-tools / list-servers。请重新读取本 Skill 的 SKILL.md，改用两步：node scripts/cli.mjs search "<要查的数据>" 找到工具，再 node scripts/cli.mjs call <toolName> '<参数JSON>' 取数。

![温度走势](temperature.png)

数据来源于万得 Wind 金融数据服务。
