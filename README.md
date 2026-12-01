HEAD 
# 🏦 Bank Management System

Bank Management System is a Java desktop application that simulates an ATM and basic banking workflow. New customers register through a three-page form (personal details, additional details, account type and services such as ATM card, internet banking and cheque book), after which the system generates a card number and PIN. Customers can then log in and perform deposits, withdrawals, fast cash, balance enquiries, PIN changes and view a mini statement. The GUI is built with Java Swing, and all data is stored in a MySQL database through JDBC.

---

## 📑 Table of Contents
- [Features](#-features)
- [Tech Stack](#-tech-stack)
- [Folder Structure](#-folder-structure)
- [Class Overview](#-class-overview)
- [Database Setup](#-database-setup)
- [Getting Started](#-getting-started)
- [Future Improvements](#-future-improvements)
- [License](#-license)

---

## ✨ Features

**New customer registration (3 pages)**
- **Page 1 – Personal Details:** name, father's name, date of birth, gender, email, marital status, address, city, state, PIN code
- **Page 2 – Additional Details:** religion, category, income, education, occupation, PAN no., Aadhar no., senior citizen status, existing account
- **Page 3 – Account Details:** account type (Saving, Current, Fixed Deposit, Recurring Deposit) and services (ATM Card, Internet Banking, Mobile Banking, Email & SMS Alert, Cheque Book, E-Statement)
- Generates a **16-digit card number** and a **4-digit PIN** after registration

**ATM operations after login**
- 💰 Deposit
- ➖ Withdrawal
- ⚡ Fast Cash
- 🔍 Balance Enquiry
- 🧾 Mini Statement
- 🔐 PIN Change

---

## 🛠 Tech Stack

| Area | Technology |
|------|------------|
| Language | Java |
| GUI | Java Swing (JFrame, ActionListener) |
| Database | MySQL |
| Connectivity | JDBC (MySQL Connector/J) |
| IDE | IntelliJ IDEA / Eclipse / NetBeans / VS Code |

---

## 📁 Folder Structure

```
Bank-Management-System/
├── src/
│   ├── BalanceEnquiry.java
│   ├── Conn.java
│   ├── Deposit.java
│   ├── FastCash.java
│   ├── Login.java
│   ├── MiniStatement.java
│   ├── PinChange.java
│   ├── SignUpOne.java
│   ├── SignUpTwo.java
│   ├── SignUpThree.java
│   ├── Transactions.java
│   ├── Witdrawl.java
│   └── Icon/            # logo and ATM images
├── bank_management_system.sql
└── README.md
```

---

## 🧩 Class Overview

| Class | Purpose |
|-------|---------|
| `Login` | Entry point. Card number and PIN login, and link to sign-up |
| `SignUpOne` | Page 1 of registration: personal details |
| `SignUpTwo` | Page 2 of registration: additional details |
| `SignUpThree` | Page 3 of registration: account type, services, card number and PIN generation |
| `Transactions` | Main ATM menu shown after login |
| `Deposit` | Handles deposit transactions |
| `Witdrawl` | Handles withdrawal transactions |
| `FastCash` | Quick withdrawal with fixed amounts |
| `BalanceEnquiry` | Shows the current balance |
| `MiniStatement` | Shows recent transactions |
| `PinChange` | Changes the account PIN |
| `Conn` | Creates the JDBC connection to MySQL |

---

## 🗄 Database Setup

The file `bank_management_system.sql` creates these tables:

| Table | Stores |
|-------|--------|
| `signup` | Personal details from page 1 |
| `signuptwo` | Additional details from page 2 |
| `signupthree` | Account type, card number, PIN and services from page 3 |
| `login` | Form number, card number and PIN used for login |
| `bank` | Transaction history (PIN, date, type, amount) |

---

## 🚀 Getting Started

### Prerequisites
- JDK 8 or higher (`java -version`)
- MySQL Server (or XAMPP)
- MySQL Connector/J (JDBC driver `.jar`)

### Steps

1. **Clone the project**
   ```
   git clone https://github.com/bhatirobin/Bank-Management-System.git
   cd Bank-Management-System
   ```

2. **Create the database** named `bank_management_system` in MySQL.
   ```sql
   CREATE DATABASE bank_management_system;
   ```

3. **Import the schema**
   ```
   mysql -u root -p bank_management_system < bank_management_system.sql
   ```

4. **Configure the connection** in `src/Conn.java` with your MySQL username and password.
   ```java
   DriverManager.getConnection("jdbc:mysql:///bank_management_system", "root", "your_password");
   ```

5. **Add MySQL Connector/J** (`mysql-connector-j.jar`) to the project folder or your IDE's libraries.

6. **Compile and run** (Windows):
   ```
   mkdir bin
   javac -cp ".;mysql-connector-j.jar" -d bin src\*.java
   java -cp "bin;src;mysql-connector-j.jar" Login
   ```
   Or open the project in your IDE and run `Login.java`.

---

## 🔮 Future Improvements
- Use `PreparedStatement` instead of string-built SQL queries to prevent SQL injection
- Store PINs as hashed values (for example BCrypt) instead of plain text
- Use proper data types (`DECIMAL`, `DATETIME`) in the database
- Rebuild the backend as a Spring Boot REST API with JPA and JWT authentication

---

## 📄 License
This project is open-source and available for educational purposes.

# Banking-Management-Application-
Account Management System is a console-based Java app that simulates basic banking: create accounts, deposit, withdraw, transfer funds and view account details. It demonstrates classes, encapsulation, collections and exception handling, runs on Java 8+ with no external libraries, and ships as an executable JAR.
 d85d1c6a54fcbcf9c69013602112ccaf5c9afaad
