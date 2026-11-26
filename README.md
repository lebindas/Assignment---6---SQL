# Assignment---6---SQL
Assignment - 6 - SQL


# MySQL Assignment 2 – Querying Data

## Database Tables
- `Employees`
- `Departments`
- `Location`

## SQL Topics and Queries

### 1. DISTINCT
**Description:** Retrieves unique salary values from the Employees table.

**Method:** `SELECT DISTINCT salary`

### 2. Column Alias (AS)
**Description:** Renames columns in the query output.

**Method:** `AS Employee_Age`, `AS Employee_Salary`

### 3. WHERE Clause and Operators
**Description:** Filters employees based on salary and hiring date.

**Method:** `WHERE salary > 50000 AND hire_date < '2016-01-01'`

### 4. UPDATE
**Description:** Updates the missing employee designation.

**Method:** `UPDATE Employees SET designation = 'Data Scientist' WHERE employee_id = 5004`

### 5. ORDER BY
**Description:** Sorts employees by department ID in ascending order and salary in descending order.

**Method:** `ORDER BY department_id ASC, salary DESC`

### 6. LIMIT
**Description:** Displays the first five employees hired in 2018.

**Method:** `WHERE YEAR(hire_date) = 2018 ORDER BY hire_date LIMIT 5`

### 7. Aggregate Functions
**Description:** Performs calculations on employee data.

- `SUM()` – Calculates the total salary of Finance department employees.
- `MIN()` – Finds the minimum employee age.
- `MAX()` – Finds the maximum salary.
- `AVG()` – Calculates the average salary.
- `COUNT()` – Counts the number of employees.

### 8. GROUP BY
**Description:** Groups records based on common values.

**Method:**
- `GROUP BY location_id` – Finds the maximum salary for each location.
- `GROUP BY designation` – Calculates the average salary for each designation containing 'Analyst'.

### 9. HAVING
**Description:** Filters grouped results using aggregate conditions.

**Method:**
- `HAVING COUNT(employee_id) < 3` – Finds departments with fewer than three employees.
- `HAVING AVG(age) < 30` – Finds locations where the average age of female employees is below 30.

### 10. INNER JOIN
**Description:** Retrieves employee names, designations, and department names for employees assigned to a department.

**Method:** `INNER JOIN Departments ON Employees.department_id = Departments.department_id`

### 11. LEFT JOIN
**Description:** Displays all departments along with their employee counts, including departments without employees.

**Method:** `LEFT JOIN Employees ON Departments.department_id = Employees.department_id`

### 12. RIGHT JOIN
**Description:** Displays all locations along with assigned employee names, including locations without employees.

**Method:** `RIGHT JOIN Location ON Employees.location_id = Location.location_id`

---

## Tools
- MySQL
- MySQL Workbench
