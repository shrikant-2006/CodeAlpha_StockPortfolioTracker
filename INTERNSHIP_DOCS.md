# 📚 Stock Portfolio Tracker – Complete Internship Documentation
### CodeAlpha Python Internship | Task Reference Guide

---

## 1. 🐙 GitHub Repository Description

> **Short description (for GitHub "About" field):**

```
📈 Stock Portfolio Tracker | Python CLI app built for CodeAlpha Internship.
Tracks stock investments, calculates total portfolio value with weight %,
and exports results to CSV. Uses OOP, exception handling, and modular design.
#Python #OOP #StockMarket #CodeAlpha
```

> **GitHub Topics / Tags:**
```
python  oop  stock-portfolio  csv  cli  codealpha  internship  finance  beginner-project
```

---

## 2. 💼 LinkedIn Post

```
🚀 Excited to share my latest Python project — Stock Portfolio Tracker! 📈

As part of my Python internship at CodeAlpha, I built a complete
command-line application that:

✅ Tracks stock investments across AAPL, TSLA, GOOGL & MSFT
✅ Calculates total portfolio value and % weight of each holding
✅ Exports a detailed summary to CSV with timestamp
✅ Follows OOP principles with Stock and Portfolio classes
✅ Handles all invalid inputs with proper exception handling

💡 Key Concepts Applied:
• Object-Oriented Programming (OOP)
• Python classes, properties & methods
• Exception handling (ValueError, IOError)
• File I/O with the csv module
• Modular function design
• Type hints & docstrings

This project taught me how clean code structure and OOP can make even a
small script professional and scalable. 🎯

🔗 GitHub: https://github.com/yourusername/stock-portfolio-tracker

Huge thanks to the CodeAlpha team for this opportunity! 🙌

#Python #OOP #CodeAlpha #Internship #Programming #StockMarket
#BeginnerProject #PythonDeveloper #Learning #100DaysOfCode
```

---

## 3. 🧠 Project Explanation

### What does this project do?
The **Stock Portfolio Tracker** is a command-line Python application that
allows a user to:
1. View available stocks and their current (hardcoded) prices
2. Select stocks and specify how many shares they own
3. See a formatted summary of their portfolio including total investment
4. Save that summary to a `.csv` file for records

### How does the code work — step by step?

| Step | What Happens |
|------|-------------|
| 1 | `run_portfolio_tracker()` is called as the entry point |
| 2 | Available stocks are displayed via `display_available_stocks()` |
| 3 | User enters symbol + quantity in a loop via `get_stock_input()` |
| 4 | Each input creates a `Stock` object stored in a `Portfolio` |
| 5 | `portfolio.display_summary()` renders a formatted table |
| 6 | `portfolio.save_to_csv()` writes the data to a CSV file |

### Core classes and their responsibilities

**`Stock` class**
- Stores `symbol`, `quantity`, `price`
- Has a `value` *property* that computes `price × quantity` on-the-fly
- `__str__` for clean printing

**`Portfolio` class**
- Holds a `list[Stock]` called `holdings`
- `add_holding()` validates and adds a Stock
- `total_investment` *property* sums all stock values
- `weight_of()` returns the % share of a holding
- `display_summary()` prints a formatted table
- `save_to_csv()` writes to file with headers and timestamp

---

## 4. 🗺️ Flowchart Explanation

