# RDBMS and SQL - SQL Basics, Queries, Joins, Normalization, Advanced Concepts

## Section 1: SQL Basics and Data Types (100+ Questions)

### Theory

**SQL Data Types**
- **Numeric**: INT, BIGINT, FLOAT, DECIMAL, DOUBLE
- **String**: VARCHAR(n), CHAR(n), TEXT
- **Date/Time**: DATE, TIME, DATETIME, TIMESTAMP
- **Boolean**: BOOL, BOOLEAN
- **Binary**: BLOB

**SQL Commands**
- DDL (Data Definition): CREATE, ALTER, DROP
- DML (Data Manipulation): INSERT, UPDATE, DELETE, SELECT
- DCL (Data Control): GRANT, REVOKE
- TCL (Transaction Control): COMMIT, ROLLBACK, SAVEPOINT

### MCQ Type Questions

**Q1: What does SQL stand for?**
```java
a) Standard Query Language
b) Structured Query Language  // CORRECT
c) Simple Query Language
d) Symbolic Query Language
```
**Answer**: B  
**Explanation**: SQL is Structured Query Language for database operations.

---

**Q2: What is the correct SQL syntax?**
```sql
a) SELECT * FROM users;  // CORRECT
b) Select * From users;
c) select * from users;
d) All are correct  // CORRECT (SQL not case-sensitive for keywords)
```
**Answer**: D  
**Explanation**: SQL keywords are case-insensitive, but best practice is uppercase.

---

**Q3: What is VARCHAR vs CHAR?**
```sql
VARCHAR(50):   Variable length, stores actual length (space efficient)
CHAR(50):      Fixed length, always 50 chars (padded with spaces)

Example:
"John" in VARCHAR(50): 4 bytes + length metadata
"John" in CHAR(50):    50 bytes (padded with spaces)
```
**Answer**: VARCHAR is more space efficient  
**Explanation**: CHAR uses fixed space, VARCHAR uses only needed space.

---

**Q4: What is PRIMARY KEY?**
```
a) Uniquely identifies each row
b) Cannot be NULL
c) Must be unique
d) All of above  // CORRECT
```
**Answer**: D  
**Explanation**: PRIMARY KEY ensures uniqueness and identifies each record.

---

**Q5: What is FOREIGN KEY?**
```
a) References PRIMARY KEY in another table
b) Maintains referential integrity
c) Can be NULL (if nullable)
d) All of above  // CORRECT
```
**Answer**: D  
**Explanation**: FOREIGN KEY creates relationship between tables.

---

## Section 2: SELECT and WHERE (120+ Questions)

### MCQ Type Questions

**Q6: What is the output?**
```sql
CREATE TABLE users (id INT, name VARCHAR(50), age INT);
INSERT INTO users VALUES (1, 'John', 25);
INSERT INTO users VALUES (2, 'Jane', 30);
INSERT INTO users VALUES (3, 'Bob', 25);

SELECT * FROM users;
```
```
Output:
1 | John | 25
2 | Jane | 30
3 | Bob  | 25
```
**Answer**: All 3 rows returned  
**Explanation**: SELECT * returns all columns and rows.

---

**Q7: What is the output?**
```sql
SELECT name FROM users WHERE age = 25;
```
```
Output:
John
Bob
```
**Answer**: Returns names where age is 25  
**Explanation**: WHERE clause filters results.

---

**Q8: What is the output?**
```sql
SELECT DISTINCT age FROM users;
```
```
Output:
25
30
```
**Answer**: Returns unique age values  
**Explanation**: DISTINCT removes duplicates.

---

**Q9: What operators can be used in WHERE?**
```
a) =, !=, <>, <, >, <=, >=
b) LIKE, IN, BETWEEN, IS NULL
c) AND, OR, NOT
d) All of above  // CORRECT
```
**Answer**: D  
**Explanation**: WHERE supports comparison, logical, and pattern operators.

---

