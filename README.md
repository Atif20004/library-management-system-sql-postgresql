# 📚 Library Management System using PostgreSQL

<p align="center">

![PostgreSQL](https://img.shields.io/badge/PostgreSQL-Database-336791?style=for-the-badge&logo=postgresql&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-Query%20Analysis-blue?style=for-the-badge)
![Database](https://img.shields.io/badge/Relational-Database-success?style=for-the-badge)
![GitHub](https://img.shields.io/badge/GitHub-Portfolio-black?style=for-the-badge&logo=github)
![Status](https://img.shields.io/badge/Status-Completed-brightgreen?style=for-the-badge)

</p>

---

# 📖 Project Overview

The **Library Management System** is a relational database project developed using **PostgreSQL** to demonstrate how SQL can be used to design, manage, and analyze a real-world library database.

The project models the complete lifecycle of library operations, including branch management, employee records, book inventory, member registration, book issuance, and return transactions. By integrating these entities through primary and foreign key relationships, the database maintains consistency, minimizes redundancy, and supports efficient data retrieval.

In addition to database design, the project includes a collection of SQL queries that solve practical business scenarios using filtering, sorting, joins, aggregation, grouping, subqueries, and analytical SQL techniques. These queries demonstrate how structured data can be transformed into meaningful business information for reporting and operational decision-making. :contentReference[oaicite:1]{index=1}

---

# 🎯 Project Objectives

The primary objectives of this project are to:

- Design a normalized relational database for library operations.
- Build relationships using Primary Key and Foreign Key constraints.
- Manage books, members, employees, issue records, and return transactions efficiently.
- Ensure data integrity through relational database design.
- Perform business-oriented SQL analysis using PostgreSQL.
- Strengthen practical SQL skills by solving real-world analytical problems.
- Demonstrate database design and querying techniques commonly used in business environments.

---

# 💼 Business Problem

Libraries handle thousands of books and transactions every year. Managing these records manually can result in duplicated information, inconsistent records, delayed reporting, and inefficient tracking of issued and returned books.

This project demonstrates how a relational database system can centralize library operations by organizing data into well-structured tables and enabling quick retrieval of information through SQL queries. The resulting system supports day-to-day operations while also providing meaningful insights for decision-making.

---

# ✨ Project Highlights

- Relational Database Design
- PostgreSQL Implementation
- Six Interconnected Database Tables
- Primary & Foreign Key Relationships
- Data Validation Queries
- Business-Oriented SQL Analysis
- Multi-Table JOIN Operations
- Aggregate Functions
- Subqueries
- GROUP BY & HAVING Clauses
- Sorting & Filtering
- Practical Business Scenarios

---

# 🛠️ Technology Stack

| Category | Technology |
|-----------|------------|
| Database Management System | PostgreSQL |
| Query Language | SQL |
| Database Type | Relational Database |
| ER Diagram | PostgreSQL ERD Tool |
| IDE | pgAdmin 4 |
| Version Control | Git & GitHub |

---

# 🗄️ Database Architecture

The Library Management System is designed using a **normalized relational database model** consisting of six interconnected tables. Each table represents a specific business entity and is linked through primary and foreign key relationships to maintain referential integrity.

| Table | Purpose |
|--------|---------|
| **Branch** | Stores branch details, including manager, address, and contact information. |
| **Employees** | Maintains employee records and their assigned branches. |
| **Books** | Contains details about books, including category, rental price, author, publisher, and availability status. |
| **Members** | Stores registered library member information. |
| **Issued_Table** | Records every book issued to a library member. |
| **Returned_Status** | Tracks returned books and their return dates. |

These interconnected tables create a structured database that supports accurate transaction management, efficient querying, and reliable reporting across all library operations. :contentReference[oaicite:2]{index=2}

---

# 🔗 Entity Relationship Diagram (ER Diagram)

The following Entity Relationship Diagram illustrates the complete database structure and relationships between all entities used in the Library Management System.

<p align="center">

<img src="ER_Diagram.png" alt="Library Management System ER Diagram" width="900">

</p>

The ER Diagram highlights how **Branch**, **Employees**, **Books**, **Members**, **Issued_Table**, and **Returned_Status** are connected through primary and foreign key relationships. This relational structure ensures data consistency, minimizes redundancy, and supports efficient execution of complex SQL queries.

---

# 🏛️ Database Schema

The database consists of **six normalized tables**, each designed to manage a specific aspect of library operations.

### 📍 Branch
Stores information about library branches, including branch manager, address, and contact details.

**Primary Key**
- `branch_id`

---

### 👨‍💼 Employees
Stores employee information and associates each employee with a library branch.

**Primary Key**
- `emp_id`

**Foreign Key**
- `branch_id` → `Branch`

---

### 📚 Books
Stores detailed information about books available in the library.

**Primary Key**
- `isbn`

---

### 👥 Members
Maintains records of registered library members.

**Primary Key**
- `member_id`

---

### 📖 Issued_Table
Stores every book issue transaction.

**Primary Key**
- `issued_id`

**Foreign Keys**
- `issued_member_id` → `Members`
- `issued_book_isbn` → `Books`
- `issued_emp_id` → `Employees`

---

### 🔄 Returned_Status
Stores return transaction details for previously issued books.

**Primary Key**
- `return_id`

**Foreign Key**
- `issued_id` → `Issued_Table`

---

# 📁 Repository Structure

```text
library-management-system-sql-postgresql/
│
├── Library_Management_System.sql
├── ER_Diagram.png
├── Books.csv
├── Branch.csv
├── Employees.csv
├── Members.csv
├── Issued_status.csv
├── Return_status.csv
└── README.md
```

---

# 🌟 Skills Demonstrated

This project showcases practical knowledge of:

- Relational Database Design
- Database Normalization
- PostgreSQL Database Development
- SQL Query Writing
- Primary & Foreign Key Relationships
- Data Validation
- Data Retrieval & Filtering
- Multi-Table JOIN Operations
- Aggregate Functions
- Business-Oriented SQL Analysis
- Query Optimization Concepts
- Database Documentation

---

## 📌 Project Status

**Status:** ✅ Completed

This project was developed for learning, portfolio development, and demonstrating practical SQL skills through a business-oriented library management database.
