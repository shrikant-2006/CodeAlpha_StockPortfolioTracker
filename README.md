# 💹 Stock Portfolio Tracker
### CodeAlpha Python Internship Task

![Python](https://img.shields.io/badge/Python-3.10%2B-blue?logo=python)
![OOP](https://img.shields.io/badge/Paradigm-OOP-green)
![CSV](https://img.shields.io/badge/Output-CSV-orange)
![License](https://img.shields.io/badge/License-MIT-lightgrey)

---

## 📌 Project Overview

**Stock Portfolio Tracker** is a beginner-friendly Python console application built as part of the **CodeAlpha Python Programming Internship**. It allows users to build a custom stock portfolio, calculate total investments, view a detailed summary, and export results to a CSV file — all using Object-Oriented Programming (OOP) principles.

---

## 🎯 Features

| Feature | Description |
|--------|-------------|
| 📋 Stock Catalog | Displays 4 available stocks with live hardcoded prices |
| ➕ Add Holdings | Enter stock symbol + quantity to build your portfolio |
| 💰 Investment Calc | Auto-calculates total value per stock and overall |
| 📊 Summary Table | Formatted console table with portfolio weight (%) |
| 📈 Insights | Highlights highest and lowest value holding |
| 💾 CSV Export | Saves full portfolio summary to `portfolio_summary.csv` |
| 🛡️ Error Handling | Catches invalid symbols, bad quantities, file I/O errors |

---

## 📦 Available Stocks

```
Symbol    Company              Price
AAPL      Apple Inc.           $180
TSLA      Tesla Inc.           $250
GOOGL     Alphabet Inc.        $150
MSFT      Microsoft Corp.      $350
```

---

## 🗂️ Project Structure

```
stock_portfolio_tracker/
│
├── stock_portfolio.py      # Main Python application
├── portfolio_summary.csv   # Auto-generated output (after running)
├── README.md               # Project documentation
└── requirements.txt        # Dependencies (standard library only)
```

---

## ⚙️ How to Run

### Prerequisites
- Python 3.10 or higher
- No external libraries needed (uses standard library only)

### Steps

```bash
# 1. Clone the repository
git clone https://github.com/yourusername/stock-portfolio-tracker.git

# 2. Navigate into the project folder
cd stock-portfolio-tracker

# 3. Run the application
python stock_portfolio.py
```

---

## 🖥️ Sample Run

```
============================================================
       💹  STOCK PORTFOLIO TRACKER  💹
          CodeAlpha Internship Project
============================================================
  Enter your name: John Doe

  📋  Available Stocks:
  ────────────────────────────────────
  Symbol     Company              Price
  ────────────────────────────────────
  AAPL       Apple Inc.           $180
  TSLA       Tesla Inc.           $250
  GOOGL      Alphabet Inc.        $150
  MSFT       Microsoft Corp.      $350

  Enter Stock Symbol: AAPL
  Enter quantity for AAPL: 10
  ✅  Added 10 share(s) of AAPL @ $180/share → $1800.00

  Add another stock? (yes/no): yes

  Enter Stock Symbol: TSLA
  Enter quantity for TSLA: 5
  ✅  Added 5 share(s) of TSLA @ $250/share → $1250.00

========================================================================
                      📊  STOCK PORTFOLIO SUMMARY
========================================================================
  Investor   : John Doe
  Date/Time  : 2024-07-01 14:30:00
  ──────────────────────────────────────────────────────────────────────
  Symbol      Qty    Price/Share     Total Value   Weight
  ──────────────────────────────────────────────────────────────────────
  AAPL         10         $180.00       $1800.00   59.02%
  TSLA          5         $250.00       $1250.00   40.98%
  ──────────────────────────────────────────────────────────────────────
                                   TOTAL  $3050.00
========================================================================

  📈  Highest Investment : AAPL  ($1800.00)
  📉  Lowest  Investment : TSLA  ($1250.00)
  🔢  Total Holdings     : 2 stock(s)
```

---

## 🏗️ OOP Design

```
Portfolio (class)
├── __init__(owner_name)
├── add_stock(symbol, quantity)     ← validates + creates Stock objects
├── total_investment (property)     ← sums all holdings
├── weight(stock)                   ← % of portfolio
├── display_summary()               ← formatted console output
└── save_to_csv(filename)           ← CSV export

Stock (class)
├── __init__(symbol, quantity, price)
└── total_value (property)          ← qty × price
```

---

## 📄 CSV Output Sample

```csv
Stock Portfolio Summary
Investor,John Doe
Date/Time,2024-07-01 14:30:00

Symbol,Company,Quantity,Price Per Share (USD),Total Value (USD),Portfolio Weight (%)
AAPL,Apple Inc.,10,180.00,1800.00,59.02
TSLA,Tesla Inc.,5,250.00,1250.00,40.98

TOTAL,,,3050.00,100.00
```

---

## 🛡️ Exception Handling

| Error Scenario | Handling |
|----------------|---------|
| Invalid stock symbol | `ValueError` with helpful message |
| Non-integer quantity | `ValueError` caught, user prompted to retry |
| Negative/zero quantity | `ValueError` with message |
| CSV write failure | `IOError` caught, error displayed |
| Empty portfolio | Guard checks before display/save |

---

## 🔭 Future Enhancements

- [ ] Fetch real-time prices via `yfinance` or Alpha Vantage API
- [ ] Add buy/sell functionality with profit/loss tracking
- [ ] Persistent storage with SQLite database
- [ ] Interactive charts using `matplotlib` or `plotly`
- [ ] Multi-user support with login system
- [ ] GUI interface using `tkinter` or `PyQt`
- [ ] Email portfolio report using `smtplib`

---

## 🧑‍💻 Author

**Your Name**  
CodeAlpha Python Programming Intern  
📧 your.email@example.com  
🔗 [LinkedIn](https://linkedin.com/in/yourprofile) | [GitHub](https://github.com/yourusername)

---

## 📜 License

This project is licensed under the **MIT License** — feel free to use and modify.

---

> *Built with ❤️ as part of CodeAlpha Internship — Python Programming Track*
