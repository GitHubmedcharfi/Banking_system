# Banking System

A simple console-based banking system developed in Java, demonstrating object-oriented programming concepts.

## Features

- Create customers and bank accounts.
- Support savings and checking accounts.
- Deposit and withdraw money.
- Apply interest to savings accounts.
- Manage checking account overdrafts.
- Track account transactions.
- Calculate the bank's total balance.
- Simulate credit card payments and wire transfers.

## Technologies

- Java
- Object-Oriented Programming (OOP)
- Java Platform Module System (JPMS)

## Run the Application

**Requirements:** JDK 9 or later.

From the project root directory, compile and run the application:

```bash
mkdir -p out
javac -d out $(find bank_system/src -name "*.java")
java --module-path out -m bank_system/tn.banquetunisie.bankingsystem.app.Main
```

The application runs in the terminal and demonstrates basic banking operations.

