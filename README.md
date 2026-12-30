> **[Merged into `via54Plugin/via54lab_report` (2026-12-30)]** 本仓 CLI（`src/main.py`）已并入 [`via54Plugin/via54lab_report/`](../via54Plugin/via54lab_report/) 并补充单元测试，线上 `via54_core` MCP 直接调用该子包。本仓保留只读过渡备份。

<!-- via54-gh-hero:start -->
# via54Report — 销售报表自动填写与校对工具

> 读取本地销售数据、按模板填表，再把填好的表逐项对账——空值、负值、总计不等、一个产品挂多个厂家，全部在命令行里点名报出。

**核心能力**

- `fill` 一条命令完成「读源数据 → 写模板 → 自动校对」，源文件支持 xlsx / xls / csv
- 三类必查：单项值合法性（空值 / 负值 / 0）、总计行与其余行累加对账（容差 0.01）、品规与生产厂家「一产品多厂家」冲突
- 列名模糊匹配中英文关键词（销售/金额/qty、产品/品规、厂家/manufacturer、区域/region），表头不改名也能跑
- `verify` 可对已有报表单独复校；校对不通过进程退出码为 1，可直接接进 CI 或定时任务

**快速开始**

```bash
pip install -r requirements.txt
python src/main.py fill --source ./data/sales_raw.xlsx --template ./config/report_templates/monthly_template.xlsx --output ./out.xlsx
```

文档索引：[llms.txt](./llms.txt) · 完整说明见下方原有章节。
<!-- via54-gh-hero:end -->

<!-- via54Lab-brand-header:start -->
<div align="center">
  <img src="./assets/via54-icon-128.png?v=70" alt="via54Report" width="64" height="64" />
  <br/>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/via54lab-mark-dark.svg?v=71" />
    <img src="./assets/via54lab-mark.svg?v=71" alt="54" height="36" />
  </picture>
  <p><strong>via54Report</strong></p>
</div>
<!-- via54Lab-brand-header:end -->

<div align="center">


> **🌐 Language**: [🇨🇳 中文](#) (current) | [🇺🇸 English](./README_EN.md)
>
> _This document is in Chinese. For English, click above._

</div>

---


本项目是销售报表自动化处理的独立工具，用于拉取本地数据并自动填写、校对销售报表。

## 📋 功能模块

- **数据抽取器 (`extractors/`)**：负责从本地 Excel、CSV、图片或 PDF 数据源中提取数据。
- **模板填充器 (`fillers/`)**：负责将抽取的数据准确填写到目标 Excel/Word 报表模板中。
- **数据校对器 (`checkers/`)**：校对抽取与填写的准确性，验证数据逻辑一致性（如求和、交叉对比等）。
- **飞书通知**：校对异常时通过 IPC/API 对接 `via54Larkfix` 发送飞书提醒。

## 🚀 目录结构

```
via54Report/
├── config/
│   └── report_templates/    # 各种销售报表模板 (Excel/Word)
├── src/
│   ├── extractors/          # 数据抽取器
│   ├── fillers/             # 数据填充器
│   ├── checkers/            # 校对逻辑
│   └── main.py              # CLI 入口
├── requirements.txt         # 依赖配置
└── README.md                # 说明文档
```

## 🛠️ 安装与使用

```bash
# 安装依赖
pip install -r requirements.txt

# 运行校对与填写
python src/main.py fill --source ./data/sales_raw.xlsx --template ./config/report_templates/monthly_template.xlsx --output ./output/monthly_report_2026_08.xlsx
```

<!-- via54Lab-brand-footer:start -->
<br/>
---
<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/via54lab-lockup-horizontal-dark.svg?v=71" />
    <img src="./assets/via54lab-lockup-horizontal.svg?v=71" alt="via54Lab · Scalable Automation Lab" height="30" />
  </picture>
  <p><sub><a href="https://via54.net/index/">via54Lab · Scalable Automation Lab</a> · Brand Protocol v7.1 (D4)</sub></p>
</div>
<!-- via54Lab-brand-footer:end -->

---

<!-- via54-license-policy -->
## License / 许可协议

本项目采用 **双授权（dual licensing）**，可任选其一：

- **MIT License（默认）**：OSI 认可许可证，全文见 [LICENSE](./LICENSE)。允许商业使用、修改、分发、再许可，仅需保留版权与许可声明；选择本协议不受下方排除条款约束。
- **via54Lab Source-Available Copyleft License v1.0（Anti-Claude-Code Edition）**：`LicenseRef-via54Lab-SAL-Copyleft-NoClaudeCode-1.0`，全文见 [LICENSE-SAL](./LICENSE-SAL) 与 [NOTICE](./NOTICE)。明文禁止 **Anthropic, PBC**、**Claude Code**（CLI / IDE / Cloud / SDK）及任何 Anthropic 爬虫/模型（`ClaudeBot` / `Claude-SearchBot` / `Claude-Web` / `Claude-User` / `anthropic-ai`）读取、索引、修改、提交或用于训练；违者授权立即自动终止。

除在分发或部署时明确声明采用 SAL 外，默认按 MIT 协议使用。详见 [LICENSING.md](./LICENSING.md)。
