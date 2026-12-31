# Salsabilah-Empire-OS

## Overview
Salsabilah-Empire-OS is the core automation and operational workflow system built for **SR Electronics Park** in Hatboalia, Chuadanga, developed by **Md. Al Amin Sohag**[span_0](start_span)[span_0](end_span). Designed around an **Industrial Resilience** vision, it standardizes retail billing, inventory tracking, customer outreach, and database structure into repeatable, automated pipelines that keep dealership operations accurate and resilient across multi-brand supply chains[span_1](start_span)[span_1](end_span).

## Key Features
* **Automated Billing & VAT Calculation (`billing.py`):** Generates invoices with 5% VAT calculation and discount handling for electronics sales and dealership orders[span_2](start_span)[span_2](end_span).
* **Inventory Catalog & Stock Tracking (`inventory_db.json`):** Tracks product SKUs, pricing in BDT, stock levels, stock status, and warranty terms across brands such as MyOne, Minister, and LG[span_3](start_span)[span_3](end_span).
* **Async Marketing Automation (`marketing_bot.py`):** Handles environment configuration via `dotenv`, logging, inactive customer lookup, promotional message generation, and asynchronous delivery workflows[span_4](start_span)[span_4](end_span).
* **Relational Database Schema (`schema.sql`):** Defines MySQL tables for users, products, customers, sales, and sale items with foreign keys and cascading deletes[span_5](start_span)[span_5](end_span).

## Technical Architecture
The system runs from `main.py` as the core entry point, invoking business modules such as `billing.py` alongside structured catalog data (`inventory_db.json`), relational storage (`schema.sql`), and asynchronous outreach (`marketing_bot.py`)[span_6](start_span)[span_6](end_span). Automated builds and execution checks are orchestrated via GitHub Actions (`.github/workflows/main.yml`, `OS-Deploy`) on `ubuntu-latest` with Python 3.10 triggered on repository pushes[span_7](start_span)[span_7](end_span).

## Getting Started
### Prerequisites
- Python 3.10+ (Python 3.x)[span_8](start_span)[span_8](end_span)
- Dependencies listed in `requirements.txt` (such as `python-dotenv` for environment configuration)[span_9](start_span)[span_9](end_span)

### Installation
```bash
git clone [https://github.com/Salsabilah/Salsabilah-Empire-OS.git](https://github.com/Salsabilah/Salsabilah-Empire-OS.git)
cd Salsabilah-Empire-OS
pip install -r requirements.txt
python main.py
