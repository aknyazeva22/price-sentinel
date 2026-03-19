# 🛰️ Price Sentinel

AI-powered price monitoring agent that extracts prices from websites and detects below-threshold violations.

---

## Overview

**Price Sentinel** is a lightweight monitoring system designed to:

- Fetch product pages from websites
- Extract prices using an AI model
- Compare prices against configurable thresholds
- Send alerts when prices fall below expected values
- Store history for audit and analysis

This project is built as a **low-cost MVP**, with a focus on simplicity and extensibility.

---

## Tech Stack

- Python
- SQLite
- BeautifulSoup (HTML parsing)
- OpenAI API (LLM extraction)
- SMTP (email alerts)

## Setup

### 1. Clone the repository

```bash
git clone https://github.com/aknyazeva22/price-sentinel.git
cd price-sentinel
```
