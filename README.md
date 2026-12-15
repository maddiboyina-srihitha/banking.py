# banking.py
🏦 Banking Management System (Python, OOP)

A menu-driven, command-line banking application built in pure Python. It demonstrates core Object-Oriented Programming concepts (classes, inheritance, encapsulation, polymorphism, static and class methods) through a realistic banking workflow.

✨ Features
Customer registration with auto-generated IDs (CUST1, CUST2, ...)
Two account types
Savings Account: 4.5% interest rate, $500 minimum balance
Current Account: $1,000 overdraft limit, $10 charge per overdraft withdrawal
Deposit and withdraw with validation (positive amounts, sufficient balance)
Money transfer between any two accounts
Transaction history for every account
Interest calculation for savings accounts
Loan EMI calculator
View all accounts in the bank
🧠 OOP Concepts Demonstrated
Concept	Where it is used
Encapsulation	_balance is a protected attribute, accessed through get_balance()
Inheritance	SavingsAccount and CurrentAccount extend Account
Polymorphism / Method overriding	withdraw() and show_details() behave differently per account type
super()	Child classes reuse parent logic in __init__, withdraw, show_details
Static method	Bank.calculate_loan_emi() needs no instance
Class method / class variables	Bank.show_bank_info() uses bank_name and branch
Composition	A Customer has many Accounts; a Bank has many Customers and Accounts
🗂️ Class Structure
Account (base class)
├── SavingsAccount   → minimum balance, interest
└── CurrentAccount   → overdraft limit, overdraft charges

Customer             → holds personal info + list of accounts
Bank                 → manages customers, accounts, transfers, EMI
🚀 Getting Started
Prerequisites
Python 3.6 or higher (uses f-strings)
No external libraries required
Run the application
bash
python banking.py
📋 Menu Options
1.  Register Customer
2.  Create Account
3.  Deposit Money
4.  Withdraw Money
5.  Check Balance
6.  Transfer Money
7.  Show Account Details
8.  Show Transaction History
9.  Add Interest (Savings Only)
10. Calculate Loan EMI
11. Show All Accounts
12. Exit
🧪 Sample Usage
Choose 1 and register a customer. You get an ID such as CUST1.
Choose 2, enter CUST1, type savings, and deposit 1000. You get an account number such as ACC1001.
Choose 3 to deposit more money, or 4 to withdraw.
Choose 6 to transfer between accounts (for example ACC1001 to ACC1002).
Choose 8 to view the transaction history.
📐 Business Rules
Rule	Value
Savings: minimum opening deposit	$500
Savings: minimum balance after withdrawal	$500
Savings: interest rate	4.5%
Current: overdraft limit	$1,000
Current: overdraft charge	$10 per withdrawal that dips into overdraft
Deposit / withdrawal amount	Must be greater than 0
EMI Formula
EMI = P × r × (1 + r)^n / ((1 + r)^n − 1)

P = principal, r = monthly interest rate (annual rate / 12 / 100), n = number of months
⚠️ Known Limitations
Data is stored in memory only, so everything is lost when the program exits.
Non-numeric input for amounts or months will raise a ValueError.
EMI calculation fails with a ZeroDivisionError if the interest rate is 0.
main() runs on import, with no if __name__ == "__main__": guard.
There is no authentication or PIN check.
🔮 Future Improvements
Persist data using SQLite, Oracle SQL or JSON files
Add input validation and exception handling
Add login/PIN authentication
Add unit tests with unittest or pytest
Build a web interface (Flask or Django) or a GUI
Add account closing and monthly statements
📁 Project Structure
banking-system/
├── banking.py    # All classes and the CLI menu
└── README.md
👩‍💻 Author

Srihitha Maddiboyina GitHub: @srihitha-git27

📄 License

This project is open source and available for learning purposes.