```
START
  │
  ▼
Display welcome banner
  │
  ▼
Display available stocks + prices
  │
  ▼
┌─────────────────────────────┐
│  Prompt: Enter stock symbol │◄──────────────────────┐
└────────────┬────────────────┘                        │
             │                                         │
       ┌─────▼──────┐                                  │
       │   "done"?  │──YES──► Exit input loop          │
       └─────┬──────┘                                  │
             │ NO                                       │
       ┌─────▼──────────────────┐                      │
       │  Symbol in STOCK_PRICES│                      │
       └──┬──────────────────┬──┘                      │
         YES                 NO                        │
          │                  │                         │
          │            Print error ──────────────────► Retry
          │
  ┌───────▼─────────────────┐
  │  Prompt: Enter quantity │
  └───────┬─────────────────┘
          │
    ┌─────▼────────────┐
    │  Valid integer   │
    │  and > 0 ?       │
    └──┬───────────┬───┘
      YES          NO
       │            │
       │      Print error ─────────────────────────► Retry
       │
  ┌────▼─────────────────────────────────┐
  │  Create Stock(symbol, quantity, price)│
  │  Append to Portfolio.holdings        │
  └────┬─────────────────────────────────┘
       │
       └──────────────────────────────────────────► Back to top

EXIT INPUT LOOP
  │
  ▼
Portfolio empty? ──YES──► Print warning ──► END
  │ NO
  ▼
Calculate total_investment
Calculate weight% for each holding
Display formatted summary table
  │
  ▼
Save to CSV? (user prompt)
  ├── YES ──► Write CSV file ──► Print success message
  └── NO  ──► Skip
  │
  ▼
Print farewell message
  │
END
```

---

## 5. ❓ 20 Viva Questions & Answers

### Python Fundamentals

**Q1. What is a dictionary in Python? How is it used here?**
> A dictionary stores key-value pairs. Here, `STOCK_PRICES = {"AAPL": 180, ...}` maps
> ticker symbols (keys) to share prices (values). It allows O(1) lookup by symbol name.

**Q2. What are type hints? Give an example from this project.**
> Type hints annotate variables/parameters with expected types.
> Example: `def add_holding(self, symbol: str, quantity: int) -> None:`
> They don't enforce types at runtime but improve readability and IDE support.

**Q3. What is a property in Python and why is `value` a property in `Stock`?**
> A `@property` makes a method behave like an attribute. `value` is a property because
> its result depends on `price` and `quantity`; computing it on-demand is more Pythonic
> than storing it separately and risking it becoming stale.

**Q4. Explain the difference between `__str__` and `__repr__`.**
> `__str__` returns a human-readable string (used by `print()`).
> `__repr__` returns an unambiguous developer-facing representation.
> We use `__str__` so `print(stock)` shows a neat formatted line.

---

### OOP Concepts

**Q5. Why did you separate `Stock` and `Portfolio` into two classes?**
> **Single Responsibility Principle (SRP)**: `Stock` only knows about one holding;
> `Portfolio` manages the collection. This separation makes each class easier to
> test, extend, and understand independently.

**Q6. What is encapsulation? Where is it applied?**
> Encapsulation hides internal data and exposes only necessary interfaces.
> `Portfolio.holdings` is the internal list; outsiders interact through
> `add_holding()` (which validates input) rather than modifying the list directly.

**Q7. What is abstraction in this project?**
> The user calls `portfolio.display_summary()` without knowing how totals or
> weights are computed. The implementation details are hidden behind a simple method name.

**Q8. Could this project be extended with inheritance? Give an example.**
> Yes. We could create a base class `BasePortfolio` with common methods, then
> `CryptoPortfolio(BasePortfolio)` and `StockPortfolio(BasePortfolio)` as subclasses
> for different asset types.

---

### Exception Handling

**Q9. What exceptions are handled in this project?**
> - `ValueError` – non-integer quantity input, unknown stock symbol, qty ≤ 0
> - `IOError` – failure to write the CSV file (disk full, permission denied, etc.)

**Q10. What is the difference between `raise` and `raise … from e`?**
> `raise IOError(msg) from e` chains exceptions so the original traceback is
> preserved. This helps debugging by showing both the cause and the new exception.

**Q11. Why is recursion used in `get_stock_input()` for retry? Is there a risk?**
> Recursion keeps the code concise, but deep recursion (many wrong inputs) could
> cause a `RecursionError`. A production-grade solution would use a `while True` loop.
> For an internship project, recursion depth is negligible.

---

### File I/O

**Q12. What module is used for CSV and how does it work?**
> Python's built-in `csv` module. `csv.writer(f)` creates a writer object;
> `writer.writerow(list)` writes one row. The module handles delimiter escaping
> and quoting automatically.

