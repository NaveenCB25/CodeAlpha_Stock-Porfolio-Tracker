# 📈 Stock Portfolio Tracker

## CodeAlpha Python Programming Internship - Task 2

### Project Title

**Stock Portfolio Tracker**

### Description

The Stock Portfolio Tracker is a console-based Python application that allows users to manage their stock investments. Users can enter stock symbols and quantities, calculate the value of their investments based on predefined stock prices, and optionally save the portfolio summary to a text file.

---

## Features

* Displays available stocks and their market prices.
* Accepts stock symbols and quantities from the user.
* Calculates individual stock values.
* Calculates total portfolio value.
* Supports duplicate stock entries.
* Validates user inputs.
* Saves portfolio summary to a `.txt` file.
* User-friendly console interface.

---

## Technologies Used

* Python 3
* Dictionary
* Functions
* Loops
* Conditional Statements
* Input/Output Operations
* File Handling
* Exception Handling

---

## Predefined Stocks

| Symbol | Company Name    | Price ($) |
| ------ | --------------- | --------: |
| AAPL   | Apple Inc.      |    175.50 |
| TSLA   | Tesla Inc.      |    220.00 |
| GOOGL  | Alphabet Inc.   |    140.25 |
| MSFT   | Microsoft Corp. |    380.75 |
| AMZN   | Amazon.com Inc. |    145.10 |

---

## Algorithm

1. Store stock prices in a dictionary.
2. Display available stocks and their prices.
3. Ask the user how many different stocks they own.
4. Accept stock symbols and quantities.
5. Calculate investment value for each stock.
6. Calculate total portfolio value.
7. Display the portfolio summary.
8. Ask the user whether to save the summary to a text file.
9. Save the portfolio summary to `portfolio_summary.txt`.

---

## Sample Input

```text
How many different stocks do you own in your portfolio? 3

Enter stock symbol (e.g., AAPL): AAPL
Enter quantity of AAPL shares: 5

Enter stock symbol (e.g., TSLA): TSLA
Enter quantity of TSLA shares: 2

Enter stock symbol (e.g., MSFT): MSFT
Enter quantity of MSFT shares: 4

Would you like to save this summary to a text file? y
```

## Sample Output

```text
=========================================================
                    STOCK PORTFOLIO SUMMARY
=========================================================
 Symbol     | Price ($)   | Quantity    | Value ($)
---------------------------------------------------------
 AAPL       | $175.50     | 5.0000      | $877.50
 TSLA       | $220.00     | 2.0000      | $440.00
 MSFT       | $380.75     | 4.0000      | $1523.00
---------------------------------------------------------
 TOTAL PORTFOLIO VALUE:                | $2840.50
=========================================================

[Success] Portfolio summary successfully saved to
portfolio_summary.txt

Thank you for using the Stock Portfolio Tracker!
```

---

## Project Structure

```text
STOCK_PORTFOLIO_TRACKER/
│
├── portfolio_tracker.py
├── portfolio_summary.txt
└── README.md
```

---

## How to Run

Open the terminal and execute:

```bash
python portfolio_tracker.py
```

or

```bash
py portfolio_tracker.py
```

---

## Concepts Used

* Dictionary
* Input and Output
* Functions
* Loops
* If-Else Statements
* Arithmetic Operations
* File Handling
* Exception Handling

---

## Author

**Naveena C B**

CodeAlpha Python Programming Internship

Task 2 – Stock Portfolio Tracker
