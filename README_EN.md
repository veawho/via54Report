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
