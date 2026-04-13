
# 💳 FinStream: Real-Time Banking System

![Java](https://img.shields.io/badge/Backend-Java-orange?logo=java\&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Framework-SpringBoot-6DB33F?logo=springboot)
![MySQL](https://img.shields.io/badge/Database-MySQL-4479A1?logo=mysql)
![Maven](https://img.shields.io/badge/Build-Maven-C71A36?logo=apachemaven)
![License](https://img.shields.io/badge/License-Academic-blue)

---

## 🌐 Overview

The **Real-Time Online Banking System** is a full-stack financial application designed to simulate core banking operations such as **account creation, transaction processing, and balance management**.

This system mimics real-world banking workflows by integrating **secure transaction handling, database persistence, and modular service architecture**, enabling customers to perform operations like deposits, withdrawals, transfers, and transaction inquiries in real time.

---

## 🚀 Features

* 🏦 **Account Management**

  * Open **Checking** and **Savings Accounts**
  * Maintain customer-linked account records

* 💰 **Transaction Processing**

  * Deposit and Withdraw funds
  * Transfer money between accounts
  * Automatic transaction recording

* 📊 **Account Overview Dashboard**

  * View real-time balances of both account types

* 🔍 **Transaction Inquiry**

  * Search transactions using **date range filters**

* 📈 **Interest Calculation**

  * Savings account interest computation

* 🔐 **Secure System Design**

  * AES encryption for sensitive data
  * Authentication-based access control

* 🧩 **Modular Tab-Based UI**

  * Account Overview
  * Open Account
  * Deposit
  * Withdraw
  * Transfer
  * Inquire Transactions

---

## 🏗️ Architecture

```text
        [ User Interface (HTML/CSS/React) ]
                        ↓
              Spring Boot REST APIs
                        ↓
          Business Logic (Java Classes)
     (CheckingAccount / SavingsAccount / Transactions)
                        ↓
                 MySQL Database
```

---

## 🗄️ Database Schema

### 📌 Tables

#### CheckingAccount

* CheckingAccountNumber (varchar)
* CustomerName (varchar)
* Balance (float)
* CustomerID (varchar)

#### SavingsAccount

* SavingsAccountNumber (varchar)
* CustomerName (varchar)
* Balance (float)
* InterestRate (float)
* CustomerID (varchar)

#### Transactions

* TransactionNumber (varchar)
* TransactionAmount (float)
* TransactionType (varchar)
* TransactionTime (varchar)
* TransactionDate (varchar)
* FromAccount (varchar)
* ToAccount (varchar)
* CustomerID (varchar)

---

## ⚙️ Core Functionalities

### 🔹 Account Operations

* Open new checking/savings accounts
* Initial deposit recorded as a transaction

### 🔹 Banking Transactions

* `deposit()` → Adds funds
* `withdraw()` → Deducts funds with validation
* `transfer()` → Moves funds between accounts

### 🔹 Savings Features

* `getBalance()` → Fetch current balance
* `calculateInterests()` → Compute interest

### 🔹 Transaction Services

* `recordTransaction()` → Logs every activity
* `searchTransaction()` → Filter by date range

---

## ⚙️ Setup & Run Instructions

### 1️⃣ Clone Repository

```bash
git clone https://github.com/your-username/online-banking-system.git
cd online-banking-system
```

### 2️⃣ Configure Database (MySQL)

```sql
CREATE DATABASE banking_system;
```

Update your application properties:

```
spring.datasource.url=jdbc:mysql://localhost:3306/banking_system
spring.datasource.username=root
spring.datasource.password=yourpassword
```

---

### 3️⃣ Build & Run Backend

```bash
mvn clean install
mvn spring-boot:run
```

---

### 4️⃣ Access Application

```
http://localhost:8080
```

---

## 📊 Example Workflow

```text
User Login
   ↓
Open Account (Checking/Savings)
   ↓
Initial Deposit Recorded
   ↓
Perform Transactions (Deposit / Withdraw / Transfer)
   ↓
View Account Overview
   ↓
Search Transactions by Date
```

---

## 🧠 Key Highlights

* ⚡ Real-time transaction updates with database persistence
* 🔄 Seamless integration between multiple account types
* 🧱 Strong object-oriented design using entity classes
* 🔐 Secure handling of user and transaction data
* 📊 Efficient querying for transaction history

---

## 🧩 Future Enhancements

* 📱 Mobile banking interface
* 🔔 Real-time notifications (SMS/Email)
* 🌐 API gateway for microservices architecture
* 🧾 Downloadable account statements (PDF)
* 🤖 Fraud detection using machine learning

---

## 🪪 Academic Context

This project was developed as part of a **Java-based coursework assignment**, implementing real-world banking use cases including:

* Account lifecycle management
* Financial transactions
* Database integration
* Multi-tab user interface design

---

## 👨‍💻 Author

**Saloni Singhania**

---

> 
