# SQL Commands, Aggregate Functions & Joins

## 📌 Project Overview

This repository contains my SQL practice work, completed to develop a practical understanding of Database Management Systems (DBMS) and SQL (Structured Query Language).

The project covers essential SQL operations, including creating database tables, inserting records, modifying table structures, retrieving data, filtering records, sorting results, performing aggregate calculations, and combining data from multiple tables using different types of joins.

Through practical examples using student, employee, department, address, and course-related data, I explored how SQL queries are written and executed to manage and retrieve information from relational databases.

This repository represents my hands-on learning and practical implementation of fundamental SQL concepts.

---

## 🚀 Topics Covered

### 1. Basic SQL Commands (CREATE, ALTER, INSERT, SELECT, ORDER BY)

Practised fundamental SQL commands used to create and manage database tables.

**Create a Table**

```sql
CREATE TABLE student (
    id INT,
    name VARCHAR(50),
    age INT,
    city VARCHAR(50)
);
```

**Insert Multiple Records**

```sql
INSERT INTO student (id, name, age, city)
VALUES
(1, 'Yash', 20, 'Nashik'),
(2, 'Sahil', 21, 'Jalgaon'),
(3, 'Vedant', 19, 'Mumbai'),
(4, 'Om', 20, 'Nashik'),
(5, 'Saurabh', 22, 'Pune');
```

**Display All Records**

```sql
SELECT * FROM student;
```

**Add a New Column**

```sql
ALTER TABLE student
ADD email VARCHAR(100);
```

**Rename an Existing Column**

```sql
ALTER TABLE student
RENAME COLUMN city TO address;
```

**Insert a New Record**

```sql
INSERT INTO student (id, name, age, address, email)
VALUES
(6, 'Tejas', 21, 'Nashik', 'tejuu@gmail.com');
```

**Select Specific Columns**

```sql
SELECT name, age
FROM student;
```

**Apply WHERE Condition**

```sql
SELECT * FROM student
WHERE age = 20;
```

**Sort Records in Ascending Order**

```sql
SELECT * FROM student
ORDER BY age ASC;
```

**Sort Records in Descending Order**

```sql
SELECT * FROM student
ORDER BY age DESC;
```

### 2. Aggregate Functions (COUNT, SUM, AVG)

Aggregate functions are used to perform calculations on multiple records in a database.

For this practical, a student table containing student names, ages, and marks was created.

**Create Table**

```sql
CREATE TABLE student (
    id INT,
    name VARCHAR(50),
    age INT,
    marks INT
);
```

**Insert Student Records**

```sql
INSERT INTO student VALUES
(1, 'Yash', 20, 85),
(2, 'Rahul', 21, 90),
(3, 'Amit', 19, 75),
(4, 'Sneha', 20, 95),
(5, 'Priya', 22, 80);
```

**COUNT() – Count Total Records**

```sql
SELECT COUNT(*)
FROM student;
```

**SUM() – Calculate Total Marks**

```sql
SELECT SUM(marks)
FROM student;
```

**AVG() – Calculate Average Marks**

```sql
SELECT AVG(marks)
FROM student;
```

**Expected Results**

| Function | Result |
|---|---:|
| COUNT(*) | 5 |
| SUM(marks) | 425 |
| AVG(marks) | 85 |

### 3. Comparison Operators (Equal To, Greater Than, Less Than)

Comparison operators are used with the WHERE clause to filter records based on specific conditions.

**Create Database**

```sql
CREATE DATABASE college;

USE college;
```

**Create Student Table**

```sql
CREATE TABLE student (
    id INT,
    name VARCHAR(50),
    age INT,
    marks INT
);
```

**Insert Records**

```sql
INSERT INTO student VALUES
(1, 'Yash', 20, 85),
(2, 'Rahul', 21, 90),
(3, 'Amit', 19, 75),
(4, 'Sneha', 20, 95),
(5, 'Priya', 22, 80);
```

**Equal To (=)**

```sql
SELECT *
FROM student
WHERE age = 20;
```

**Greater Than (>)**

```sql
SELECT *
FROM student
WHERE marks > 85;
```

**Less Than (<)**

```sql
SELECT *
FROM student
WHERE marks < 85;
```

These queries help retrieve records according to specific age and marks conditions.

### 4. SQL Joins (INNER JOIN, LEFT JOIN, RIGHT JOIN)

SQL joins are used to combine records from two or more tables using a related column.

This practical demonstrates three important types of SQL joins.

#### A. INNER JOIN

INNER JOIN returns records that have matching values in both tables.

**Create Address Table**

```sql
CREATE TABLE address (
    DEPARTNMENTNO INT PRIMARY KEY,
    DNAME VARCHAR(50) NOT NULL UNIQUE,
    LOCATION VARCHAR(50)
);
```

