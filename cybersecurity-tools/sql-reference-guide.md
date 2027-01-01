# SQL Reference Guide — Reynaldo's Copy
Saved Jan 1, 2027. Four moves: Query, Filter, Join, Calculate.

## 1. Query a database
- **SELECT** — which columns to return. Required. `SELECT employee_id` one column. `SELECT *` all columns.
- **FROM** — which table to query. Required. `FROM employees`
- **ORDER BY** — sorts results. `ORDER BY department` ascending (ASC default). `ORDER BY city DESC` descending. `ORDER BY country, city` multiple columns, first then second.
Cue: SELECT what, FROM where, ORDER BY sorts.

## 2. Apply filters
- **WHERE** — starts the filter. `WHERE title = 'IT Staff'`
- **AND** — both conditions true. `WHERE region = 5 AND country = 'USA'` Cue: AND narrows.
- **OR** — either condition true. `WHERE country = 'Canada' OR country = 'USA'` Cue: OR widens.
- **NOT** — flips a condition. `WHERE NOT country = 'Mexico'` Cue: NOT flips.
- **BETWEEN** — inclusive range, needs AND. `WHERE hiredate BETWEEN '2002-01-01' AND '2003-01-01'` Cue: fence posts count.
- **=** equal. **>** greater. **>=** greater or equal. **<** less. **<=** less or equal. The = lets the boundary in.
- **<>** and **!=** — both mean not equal.
- **LIKE** — pattern search. `WHERE title LIKE 'IT%'`
- **%** wildcard, any number of characters. `'a%'` starts with a. `'%a'` ends with a. `'%a%'` contains a.
- **_** wildcard, exactly one character. `'N_'` N plus one. `'a__'` a plus two.
Cue: % many, _ one.

## 3. Join tables
- **INNER JOIN** — only matches. 
```sql
SELECT * FROM employees
INNER JOIN machines ON employees.device_id = machines.device_id;
```
- **LEFT JOIN** — all left (after FROM) + matches, NULL for missing.
```sql
SELECT * FROM employees
LEFT JOIN machines ON employees.device_id = machines.device_id;
```
- **RIGHT JOIN** — all right (after JOIN) + matches. Swap tables and use LEFT instead.
- **FULL OUTER JOIN** — all records both tables. MariaDB: LEFT JOIN UNION RIGHT JOIN.
Cues: INNER only couples. LEFT keeps the left list. RIGHT keeps the right list. Main list first, LEFT JOIN, done.

## 4. Perform calculations
- **COUNT** — number of records. `SELECT COUNT(firstname)` skips NULLs. `COUNT(*)` all rows.
- **AVG** — average. `SELECT AVG(height)`
- **SUM** — total. `SELECT SUM(cost)`
- Also: **MIN** smallest, **MAX** largest, **COUNT(DISTINCT col)** unique values.
Cue: Many rows in, one answer out. WHERE filters first, aggregate second.
