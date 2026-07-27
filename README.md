# 📚 Library Management System using SQL (PostgreSQL)

<p align="center">

![PostgreSQL](https://img.shields.io/badge/PostgreSQL-Database-blue?style=for-the-badge&logo=postgresql)
![SQL](https://img.shields.io/badge/SQL-Advanced-success?style=for-the-badge)
![Database Design](https://img.shields.io/badge/Database-Design-orange?style=for-the-badge)
![GitHub](https://img.shields.io/badge/GitHub-Portfolio-black?style=for-the-badge&logo=github)
![Status](https://img.shields.io/badge/Project-Completed-brightgreen?style=for-the-badge)

</p>

---

# 📖 Project Overview

The **Library Management System** is a SQL-based database project developed using **PostgreSQL** to simulate the day-to-day operations of a modern library. The project demonstrates how a relational database can efficiently manage books, library members, employees, book issuance, and return transactions while maintaining data integrity through primary keys and foreign key relationships.

The database is designed following normalization principles and relational database concepts, making it suitable for handling real-world library operations.

Beyond database creation, the project includes comprehensive SQL analysis using **SELECT statements, filtering, sorting, aggregate functions, joins, subqueries, GROUP BY, HAVING clauses, Common Table Expressions (CTEs), and business-oriented SQL queries** to derive meaningful insights from the stored data. :contentReference[oaicite:0]{index=0}

---

# 🎯 Project Objectives

The primary objectives of this project are:

- Design a normalized relational database for a library.
- Build relationships using Primary Keys and Foreign Keys.
- Store and manage information about books, members, employees, book issues, and returns.
- Perform data validation to ensure data consistency.
- Execute business-oriented SQL queries to answer operational questions.
- Demonstrate practical SQL skills applicable to real-world business scenarios.
- Strengthen understanding of relational database management using PostgreSQL.

---

# 💼 Business Problem

Managing a library manually becomes increasingly difficult as the number of books, members, and transactions grows.

Some common operational challenges include:

- Tracking issued and returned books.
- Managing book availability.
- Maintaining accurate member records.
- Monitoring employee activities.
- Identifying popular books.
- Measuring branch-level performance.
- Generating reports for management.

This project addresses these challenges by creating a structured relational database capable of storing, organizing, and analyzing library operations efficiently.

---

# 🚀 Key Features

✔ Relational Database Design

✔ Six Interconnected Tables

✔ Primary Key & Foreign Key Constraints

✔ Data Validation Queries

✔ Business-Oriented SQL Analysis

✔ Aggregate Functions

✔ Multi-table JOIN Operations

✔ Subqueries

✔ GROUP BY & HAVING

✔ Sorting & Filtering

✔ Realistic Business Case Scenarios

✔ PostgreSQL Implementation

---

# 🛠️ Technology Stack

| Category | Technology |
|-----------|------------|
| Database | PostgreSQL |
| Language | SQL |
| Database Type | Relational Database |
| ER Diagram | PostgreSQL ERD Tool |
| Version Control | Git & GitHub |
| IDE | pgAdmin 4 |

---

# 🗂 Database Architecture

The project follows a relational database architecture consisting of **six interconnected tables**:

| Table Name | Description |
|------------|-------------|
| Branch | Stores branch information including address, manager and contact details. |
| Employees | Maintains employee records and their assigned branch. |
| Books | Stores complete book information including category, rental price, author and publisher. |
| Members | Contains registered member information. |
| Issued_Table | Records every book issued to library members. |
| Returned_Status | Maintains book return transactions. |

These tables are connected through foreign key relationships to ensure referential integrity across the database. :contentReference[oaicite:1]{index=1}

---

# 🔗 Entity Relationship Diagram (ER Diagram)

The following ER Diagram illustrates the complete relational structure of the Library Management System database.

<p align="center">

<img src="ER_Diagram.png" width="900">

</p>

The database has been designed using relational database principles where every entity is connected through appropriate Primary Key and Foreign Key relationships, minimizing redundancy and maintaining data consistency.

---

# 🏗 Database Schema

The database consists of **6 normalized tables**.

### 1. Branch

Stores information regarding library branches.

**Primary Key**

- branch_id

---

### 2. Employees

Stores employee details including salary, designation and assigned branch.

**Primary Key**

- emp_id

**Foreign Key**

- branch_id → Branch

---

### 3. Books

Stores all available books in the library.

**Primary Key**

- isbn

---

### 4. Members

Stores registered member information.

**Primary Key**

- member_id

---

### 5. Issued_Table

Stores every book issuance transaction.

**Primary Key**

- issued_id

**Foreign Keys**

- issued_member_id → Members
- issued_book_isbn → Books
- issued_emp_id → Employees

---

### 6. Returned_Status

Stores return transaction records.

**Primary Key**

- return_id

**Foreign Key**

- issued_id → Issued_Table

---

# 📂 Repository Structure

```text
library-management-system-sql-postgresql/

│── Library_Management_System.sql
│── ER_Diagram.png
│── Books.csv
│── Branch.csv
│── Employees.csv
│── Members.csv
│── Issued_status.csv
│── Return_status.csv
│── README.md
```

---

# ✨ Highlights

This project demonstrates the practical implementation of:

- Relational Database Design
- PostgreSQL Database Development
- SQL Query Writing
- Business Data Analysis
- Database Normalization
- Data Validation
- Query Optimization Concepts
- Business Reporting using SQL

---

## 📌 Project Status

> ✅ Completed and available for learning, practice, and portfolio demonstration.

---