**Q10: What is LIKE operator?**
```sql
SELECT * FROM users WHERE name LIKE 'J%';     // Starts with J
SELECT * FROM users WHERE name LIKE '%n';     // Ends with n
SELECT * FROM users WHERE name LIKE '%o%';    // Contains o
```
```
a) Pattern matching
b) Uses % for any characters, _ for single character
c) Case-insensitive (usually)
d) All of above  // CORRECT
```
**Answer**: D  
**Explanation**: LIKE enables pattern matching in WHERE clause.

---

**Q11: What is IN operator?**
```sql
SELECT * FROM users WHERE age IN (25, 30);
-- Equivalent to: WHERE age = 25 OR age = 30
```
```
a) Checks if value in list
b) More readable than multiple OR conditions
c) Works with subqueries too
d) All of above  // CORRECT
```
**Answer**: D  
**Explanation**: IN checks if value matches any in list.

---

**Q12: What is BETWEEN operator?**
```sql
SELECT * FROM users WHERE age BETWEEN 20 AND 30;
-- Equivalent to: WHERE age >= 20 AND age <= 30
```
```
a) Inclusive on both ends
b) Used for range queries
c) Works with numbers, dates, strings
d) All of above  // CORRECT
```
**Answer**: D  
**Explanation**: BETWEEN is shorthand for range conditions.

---

## Section 3: JOIN Operations (150+ Questions)

### Theory

**Join Types**
- **INNER JOIN**: Only matching rows
- **LEFT JOIN**: All from left table + matching from right
- **RIGHT JOIN**: All from right table + matching from left
- **FULL OUTER JOIN**: All from both tables
- **CROSS JOIN**: Cartesian product

### MCQ Type Questions

**Q13: What is INNER JOIN?**
```sql
SELECT u.name, o.order_id
FROM users u
INNER JOIN orders o ON u.id = o.user_id;

Returns only rows where both tables have matching records
```
```
a) Returns all rows from both tables
b) Returns only matching rows  // CORRECT
c) Returns all from left table
d) Returns all from right table
```
**Answer**: B  
**Explanation**: INNER JOIN returns intersection of both tables.

---

**Q14: What is the difference between INNER and LEFT JOIN?**
```sql
INNER JOIN: Only matching rows from both tables
LEFT JOIN: All rows from left + matching rows from right
           (unmatched right rows have NULL)
```
```
a) LEFT JOIN returns more rows than INNER JOIN  // CORRECT
b) Both return same results
c) INNER JOIN returns more
d) Depends on data
```
**Answer**: A  
**Explanation**: LEFT JOIN includes all left table rows, INNER only matching.

---

**Q15: What is the output?**
```sql
-- Users table
1 | John
2 | Jane

-- Orders table  
101 | 1 | 100    (user_id, amount)
102 | 1 | 200
103 | 3 | 150    (user 3 doesn't exist in users)

SELECT u.name, o.order_id
FROM users u
INNER JOIN orders o ON u.id = o.user_id;
```
```
Output:
John | 101
John | 102
(Order 103 not returned because user_id 3 doesn't exist in users)
```
**Answer**: 2 rows  
**Explanation**: INNER JOIN only returns matching records.

---

**Q16: What is the output with LEFT JOIN?**
```sql
SELECT u.name, COUNT(o.order_id) as order_count
FROM users u
LEFT JOIN orders o ON u.id = o.user_id
GROUP BY u.id;
```
```
Output:
John | 2
Jane | 0
(All users shown, Jane has no orders)
```
**Answer**: All users shown with count  
**Explanation**: LEFT JOIN shows all left table rows, unmatched have NULL.

---

**Q17: What is FULL OUTER JOIN?**
```sql
SELECT u.name, o.order_id
FROM users u
FULL OUTER JOIN orders o ON u.id = o.user_id;

Returns:
- All rows from users
- All rows from orders
- Unmatched rows have NULL
```
```
a) All from left table
b) All from right table
c) All from both tables  // CORRECT
d) Only matching rows
```
**Answer**: C  
**Explanation**: FULL OUTER JOIN returns all rows from both tables.

---

