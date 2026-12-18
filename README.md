Daily Expense Tracker & Cash Balance Manager

CSE 115 Lab – Final Project | Group 4

Introduction

Daily Expense Tracker & Cash Balance Manager is a simple console-based application developed using the C programming language. We made this project as part of our CSE 115 Lab Final Project.

The main purpose of this project is to help users keep track of their daily income and expenses. It also helps users know how much physical cash they have left in their wallets after spending money throughout the day.

Nowadays, people use different payment methods like cash, bKash, Nagad, bank cards and bank transfers. Sometimes it becomes difficult to keep track of all these payments separately. Our project tries to solve this problem by maintaining separate records for physical cash and digital transactions.

All amounts are recorded in Bangladesh Taka (BDT).

Group Members
Name	Student ID	Main Contribution
Sammya Saha	2631734042	Transaction management, adding, editing and deleting transactions, and file handling
Md Sabbir Hasan	2632743042	Daily records, wallet balance calculation, dashboard and day closing system
Both Members	–	Search, reports, CSV export, input validation and other common functions
Main Idea of the Project

The main idea behind our project is to calculate the actual amount of cash remaining in the user's wallet.

For example, if someone starts the day with 1,000 BDT, receives 500 BDT in physical cash and spends 300 BDT in cash, the expected wallet balance will be:

text
Expected Wallet Cash = Opening Cash + Cash Received - Cash Expenses

                     = 1000 + 500 - 300

                     = 1200 BDT


Digital payments are stored separately, so they do not affect the physical wallet balance.

At the end of the day, users can select the Close Day option and enter the actual amount of cash remaining in their wallets. The program then compares the actual cash with the expected cash and uses the closing balance as the opening balance for the next day.

Features of Our Project

Our program includes the following features:

1. Add Expense

Users can add their daily expenses by entering the amount, category, payment method and a short note.

Available categories:

Food
Transport
Tea/Coffee
Shopping
Bills
Family
Business
Medical
Entertainment
Other

2. Cash In / Money Received

Users can record money received from different sources. It also supports recording bank or ATM withdrawals as physical cash received.

Available sources:

Bank / ATM withdrawal
Salary / Income
Family / Friends
Refund
Other

3. View All Transactions

Displays all saved income and expense records in a formatted table.

4. Search Transactions

Users can search for a particular transaction using its date, category, source, payment method or note. The search is case-insensitive.

5. Today's Dashboard

Shows a summary of the current day's financial activities, including:

Opening wallet cash
Total physical cash received
Cash expenses
Digital expenses
ATM withdrawals
Current expected wallet balance
Day closing reminder

6. Edit a Transaction

Users can edit the amount or note of an existing transaction using its ID.

7. Delete a Transaction

Users can delete an existing transaction by entering its ID. The program also asks for confirmation before deleting.

8. Close Day

At the end of the day, users can enter the actual cash remaining in their wallets. The program calculates the difference between expected and actual cash and saves the closing balance for the next day.

9. Daily, Weekly and Monthly Reports

Users can view expense summaries for:

Today
Last 7 days
Current month

The reports include total expenses, cash and digital payment breakdowns, average expenses and category-wise totals.

10. Export CSV

Users can export all transaction records into a CSV file. The exported file can be opened using Microsoft Excel or other spreadsheet applications.

Technologies Used
Programming Language: C
Compiler: GCC
Libraries: Standard C libraries
File Handling: Text file and CSV file
Development Environment: Code::Blocks / Terminal

We mainly used C programming concepts such as:

Structures (struct)
Arrays
Functions
Pointers
File handling
String operations
Conditional statements
Loops
Input validation
Project Folder Structure
text
CSE-115-Group-4/
│
├── main.c
├── README.md
│
├── data/
│   ├── transactions.txt
│   ├── days.txt
│   └── transactions.csv
│
└── others/
    ├── Final_Report.docx
    ├── Project_Presentation.pptx
    └── Project_Demo.mp4


Note: The data folder should be created before running the program. The transaction and daily record files are created and updated by the program.

How to Run the Project
Using GCC

First, open the terminal in the project directory.

Create the data folder:

bash
mkdir data


Compile the program:

bash
gcc main.c -o expense


Run the program:

bash
./expense

Using Code::Blocks
Open Code::Blocks.
Create a new C console project or open an existing project.
Add the main.c file.
Make sure the data folder is available in the program's working directory.
Click Build and Run.

When the program runs for the first time, it asks the user to enter the starting wallet cash. After that, the user can start adding income and expenses.

What We Learned

While working on this project, we got practical experience with different concepts of C programming. We learned how to use structures to store transaction information, how to divide a large program into smaller functions and how to use file handling to save data permanently.

We also faced some challenges while calculating the wallet balance, managing daily records and handling different payment methods. Solving these problems helped us understand how C programming concepts can be used to build a practical application.

Conclusion

This project is our attempt to build a useful application using the C programming concepts we learned in our lab classes. It may not have a graphical user interface, but it can perform the basic tasks of a daily expense tracker through a simple console interface.

Through this project, we tried to apply our theoretical knowledge in a practical way and improve our programming and problem-solving skills.

Thank you for visiting our project!
