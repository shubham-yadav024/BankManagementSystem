# Bank Account Management System (Java Swing + JDBC)

![repo-size](https://img.shields.io/badge/size-small-green) ![lang-java](https://img.shields.io/badge/lang-Java-orange) ![license-MIT](https://img.shields.io/badge/license-MIT-blue)

A simple desktop banking system built with Java Swing and MySQL. Suitable as a beginner-to-intermediate project for portfolios and interviews.

## Features
- User registration and login
- Deposit and withdraw functionality
- Transaction records (stored in MySQL)
- Clean Swing-based GUI

## Demo / Screenshots
<!-- Replace placeholder.png with your real screenshots after running the app -->
![screenshot-placeholder](screenshots/placeholder.png)

## Setup (step-by-step)
1. Install Java JDK 8+ and MySQL.
2. Import `database.sql` into your MySQL (use MySQL Workbench or command line).
3. Update DB credentials in `src/DBConnection.java` (USER and PASS).
4. Add MySQL Connector/J to your project classpath (put in `lib/` or configure in IDE).
5. Compile and run:
   - In IDE: open as Java project, run `Main.java`
   - Or command line (after adding mysql-connector jar):
     ```
     javac -cp .:lib/mysql-connector-java.jar src/*.java
     java -cp .:lib/mysql-connector-java.jar src.Main
     ```
6. Register a new user and test deposit/withdraw features.

## Files
- `src/` - Java source files
- `database.sql` - MySQL schema
- `LICENSE` - MIT License
- `.gitignore` - files to ignore for Git
- `screenshots/placeholder.png` - placeholder screenshot to replace with your own

## Author
Shubham Kumar Yadav