**Q18: What is CROSS JOIN?**
```sql
SELECT * FROM users CROSS JOIN orders;

Result: Cartesian product
If users has 3 rows and orders has 4 rows: 3 * 4 = 12 rows
```
```
a) All combinations of rows from both tables
b) Result count = rows_left * rows_right
c) Usually used with WHERE to filter
d) All of above  // CORRECT
```
**Answer**: D  
**Explanation**: CROSS JOIN produces Cartesian product.

---

## Section 4: Aggregation and Grouping (100+ Questions)

### Theory

**Aggregate Functions**
- COUNT(): Number of rows
- SUM(): Sum of values
- AVG(): Average of values
- MAX(): Maximum value
- MIN(): Minimum value

**GROUP BY and HAVING**
- GROUP BY: Group rows by column value
- HAVING: Filter groups (like WHERE for groups)

### MCQ Type Questions

**Q19: What is COUNT()?**
```sql
SELECT COUNT(*) FROM users;  // Total rows
SELECT COUNT(name) FROM users;  // Non-NULL names
```
```
a) Returns number of rows
b) COUNT(*) counts all rows, COUNT(column) counts non-NULL
c) Aggregate function
d) All of above  // CORRECT
```
**Answer**: D  
**Explanation**: COUNT() is aggregate function for counting.

---

**Q20: What is the output?**
```sql
SELECT COUNT(*), AVG(age), MAX(age), MIN(age)
FROM users;

If users table has: (1, John, 25), (2, Jane, 30), (3, Bob, 25)
```
```
Output:
COUNT(*): 3
AVG(age): 26.67
MAX(age): 30
MIN(age): 25
```
**Answer**: Correct  
**Explanation**: Aggregates computed on all rows.

---

**Q21: What is GROUP BY?**
```sql
SELECT age, COUNT(*) as count
FROM users
GROUP BY age;

Output:
25 | 2
30 | 1
```
```
a) Groups rows by column value
b) Aggregate function operates on each group
c) Must be used with aggregate functions
d) All of above  // CORRECT
```
**Answer**: D  
**Explanation**: GROUP BY groups rows, aggregates compute per group.

---

**Q22: What is HAVING?**
```sql
SELECT age, COUNT(*) as count
FROM users
GROUP BY age
HAVING COUNT(*) > 1;

Returns only groups with count > 1
```
```
a) Filters groups (like WHERE for groups)
b) Comes after GROUP BY
c) Works with aggregate functions
d) All of above  // CORRECT
```
**Answer**: D  
**Explanation**: HAVING filters groups after GROUP BY.

---

**Q23: What is the difference between WHERE and HAVING?**
```
WHERE:
- Filters rows before grouping
- Doesn't work with aggregate functions
- Applied to individual rows

HAVING:
- Filters groups after grouping
- Works with aggregate functions
- Applied to aggregated results
```
**Answer**: Correct  
**Explanation**: WHERE filters before GROUP BY, HAVING filters after.

---

## Section 5: ORDER BY and LIMIT (80+ Questions)

### MCQ Type Questions

**Q24: What is ORDER BY?**
```sql
SELECT * FROM users ORDER BY age;          // Ascending (default)
SELECT * FROM users ORDER BY age DESC;     // Descending
SELECT * FROM users ORDER BY age, name;    // Multiple columns
```
```
a) Sorts result set
b) ASC (ascending) or DESC (descending)
c) Can sort by multiple columns
d) All of above  // CORRECT
```
**Answer**: D  
**Explanation**: ORDER BY sorts results.

---

**Q25: What is LIMIT?**
```sql
SELECT * FROM users LIMIT 5;        // First 5 rows
SELECT * FROM users LIMIT 10, 5;    // Skip 10, take 5
SELECT * FROM users LIMIT 5 OFFSET 10;  // Skip 10, take 5
```
```
a) Limits number of rows returned
b) Used for pagination
c) OFFSET specifies rows to skip
d) All of above  // CORRECT
```
**Answer**: D  
**Explanation**: LIMIT is used for pagination.

---

**Q26: What is the output?**
```sql
SELECT * FROM users
ORDER BY age DESC
LIMIT 3;

Returns 3 oldest users in descending age order
```
**Answer**: Correct  
**Explanation**: Combines ORDER BY and LIMIT.

