<!-- via54Lab-brand-header:start -->
<div align="center">
  <img src="./assets/via54-icon-128.png?v=62" alt="via54Report" width="64" height="64" />
  <br/>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/via54lab-mark-dark.svg?v=71" />
    <img src="./assets/via54lab-mark.svg?v=71" alt="54" height="36" />
  </picture>
  <p><strong>via54Report</strong></p>
</div>
<!-- via54Lab-brand-header:end -->

<div align="center">

# via54Report

> **🌐 Language**: [🇨🇳 中文](./README.md) | [🇺🇸 English](#) (current)
>
> _This document is in English. For Chinese, click above._

</div>

---

# via54Report — Sales Report Auto-Filling and Verification Tool

This project is a standalone tool for automated sales report processing, used to pull local data and automatically fill in and verify sales reports.

## 📋 Functional Modules

- **Data Extractors (`extractors/`)**: Responsible for extracting data from local Excel, CSV, image, or PDF data sources.
- **Template Fillers (`fillers/`)**: Responsible for accurately filling extracted data into target Excel/Word report templates.
- **Data Checkers (`checkers/`)**: Verify the accuracy of extraction and filling, and validate data logic consistency (such as summation, cross-comparison, etc.).
- **Feishu Notifications**: Send Feishu alerts via IPC/API integration with `via54Larkfix` when verification anomalies are detected.

## 🚀 Directory Structure

```
via54Report/
├── config/
│   └── report_templates/    # Various sales report templates (Excel/Word)
├── src/
│   ├── extractors/          # Data extractors
│   ├── fillers/             # Data fillers
│   ├── checkers/            # Verification logic
│   └── main.py              # CLI entry point
├── requirements.txt         # Dependency configuration
└── README.md                # Documentation
```

## 🛠️ Installation and Usage

```bash
# Install dependencies
pip install -r requirements.txt

# Run verification and filling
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
