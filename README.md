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

These interconnected tables create a structured database that supports accurate transaction management, efficient querying, and reliable reporting across all library operations. 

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


# 📊 Dataset Description

The project uses a structured relational dataset designed to simulate the daily operations of a library. The data is distributed across six interconnected tables, where each table represents a distinct business entity within the library management process.

| Dataset | Description |
|----------|-------------|
| **Branch.csv** | Stores branch information, including branch ID, manager ID, address, and contact number. |
| **Employees.csv** | Contains employee records, job positions, salaries, and assigned branches. |
| **Books.csv** | Stores book details such as ISBN, title, category, rental price, availability status, author, and publisher. |
| **Members.csv** | Contains registered member information, including address and registration date. |
| **Issued_status.csv** | Records every book issued to members along with issue dates and employee details. |
| **Return_status.csv** | Maintains information about returned books and their return dates. |

The datasets are linked through primary and foreign key relationships, enabling efficient transaction processing and business analysis.

---

# 📑 Table Description

## 📍 Branch

Stores information about every library branch.

| Column | Description |
|--------|-------------|
| branch_id | Unique branch identifier |
| manager_id | Branch manager ID |
| branch_address | Branch location |
| contact_no | Contact number |

---

## 👨‍💼 Employees

Stores employee details.

| Column | Description |
|--------|-------------|
| emp_id | Employee ID |
| emp_name | Employee Name |
| position | Employee Designation |
| salary | Monthly Salary |
| branch_id | Assigned Branch |

---

## 📚 Books

Stores information about books available in the library.

| Column | Description |
|--------|-------------|
| isbn | Unique Book ISBN |
| book_title | Book Title |
| category | Book Category |
| rental_price | Rental Charge |
| status | Availability Status |
| author | Author Name |
| publisher | Publisher |

---

## 👥 Members

Stores member registration details.

| Column | Description |
|--------|-------------|
| member_id | Member ID |
| member_name | Member Name |
| member_address | Residential Address |
| reg_date | Registration Date |

---

## 📖 Issued_Table

Stores information whenever a member issues a book.

| Column | Description |
|--------|-------------|
| issued_id | Issue Transaction ID |
| issued_member_id | Member ID |
| issued_book_isbn | Issued Book ISBN |
| issued_emp_id | Employee ID |
| issued_date | Date of Issue |

---

## 🔄 Returned_Status

Stores book return transactions.

| Column | Description |
|--------|-------------|
| return_id | Return Transaction ID |
| issued_id | Linked Issue ID |
| return_date | Book Return Date |

---

# 💡 SQL Concepts Demonstrated

This project demonstrates practical implementation of various SQL concepts commonly used in relational database management and business analytics.

### Database Design

- CREATE TABLE
- Primary Key
- Foreign Key
- Relational Database Design
- Data Validation

---

### Data Retrieval

- SELECT
- WHERE
- ORDER BY
- BETWEEN
- LIKE
- DISTINCT

---

### Aggregate Functions

- COUNT()
- AVG()
- SUM()
- ROUND()
- MAX()

---

### SQL Clauses

- GROUP BY
- HAVING
- ORDER BY

---

### Joins

- INNER JOIN
- Multi-table JOIN

---

### Advanced SQL

- Subqueries
- Nested Queries
- Aggregate Analysis
- Business-Oriented SQL Problems

---

# 📈 SQL Analysis Overview

The SQL analysis has been divided into three levels of complexity.

## 🟢 Basic SQL Queries

The basic section focuses on retrieving, filtering, and sorting data.

Examples include:

- Retrieving all books
- Listing registered members
- Filtering books by category
- Finding available books
- Displaying employees by branch
- Salary-based filtering
- Date filtering
- Pattern matching using LIKE
- Sorting records
- Range filtering using BETWEEN

These queries strengthen the fundamentals of SQL data retrieval and filtering. :contentReference[oaicite:1]{index=1}

---

## 🟡 Intermediate SQL Queries

The intermediate section introduces business-oriented analysis using multiple tables and aggregate functions.

Examples include:

- Books issued by


# ▶️ Getting Started

Follow the steps below to set up and explore the project on your local machine.

## Prerequisites

Before running this project, ensure you have the following installed:

