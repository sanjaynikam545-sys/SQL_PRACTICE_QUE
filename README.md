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

INNER JOIN
