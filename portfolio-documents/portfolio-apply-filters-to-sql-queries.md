# Portfolio Activity: Apply filters to SQL queries

## Project description

As a security professional at a large organization, I investigated potential security issues involving login attempts and employee machines. I queried the organization's `employees` and `log_in_attempts` tables in MariaDB, using SQL filters with the AND, OR, and NOT operators to retrieve specific records. Each query below isolates the exact data needed for one part of the investigation, from after-hours failed logins to department-by-department machine updates.

## Retrieve after hours failed login attempts

```sql
SELECT *
FROM log_in_attempts
WHERE login_time > '18:00:00' AND success = 0;
```

This query retrieves every column from the `log_in_attempts` table, filtered by two conditions joined with AND, so both must be true. The first condition, `login_time > '18:00:00'`, keeps only login attempts made after 6:00 p.m., when business hours end; the time value is placed in single quotes because it is time data. The second condition, `success = 0`, keeps only failed attempts, because MySQL stores the Boolean value FALSE as 0 (and TRUE as 1), and Boolean values are not placed in quotes. Together, the filters identify failed login attempts that occurred after business hours, which could indicate someone trying to access the system when no employees should be logging in.

## Retrieve login attempts on specific dates

```sql
SELECT *
FROM log_in_attempts
WHERE login_date = '2022-05-09' OR login_date = '2022-05-08';
```

This query retrieves all login attempts from the `log_in_attempts` table that occurred on 2022-05-09, the day of a suspicious event, or on 2022-05-08, the day before it. The OR operator returns a record when either condition is true, which widens the search to cover both days. Even though both conditions check the same `login_date` column, the column name must be written out in full on both sides of OR. The dates are placed in single quotes because they are date data. Reviewing both days helps establish what normal activity looked like before the event and what changed on the day it happened.

## Retrieve login attempts outside of Mexico

```sql
SELECT *
FROM log_in_attempts
WHERE NOT country LIKE 'MEX%';
```

This query retrieves all login attempts that did not originate in Mexico. The `country` column stores Mexico in two forms, MEX and MEXICO, so an exact match would miss records. Instead, LIKE with the pattern `'MEX%'` matches any value that starts with MEX, because the % wildcard stands for any number of additional characters, including none. The NOT operator then negates that condition, returning every record whose country does not match the pattern. This allowed the investigation to focus on login activity from outside Mexico, since the team had already determined the suspicious activity did not originate there.

## Retrieve employees in Marketing

```sql
SELECT *
FROM employees
WHERE department = 'Marketing' AND office LIKE 'East%';
```

This query retrieves all columns from the `employees` table for employees in the Marketing department who work in the East building, so their machines can receive security updates. The AND operator requires both conditions to be true. The first condition, `department = 'Marketing'`, is an exact match on the department column. The second condition uses LIKE with the pattern `'East%'` to match every office in the East building, such as East-170 and East-320, since the % wildcard fills in the office number. Combining an exact match with a pattern match narrows the results to exactly the employees whose machines need the update.

## Retrieve employees in Finance or Sales

```sql
SELECT *
FROM employees
WHERE department = 'Finance' OR department = 'Sales';
```

This query retrieves records for all employees in the Finance department or the Sales department, whose machines need a different security update. The OR operator returns a record when either condition is true, so employees from both departments are included in one result set. Because both conditions are based on the same column, `department` is specified in both conditions. Using OR here is more efficient than running two separate queries and combining the results by hand.

## Retrieve all employees not in IT

```sql
SELECT *
FROM employees
WHERE NOT department = 'Information Technology';
```

This query retrieves records for every employee who is not in the Information Technology department. The NOT operator negates the condition `department = 'Information Technology'`, returning all records that do not match it. This was needed because IT employees had already received the security update, and the team needed a list of everyone else whose machines still needed it. Filtering for what does not match is often the fastest way to find the remaining work in an update or investigation.

## Summary

In this activity, I used SQL filters to investigate login activity and identify employee machines needing security updates. I combined conditions with AND to find failed after-hours logins and Marketing employees in the East building, used OR to cover two dates and two departments, and used NOT to exclude logins from Mexico and employees in IT. I also used LIKE with the % wildcard to match patterns, such as country values starting with MEX and offices in the East building, and filtered on date and time values placed in single quotes. These filtering skills let a security analyst pull exactly the records an investigation needs from large datasets, instead of reviewing every record by hand.