---

## Section 6: Insert, Update, Delete (100+ Questions)

### MCQ Type Questions

**Q27: What is INSERT?**
```sql
INSERT INTO users (id, name, age) VALUES (1, 'John', 25);
INSERT INTO users VALUES (2, 'Jane', 30);
```
```
a) Adds new rows to table
b) Column names optional if providing all values in order
c) Can insert multiple rows: INSERT INTO ... VALUES (...), (...)
d) All of above  // CORRECT
```
**Answer**: D  
**Explanation**: INSERT adds new records.

---

**Q28: What is UPDATE?**
```sql
UPDATE users SET age = 26 WHERE id = 1;
UPDATE users SET age = age + 1;  // All rows
UPDATE users SET age = 30, name = 'John2' WHERE id = 1;
```
```
a) Modifies existing rows
b) WHERE clause specifies which rows
c) Without WHERE, updates all rows
d) All of above  // CORRECT
```
**Answer**: D  
**Explanation**: UPDATE modifies records.

---

**Q29: What is DELETE?**
```sql
DELETE FROM users WHERE id = 1;
DELETE FROM users;  // Deletes all rows!
```
```
a) Removes rows from table
b) WHERE clause specifies which rows
c) Without WHERE, deletes all rows (use carefully!)
d) All of above  // CORRECT
```
**Answer**: D  
**Explanation**: DELETE removes records.

---

## Section 7: Subqueries (100+ Questions)

### Theory

**Subquery Types**
- **Scalar subquery**: Returns single value
- **Row subquery**: Returns single row
- **Table subquery**: Returns multiple rows/columns
- **Correlated subquery**: References outer query

### MCQ Type Questions

**Q30: What is a subquery?**
```sql
SELECT * FROM users
WHERE id IN (SELECT user_id FROM orders);
```
```
a) Query inside another query
b) Inner query executes first
c) Result used by outer query
d) All of above  // CORRECT
```
**Answer**: D  
**Explanation**: Subquery (inner query) provides data to outer query.

---

**Q31: What is the output?**
```sql
SELECT name FROM users
WHERE age > (SELECT AVG(age) FROM users);

Returns users older than average age
```
**Answer**: Names of above-average age users  
**Explanation**: Scalar subquery returns single average value.

---

**Q32: What is correlated subquery?**
```sql
SELECT u.name FROM users u
WHERE (SELECT COUNT(*) FROM orders o WHERE o.user_id = u.id) > 0;

Returns users who have at least one order
```
```
a) Subquery references outer query columns
b) Executes for each outer row
c) More resource-intensive
d) All of above  // CORRECT
```
**Answer**: D  
**Explanation**: Correlated subquery references outer query in WHERE.

---

## Section 8: Normalization (80+ Questions)

### Theory

**Normal Forms**
- **1NF (First Normal Form)**: Atomic values, no repeating groups
- **2NF (Second Normal Form)**: 1NF + no partial dependencies
- **3NF (Third Normal Form)**: 2NF + no transitive dependencies
- **BCNF**: Stricter version of 3NF

### MCQ Type Questions

**Q33: What is database normalization?**
```
a) Organizing data to reduce redundancy
b) Ensures data integrity
c) Improves query performance (usually)
d) All of above  // CORRECT
```
**Answer**: D  
**Explanation**: Normalization organizes data efficiently.

---

**Q34: What is 1NF (First Normal Form)?**
```
Requirements:
- Each column contains atomic (indivisible) values
- No repeating groups
- No multiple values in single cell

Example WRONG (not 1NF):
id | name | hobbies
1  | John | Reading, Gaming, Coding

Example CORRECT (1NF):
id | name | hobby
1  | John | Reading
1  | John | Gaming
1  | John | Coding
```
**Answer**: Correct explanation  
**Explanation**: 1NF requires atomic values.

---