- PostgreSQL
- pgAdmin 4 (or any PostgreSQL client)
- Git (optional)

---

## Installation

### Step 1: Clone the Repository

```bash
git clone https://github.com/Atif20004/library-management-system-sql-postgresql.git
```

### Step 2: Open PostgreSQL

Launch PostgreSQL using pgAdmin 4 or your preferred SQL client.

### Step 3: Create a Database

Create a new PostgreSQL database.

Example:

```sql
CREATE DATABASE library_management_system;
```

### Step 4: Import the SQL File

Open

```
Library_Management_System.sql
```

Execute the script to create the database schema and run the SQL queries.

---

# ▶️ Project Workflow

The project follows a structured workflow from database design to SQL-based business analysis.

```
Business Requirement
        │
        ▼
Database Design
        │
        ▼
Table Creation
        │
        ▼
Data Validation
        │
        ▼
Relationship Building
        │
        ▼
SQL Query Development
        │
        ▼
Business Analysis
        │
        ▼
Insights & Reporting
```

---

# 📂 Repository Contents

```
📁 library-management-system-sql-postgresql

├── 📄 Library_Management_System.sql
├── 🖼️ ER_Diagram.png
├── 📊 Books.csv
├── 📊 Branch.csv
├── 📊 Employees.csv
├── 📊 Members.csv
├── 📊 Issued_status.csv
├── 📊 Return_status.csv
└── 📘 README.md
```

---

# 🎓 Learning Outcomes

This project strengthened my practical understanding of:

- Relational Database Management Systems (RDBMS)
- PostgreSQL Database Development
- Database Normalization
- Primary & Foreign Key Relationships
- SQL Query Writing
- Data Validation
- Aggregate Functions
- Multi-table JOIN Operations
- Business-Oriented SQL Analysis
- Analytical Problem Solving
- Query Optimization Concepts
- Database Documentation

---

# 🚀 Future Enhancements

The project can be further enhanced by implementing the following features:

- User Authentication and Role-Based Access
- Stored Procedures
- SQL Functions
- Triggers
- Views
- Indexing for Query Optimization
- Transaction Management
- Backup & Recovery
- Dashboard Integration using Power BI
- Interactive Frontend using Python or Java

---

# 💼 Applications of the Project

This project demonstrates how SQL can be applied in real-world business environments such as:

- Public Libraries
- Educational Institutions
- Digital Library Systems
- Book Rental Platforms
- Enterprise Information Systems

The concepts demonstrated in this project are also transferable to industries including Banking, Retail, Healthcare, Logistics, E-commerce, and Business Intelligence.

---

# 📈 Skills Demonstrated

### Database Skills

- Database Design
- Database Normalization
- Entity Relationship Modeling
- Schema Design
- Data Integrity

### SQL Skills

- SQL Query Development
- Data Retrieval
- Data Filtering
- Sorting
- Aggregation
- Multi-table JOINs
- Subqueries
- Business Reporting

### Analytical Skills

- Business Analysis
- Data Interpretation
- Operational Reporting
- Decision Support
- Problem Solving

---

# 🤝 Contributing

Contributions, suggestions, and improvements are always welcome.

If you would like to improve this project:

1. Fork the repository
2. Create a new feature branch
3. Commit your changes
4. Submit a Pull Request

---

# 👨‍💻 About the Author

## Mohammad Atif

Bachelor of Business Administration (BBA)

Narula Institute of Technology (MAKAUT)

### Connect with Me

**GitHub**

https://github.com/Atif20004

**LinkedIn**

https://www.linkedin.com/in/mohammad-atif-b013522a9

---

# ⭐ Support

If you found this project helpful, please consider giving it a ⭐ on GitHub.

Your support motivates me to build more data analytics and SQL projects.

---

# 📜 License

This project is intended for educational and portfolio purposes.

Feel free to explore the code, learn from it, and use it for personal learning with appropriate attribution.

---

# 🙏 Acknowledgements

Special thanks to:

- PostgreSQL Documentation
- pgAdmin 4
- Open-source SQL learning community
- GitHub

for providing excellent tools and learning resources that supported the development of this project.

---

<p align="center">

### ⭐ Thank you for visiting this repository!

If you found this project useful, don't forget to leave a ⭐ on GitHub.

</p>
