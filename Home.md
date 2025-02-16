# Part-4 SQL Window Function & Interview Questions

### ROW_NUMBER()
* Assigns a unique sequential number to each row within a partition.
* If multiple rows have the same value in ORDER BY, their row numbers will still be unique.

Example
Find the rank of employees based on their salary within each department.
``` SQL 
SELECT emp_id, department, salary,
       ROW_NUMBER() OVER (PARTITION BY department ORDER BY salary DESC) AS row_num
FROM employees;
```

***

### RANK()
* Similar to ROW_NUMBER (), but assigns the same rank to duplicate values.
* Skips ranking numbers after ties.

```SQL
SELECT emp_id, department, salary,
       RANK() OVER (PARTITION BY department ORDER BY salary DESC) AS rank
FROM employees;
```
📌 If two employees have the same salary, they will share the same rank, and the next rank will be skipped (e.g., 1, 2, 2, 4).

***

### DENSE_RANK()
* Similar to RANK(), but does not skip ranks.
* After duplicate ranks, the next rank continues sequentially.
```SQL
SELECT emp_id, department, salary,
       DENSE_RANK() OVER (PARTITION BY department ORDER BY salary DESC) AS dense_rank
FROM employees;
```
📌 If two employees have the same salary, they get the same rank, but the next rank continues normally (e.g., 1, 2, 2, 3).

***

### CUMULATIVE SUM (SUM () OVER)
Computes a running total within a partition.

```SQL
SELECT department, emp_id, salary,
       SUM(salary) OVER (PARTITION BY department ORDER BY emp_id) AS cumulative_salary
FROM employees;
```
📌 Calculate cumulative sales per department.

***

### LEAD()
* Retrieves the value of the next row within a partition.
Example: Find the next employee's salary for each employee.
```SQL
SELECT emp_id, department, salary,
       LEAD(salary) OVER (PARTITION BY department ORDER BY salary) AS next_salary
FROM employees;
```
📌 Shows the salary of the next row. If no next row exists, returns NULL.

***

### LAG()
* Retrieves the value of the previous row within a partition.
Example: Find the previous employee's salary for each employee.
```SQL
SELECT emp_id, department, salary,
       LAG(salary) OVER (PARTITION BY department ORDER BY salary) AS prev_salary
FROM employees;
```
📌 Shows the salary of the previous row. If no previous row exists, returns NULL.

***

### NTH_VALUE ()
* Returns the nth value from a column in a given window (partition).
Example: Finding the 3rd Highest Salary in Each Department
```SQL
SELECT emp_id, department, salary,
       NTH_VALUE(salary, 3) OVER (PARTITION BY department ORDER BY salary DESC) AS third_highest_salary
FROM employees;
```