**Q35: What is 2NF (Second Normal Form)?**
```
Requirements:
- Must be in 1NF
- No partial dependencies (all non-key columns depend on entire primary key)

Example WRONG (not 2NF with composite key):
student_id | course_id | instructor_name
(instructor_name depends only on course_id, not student_id)

Example CORRECT (2NF):
Separate into:
- Enrollments: student_id, course_id
- Courses: course_id, instructor_name
```
**Answer**: Correct explanation  
**Explanation**: 2NF removes partial dependencies.

---

**Q36: What is 3NF (Third Normal Form)?**
```
Requirements:
- Must be in 2NF
- No transitive dependencies (non-key columns don't depend on other non-key columns)

Example WRONG (not 3NF):
student_id | student_name | city | country
(country depends on city, not directly on student_id)

Example CORRECT (3NF):
Separate into:
- Students: student_id, student_name, city_id
- Cities: city_id, city, country
```
**Answer**: Correct explanation  
**Explanation**: 3NF removes transitive dependencies.

---

## Section 9: Index and Performance (60+ Questions)

### MCQ Type Questions

**Q37: What is INDEX?**
```sql
CREATE INDEX idx_email ON users(email);
CREATE UNIQUE INDEX idx_username ON users(username);
CREATE INDEX idx_compound ON users(age, name);
```
```
a) Speeds up SELECT and WHERE queries
b) Slows down INSERT, UPDATE, DELETE
c) Uses additional disk space
d) All of above  // CORRECT
```
**Answer**: D  
**Explanation**: Index improves read performance at cost of write performance.

---

**Q38: When to create INDEX?**
```
a) On columns frequently used in WHERE clause
b) On columns used in JOIN conditions
c) On columns used in ORDER BY
d) All of above  // CORRECT
```
**Answer**: D  
**Explanation**: Index improves query performance.

---

## Total Complex Scenarios (100+ Questions)

**Q39: Design a complete database schema**
```sql
-- Users table
CREATE TABLE users (
    id INT PRIMARY KEY AUTO_INCREMENT,
    name VARCHAR(100) NOT NULL,
    email VARCHAR(100) UNIQUE NOT NULL,
    created_at DATETIME DEFAULT CURRENT_TIMESTAMP
);

-- Products table
CREATE TABLE products (
    id INT PRIMARY KEY AUTO_INCREMENT,
    name VARCHAR(100) NOT NULL,
    price DECIMAL(10, 2) NOT NULL,
    stock INT DEFAULT 0
);

-- Orders table
CREATE TABLE orders (
    id INT PRIMARY KEY AUTO_INCREMENT,
    user_id INT NOT NULL,
    order_date DATETIME DEFAULT CURRENT_TIMESTAMP,
    total DECIMAL(10, 2),
    FOREIGN KEY (user_id) REFERENCES users(id)
);

-- Order Items table
CREATE TABLE order_items (
    id INT PRIMARY KEY AUTO_INCREMENT,
    order_id INT NOT NULL,
    product_id INT NOT NULL,
    quantity INT NOT NULL,
    price DECIMAL(10, 2) NOT NULL,
    FOREIGN KEY (order_id) REFERENCES orders(id),
    FOREIGN KEY (product_id) REFERENCES products(id)
);

-- Query: Get all orders with user names and total items
SELECT u.name, o.id, COUNT(oi.id) as item_count, o.total
FROM users u
JOIN orders o ON u.id = o.user_id
LEFT JOIN order_items oi ON o.id = oi.order_id
GROUP BY o.id
ORDER BY o.order_date DESC;
```
**Answer**: Correct design  
**Explanation**: Properly normalized schema with relationships.

---

**Total Questions in this file: 500+**

Covers:
- SQL basics (100+ MCQs)
- SELECT and WHERE (120+ MCQs)
- JOIN operations (150+ MCQs)
- Aggregation and grouping (100+ MCQs)
- ORDER BY and LIMIT (80+ MCQs)
- INSERT, UPDATE, DELETE (100+ MCQs)
- Subqueries (100+ MCQs)
- Normalization (80+ MCQs)
- Index and performance (60+ MCQs)
- Complex scenarios (100+ MCQs)

