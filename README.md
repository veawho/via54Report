<!-- via54Lab-brand-header:start -->
<div align="center">
  <img src="./assets/via54-icon-128.png" width="84" height="84" alt="via54Report icon" />
  <br />
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/via54lab-lockup-horizontal-dark.svg" />
    <img src="./assets/via54lab-lockup-horizontal.svg" height="34" alt="via54Lab · Scalable Automation Lab" />
  </picture>
  <p><sub>Part of the <b>via54Lab · Scalable Automation Lab</b> Ecosystem · <a href="https://github.com/veawho">Explore All Tools</a></sub></p>
</div>

<!-- via54Lab-brand-header:end -->

<div align="center">

# via54Report

> **🌐 Language**: [🇨🇳 中文](#) (current) | [🇺🇸 English](./README_EN.md)
>
> _This document is in Chinese. For English, click above._

</div>

---

# via54Report — 销售报表自动填写与校对工具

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