**Create Users Table**

```sql
CREATE TABLE users (
    user_id INT PRIMARY KEY,
    EMPLOYEENAME VARCHAR(50) NOT NULL UNIQUE,
    DEPARTNMENTNO INT,
    FOREIGN KEY (DEPARTNMENTNO)
    REFERENCES address(DEPARTNMENTNO)
);
```

**Insert Department Records**

```sql
INSERT INTO address
(DEPARTNMENTNO, DNAME, LOCATION)
VALUES
(101, 'IT', 'JALGAON'),
(102, 'HR', 'NASHIK'),
(103, 'SALES', 'DHULE'),
(104, 'ME', 'PUNE');
```

**Insert Employee Records**

```sql
INSERT INTO users
(user_id, EMPLOYEENAME, DEPARTNMENTNO)
VALUES
(1001, 'SAHIL', 101),
(1002, 'YASH', 102),
(1003, 'CHINU', 103),
(1004, 'UTKARSH', 104);
```

**INNER JOIN Query**

```sql
SELECT
    users.user_id,
    users.EMPLOYEENAME,
    address.DNAME,
    address.LOCATION
FROM users
INNER JOIN address
ON users.DEPARTNMENTNO =
   address.DEPARTNMENTNO;
```

#### B. LEFT JOIN

LEFT JOIN returns all records from the left table and matching records from the right table. If no match exists, the right-side columns contain NULL.

**LEFT JOIN Query**

```sql
SELECT
    users.user_id,
    users.EMPLOYEENAME,
    address.DNAME,
    address.LOCATION
FROM users
LEFT JOIN address
ON users.DEPARTNMENTNO =
   address.DEPARTNMENTNO;
```

#### C. RIGHT JOIN

RIGHT JOIN returns all records from the right table and matching records from the left table. If no match exists, the left-side columns contain NULL.

**Create Student Table**

```sql
CREATE TABLE student (
    id INT,
    name VARCHAR(50),
    course_id INT
);
```

**Insert Student Records**

```sql
INSERT INTO student VALUES
(1, 'Yash', 101),
(2, 'Sahil', 102),
(3, 'Om', 103),
(4, 'KArtik', 101),
(5, 'isha', 103);
```

**Create Course Table**

```sql
CREATE TABLE course (
    course_id INT,
    course_name VARCHAR(50)
);
```

**Insert Course Records**

```sql
INSERT INTO course VALUES
(101, 'AI & DS'),
(102, 'Computer'),
(103, 'IT'),
(104, 'Mechanical');
```

**RIGHT JOIN Query**

```sql
SELECT
    student.name,
    course.course_name
FROM student
RIGHT JOIN course
ON student.course_id =
   course.course_id;
```

The RIGHT JOIN also displays the Mechanical course even though no student is assigned to it in the sample data.

---

## 🛠️ Technologies Used

- **SQL:** Structured Query Language.
- **MySQL:** Relational Database Management System.
- **MySQL Workbench:** SQL query execution and database management environment.

## 📂 Project Structure

```text
SQL-Practice/
│
├── README.md
│
└── SQL_Practice_Programs/
    ├── Basic_SQL_Commands.sql
    ├── Aggregate_Functions.sql
    ├── Comparison_Operators.sql
    └── SQL_Joins.sql
```

*The structure above is a suggested organization for the repository.*

## ▶️ How to Run the Programs

1. Install MySQL Server and MySQL Workbench.
2. Open MySQL Workbench.
3. Connect to your MySQL database.
4. Create a new database using the CREATE DATABASE command where required.
5. Open or paste the SQL queries into the query editor.
6. Execute the SQL statements in the correct sequence.
7. View the output in the result grid.

**Important:** Some practicals use the same table names with different column structures. Execute these exercises separately or use separate databases to avoid table conflicts.

## 🎯 Learning Outcomes

Through these practical exercises, I gained hands-on experience in:

- Creating and managing relational database tables.
- Inserting and modifying database records.
- Retrieving specific information using SELECT.
- Filtering records using WHERE conditions.
- Sorting records using ORDER BY.
- Performing calculations using aggregate functions.
- Applying comparison operators.
- Establishing relationships between database tables.
- Implementing INNER JOIN, LEFT JOIN, and RIGHT JOIN.
- Understanding how relational databases organize and retrieve information.

## 👨‍💻 Author

**Yash Nikam**

Artificial Intelligence & Data Science Engineering Student

MET BKC Institute of Engineering, Nashik

---

⭐ This repository represents my practical learning journey in SQL and database management. More concepts and practical implementations will be added as I continue learning.

**Thank you for visiting my repository!**
