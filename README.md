# 💰 Expense Tracker

A simple Python Expense Tracker application that allows users to record expenses, calculate the total amount spent, and handle invalid inputs gracefully. This project demonstrates the fundamentals of loops, accumulators, exception handling, and the IPO (Input-Process-Output) model.

## 📌 Project Objective

The objective of this project is to build an expense tracking system where users can:

* Add multiple expense amounts
* Automatically calculate the running total
* Handle invalid inputs using exception handling
* Display the final total when the user exits

## 🚀 Features

* Add unlimited expense entries
* Displays the running total after each entry
* Uses the Accumulator Pattern (`total += amount`)
* Handles invalid inputs with `try-except`
* Uses a sentinel value (`done`) to exit the program
* Organized using functions and the standard Python entry point

## 🛠️ Technologies Used

* Python 3
* Google Colab / VS Code / Any Python IDE

## 📂 Project Structure

```text
Expense-Tracker/
│
├── expense_tracker.py
├── README.md
└── screenshots/
    └── output.png
```

## ▶️ How to Run

1. Clone the repository:

   ```bash
   git clone https://github.com/Nancy-ux07/Expense-Tracker.git
   ```

2. Navigate to the project folder:

   ```bash
   cd Expense-Tracker
   ```

3. Run the program:

   ```bash
   python expense_tracker.py
   ```

## 💻 Sample Output

```text
===== Expense Tracker =====

Enter expense amount (or type 'done' to finish): 250
Expense Added: ₹250.00
Current Total: ₹250.00

Enter expense amount (or type 'done' to finish): 150
Expense Added: ₹150.00
Current Total: ₹400.00

Enter expense amount (or type 'done' to finish): abc
❌ Invalid input! Please enter a valid number.

Enter expense amount (or type 'done' to finish): done

===== Expense Summary =====
Total Amount Spent: ₹400.00
Thank you for using Expense Tracker!
```

## 📖 Concepts Covered

* Variables
* Mathematical Operations
* Accumulator Pattern
* Loops (`while`)
* Functions
* User Input
* Exception Handling (`try-except`)
* Sentinel Values
* IPO (Input-Process-Output) Model

## 🎯 Learning Outcome

This project strengthened core Python programming concepts by implementing a real-world expense tracking application. It demonstrates how to maintain program state, process numerical data, validate user input, and build reliable command-line applications.

## 👩‍💻 Author

**Nancy Gupta**

AI & Machine Learning Engineering Student

GitHub: https://github.com/Nancy-ux07