**Q13. Why use `newline=""` in `open()` for CSV?**
> On Windows, Python adds a `\r\n` newline; the `csv` module also adds one,
> resulting in blank lines. `newline=""` prevents Python from translating line
> endings so the `csv` module has full control.

**Q14. What is `os.path.abspath()` used for?**
> Converts a relative path like `"portfolio_summary.csv"` to an absolute path
> like `"/home/user/project/portfolio_summary.csv"`, making the success message
> more informative for the user.

---

### Code Quality

**Q15. What are docstrings and why are they important?**
> Docstrings are triple-quoted strings at the top of modules, classes, and
> functions. They explain *what* the code does (not *how*). Tools like `help()`,
> Sphinx, and IDEs use docstrings to generate documentation automatically.

**Q16. What is the purpose of `if __name__ == "__main__":`?**
> It ensures `run_portfolio_tracker()` only runs when the script is executed
> directly, not when it is imported as a module. This allows the classes and
> functions to be reused in other files without side effects.

**Q17. What does `f"{value:>10.2f}"` mean in an f-string?**
> `:>10` right-aligns in a field of width 10; `.2f` formats as a float with
> 2 decimal places. This keeps table columns neatly aligned.

---

### Project Design

**Q18. How would you add a new stock (e.g., AMZN) to this project?**
> Simply add `"AMZN": 185.0` to the `STOCK_PRICES` dictionary at the top.
> No other code needs to change because the rest of the application is driven
> by that dictionary dynamically.

**Q19. What improvement would you make to get live stock prices?**
> Replace the hardcoded dictionary with a call to the `yfinance` library:
> ```python
> import yfinance as yf
> price = yf.Ticker("AAPL").fast_info["last_price"]
> ```
> This would give real-time market data.

**Q20. How would you test this project using unit tests?**
> Using Python's `unittest` module:
> ```python
> def test_stock_value(self):
>     s = Stock("AAPL", 10, 180.0)
>     self.assertEqual(s.value, 1800.0)
>
> def test_invalid_symbol_raises(self):
>     p = Portfolio()
>     with self.assertRaises(ValueError):
>         p.add_holding("XYZ", 5)
> ```

---

## 6. 📄 Resume Project Description

> *(Use this in your Resume / CV under Projects section)*

---

**Stock Portfolio Tracker** | Python | OOP | CSV | CLI  
*CodeAlpha Python Internship Project* | June 2025

- Developed a command-line portfolio tracker in Python using Object-Oriented
  Programming with `Stock` and `Portfolio` classes, properties, and encapsulation.
- Implemented comprehensive input validation and exception handling (`ValueError`,
  `IOError`) to ensure robust user experience.
- Automated CSV report generation using Python's built-in `csv` module, including
  portfolio weights, timestamps, and formatted totals.
- Followed PEP 8 style conventions, added docstrings to all classes and functions,
  and applied type hints throughout the codebase.
- **Tech Stack:** Python 3.10 · `csv` · `os` · `datetime` · OOP Design Patterns

---

## 7. 🔮 Future Enhancements

| # | Enhancement | Library/Tool |
|---|-------------|--------------|
| 1 | **Live stock prices** via Yahoo Finance API | `yfinance` |
| 2 | **Buy / Sell transactions** with P&L tracking | Custom logic |
| 3 | **Pie chart** of portfolio allocation | `matplotlib` |
| 4 | **Persistent storage** – load previous portfolios | `json` / SQLite |
| 5 | **Multi-currency** support (USD, EUR, INR) | `forex-python` |
| 6 | **GUI front-end** with Tkinter or PyQt | `tkinter` / `PyQt6` |
| 7 | **Web interface** with Flask + HTML dashboard | `flask` |
| 8 | **Price alerts** when a stock hits a target | `smtplib` / Telegram Bot |
| 9 | **Unit tests** for all classes and functions | `unittest` / `pytest` |
| 10 | **Packaging & CLI flags** (`--symbols AAPL TSLA`) | `argparse` |
