# Bank_Account_System
# 🏦 Bank Account Management System in C

A **console-based bank account management system** developed in **C language**.  
This program allows users to **create accounts, log in, check balance, and transfer money** between accounts with a simple and interactive interface.

---

## 🕹️ Features

- Create a **new bank account** with personal details (name, DOB, address, Aadhaar, phone number, etc.).  
- **Login system** to access user accounts securely.  
- **Check balance** and view transaction history.  
- **Transfer money** between users.  
- **Visual console interface** using `gotoxy()` for proper formatting.  
- Password input displayed as **masked characters** (`*`).  
- File handling to store user accounts and transaction records.  
- **Logout and multiple session support**.

---

## ⚙️ Technologies Used

- **Language:** C  
- **Libraries:** `stdio.h`, `stdlib.h`, `string.h`, `windows.h`, `conio.h`  
- **Concepts Demonstrated:**  
  - File handling (`fread`, `fwrite`)  
  - Structures for user and transaction data  
  - Console UI using `gotoxy()`  
  - Conditional statements, loops, and input validation  
  - Dynamic menus and navigation  

---

## 🚀 How to Run

1. Ensure **Windows OS** as the program uses `windows.h` and `conio.h`.  
2. Place the source code in a `.c` file (e.g., `bank_system.c`).  
3. Open a C compiler (Code::Blocks, Dev C++, or Visual Studio).  
4. Compile the code:  
   ```bash
   gcc bank_system.c -o bank_system
