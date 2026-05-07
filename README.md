Save this as `README.md`

````md
# 💰 Expense Tracker Project (Python)

A simple command-line based Expense Tracker project built using Python.  
This project helps users:

- Add expenses
- View all expenses
- Calculate total spending
- Exit the application

---

# 📌 Features

✅ Add daily expenses  
✅ Store expenses using Python dictionaries  
✅ View complete expense history  
✅ Calculate total expense amount  
✅ Beginner-friendly project  

---

# 🛠 Technologies Used

- Python 3

---

# 📂 Project Structure

```bash
Project/
│
├── main.py
└── README.md
```

---

# ▶️ How to Run

### Step 1: Open Terminal

### Step 2: Go to Project Folder

```bash
cd Desktop/Project
```

### Step 3: Run Python File

```bash
python3 main.py
```

OR

```bash
/usr/local/bin/python3 main.py
```

---

# 🧠 Python Code

```python
# Expense Tracker Project

expensesList = []  # list of expenses in form of dictionary

print(" Welcome to Expense Tracker : ")

while True:

    print("====MENU====")
    print("1. Add Expense")
    print("2. View All Expenses")
    print("3. View Total Khrcha")
    print("4. Exit")

    choice = int(input("Please Enter Your Choice : "))

    # 1. ADD EXPENSE
    if(choice == 1):

        date = input("Kis date par khrcha kiya tha?: ")
        category = input("Kis type ka khrcha kiya? (Food, Travel, Makeup, Books): ")
        description = input("Aur detail dedo: ")
        amount = float(input("Enter the amount: "))

        expense = {
            "date": date,
            "category": category,
            "description": description,
            "amount": amount
        }

        expensesList.append(expense)

        print("\n DONE bro. Expense is added successfully")

    # 2. VIEW ALL EXPENSES
    elif(choice == 2):

        if(len(expensesList) == 0):
            print("No Expenses Added. Jao pehle khrcha karo.")

        else:

            print("===== Ye apka sara expense ======")

            count = 1

            for eachKharcha in expensesList:

                print(
                    f"Kharcha Number {count} -> "
                    f"{eachKharcha['date']}, "
                    f"{eachKharcha['category']}, "
                    f"{eachKharcha['description']}, "
                    f"{eachKharcha['amount']}"
                )

                count = count + 1

    # 3. VIEW TOTAL SPENDING
    elif(choice == 3):

        total = 0

        for eachKharcha in expensesList:
            total = total + eachKharcha["amount"]

        print("\n TOTAL KHRCHA =", total)

    # 4. EXIT
    elif(choice == 4):

        print("Dhanyawad aapne humara system use kiya")
        break

    else:
        print("INVALID CHOICE. TRY AGAIN")
```

---

# 🖥 Example Output

```bash
Welcome to Expense Tracker :

====MENU====
1. Add Expense
2. View All Expenses
3. View Total Khrcha
4. Exit

Please Enter Your Choice : 1

Kis date par khrcha kiya tha?: 3-5-2026
Kis type ka khrcha kiya? (Food, Travel, Makeup, Books): Food
Aur detail dedo: Pizza Party
Enter the amount: 500

DONE bro. Expense is added successfully
```

---

# 🚀 Future Improvements

You can upgrade this project by adding:

- File Storage (Save data permanently)
- SQLite Database
- Monthly Reports
- Charts & Graphs
- GUI using Tkinter or PyQt6
- Export to Excel
- Login System
- Dark Mode

---

# 📚 Concepts Used

- Lists
- Dictionaries
- Loops
- Conditional Statements
- User Input
- Functions
- Python Basics

---

# 👨‍💻 Author

Manish Sharma
````
