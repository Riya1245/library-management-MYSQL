# 📚 Library Management System (SQL-Based)

## 📌 Overview

This project implements a **Library Management System** using SQL. It supports managing books, authors, members, and their loan records. The system is designed to track borrowed, returned, and overdue books, along with analytical views for reporting.

---

## 🧱 Tech Stack

- **Database**: MySQL / PostgreSQL compatible SQL
- **Features Used**:
  - Table creation with foreign keys and constraints
  - Views for reporting
  - Check constraints for loan status
  - Default values and timestamp handling

---

## 📁 Project Structure

library-management-system/
├── sql/
│ └── library_schema.sql
├── README.md
└── report/
└── project_report.md (optional)


---

## ✅ Features

- 📖 **Books & Authors** (many-to-many via `BookAuthors`)
- 👥 **Members** with contact info
- 📆 **Loans** with loan/return/due tracking
- ⚠️ **Overdue tracking**
- 👁️ Views for current loans, overdue loans, borrow count, and member overdue count
- 📤 **Notification table** for future extension

---

## 📊 Views and Reports

### 🔹 Current Loans View

```sql
CREATE VIEW v_current_loans AS
SELECT l.loan_id, b.title, m.full_name AS member_name, l.loan_date, l.due_date
FROM Loans l
JOIN Books b ON l.book_id = b.book_id
JOIN Members m ON l.member_id = m.member_id
WHERE l.return_date IS NULL;

🔹 Overdue Loans View
CREATE VIEW v_overdue_loans AS
SELECT l.loan_id, b.title, m.full_name AS member_name, l.due_date
FROM Loans l
JOIN Books b ON l.book_id = b.book_id
JOIN Members m ON l.member_id = m.member_id
WHERE l.return_date IS NULL AND l.due_date < CURRENT_DATE;

🔹 Most Borrowed Books
SELECT b.title, COUNT(l.loan_id) AS times_borrowed
FROM Books b
JOIN Loans l ON b.book_id = l.book_id
GROUP BY b.title
ORDER BY times_borrowed DESC;

🔹 Members With Most Overdue Loans
SELECT m.full_name, COUNT(*) AS overdue_loans
FROM Members m
JOIN Loans l ON m.member_id = l.member_id
WHERE l.return_date IS NULL AND l.due_date < CURRENT_DATE
GROUP BY m.full_name;

🚀 How to Run

Clone the repository:

git clone https://github.com/yourusername/library-management-system.git


Open your SQL client (MySQL Workbench, DBeaver, etc.)

Run the script located at:

sql/library_schema.sql

🗒️ Notes

Compatible with most SQL databases (MySQL 8+, PostgreSQL with minor changes)

Uses CURRENT_DATE, INTERVAL, and CHECK constraints

Extendable with triggers or procedures for automated overdue notifications
