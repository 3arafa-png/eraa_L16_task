--Part 1: Database Creation

--Create CompanyDB database
CREATE DATABASE CompanyDB;

----------------------------------------------------

--2. Create Sales schema

CREATE SCHEMA Sales;
--------------------------------------------


--3. Create Sequence
CREATE SEQUENCE Sales.EmployeeID_Sequence
AS INT
START WITH 1
INCREMENT BY 1;
----------------------------------------


--4. Create employees table
CREATE TABLE Sales.employees
(
    employee_id INT DEFAULT (NEXT VALUE FOR Sales.EmployeeID_Sequence),
    first_name VARCHAR(50),
    last_name VARCHAR(50),
    salary DECIMAL(10,2)
);


--------------------------------------------
--5. Add hire_date column
ALTER TABLE Sales.employees
ADD hire_date DATE;
-----------------------------------------------


--6. Insert mock data
INSERT INTO Sales.employees
    (first_name, last_name, salary, hire_date)
VALUES
    ('Ahmed', 'Smith', 60000, '2020-05-15'),
    ('John', 'Johnson', 75000, '2021-03-10'),
    ('Jane', 'Williams', 55000, '2022-07-20'),
    ('Mohamed', 'Anderson', 45000, '2020-11-01'),
    ('Ali', 'Martin', 85000, '2023-01-12'),
    ('Omar', 'Wilson', 50000, '2019-06-25'),
    ('Sara', 'Brown', 65000, '2020-09-18'),
    ('Adam', 'Thomas', 40000, NULL),
    ('Manal', 'Taylor', 58000, '2024-02-14'),
    ('Jane', 'Smith', 92000, '2021-12-01');


----------------------------------------------------------------
--Part 2: Data Manipulation Exercises
--1. Select all columns


SELECT *
FROM Sales.employees;

----------------------------------------------------------------

--2. Retrieve first_name and last_name
SELECT first_name, last_name
FROM Sales.employees;

----------------------------------------------------------------

--3. Retrieve full name in one column
SELECT CONCAT(first_name, ' ', last_name) AS FullName
FROM Sales.employees;

----------------------------------------------------------------

--4. Show average salary
SELECT AVG(salary) AS AverageSalary
FROM Sales.employees;

----------------------------------------------------------------

--5. Employees whose salary is greater than 50000
SELECT *
FROM Sales.employees
WHERE salary > 50000;

----------------------------------------------------------------

--6. Employees hired in 2020
SELECT *
FROM Sales.employees
WHERE YEAR(hire_date) = 2020;


----------------------------------------------------------------

--7. Last names starting with S
SELECT *
FROM Sales.employees
WHERE last_name LIKE 'S%';

----------------------------------------------------------------

--8. Top 10 highest-paid employees
SELECT TOP 10 *
FROM Sales.employees
ORDER BY salary DESC;

----------------------------------------------------------------

--9. Employees with salaries between 40000 and 60000
SELECT *
FROM Sales.employees
WHERE salary BETWEEN 40000 AND 60000;

----------------------------------------------------------------

--10. Employees with names containing 'man'
SELECT *
FROM Sales.employees
WHERE first_name LIKE '%man%'
   OR last_name LIKE '%man%';

   ----------------------------------------------------------------

--11. Employees with NULL hire_date
SELECT *
FROM Sales.employees
WHERE hire_date IS NULL;
----------------------------------------------------------------


--12. Employees with salary in (40000, 45000, 50000)
SELECT *
FROM Sales.employees
WHERE salary IN (40000, 45000, 50000);
----------------------------------------------------------------


--13. Employees hired between 2020-01-01 and 2021-01-01
SELECT *
FROM Sales.employees
WHERE hire_date BETWEEN '2020-01-01' AND '2021-01-01';

----------------------------------------------------------------

--14. List employees by salary descending
SELECT *
FROM Sales.employees
ORDER BY salary DESC;

----------------------------------------------------------------

--15. First 5 employees ordered by last_name ascending
SELECT TOP 5 *
FROM Sales.employees
ORDER BY last_name ASC;

----------------------------------------------------------------

--16. Salary greater than 55000 and hired in 2020
SELECT *
FROM Sales.employees
WHERE salary > 55000
AND YEAR(hire_date) = 2020;

----------------------------------------------------------------

--17. Employees whose first name is John or Jane
SELECT *
FROM Sales.employees
WHERE first_name IN ('John', 'Jane');

----------------------------------------------------------------

--18. Salary less than or equal to 55000 and hire date after 2022-01-01
SELECT *
FROM Sales.employees
WHERE salary <= 55000
AND hire_date > '2022-01-01';

----------------------------------------------------------------

--19. Employees earning more than average salary
SELECT *
FROM Sales.employees
WHERE salary >
(
    SELECT AVG(salary)
    FROM Sales.employees
);

----------------------------------------------------------------

--20. Display the 3rd to 7th highest-paid employees
SELECT *
FROM Sales.employees
ORDER BY salary DESC
OFFSET 2 ROWS
FETCH NEXT 5 ROWS ONLY;

----------------------------------------------------------------

--21. Employees hired after 2021-01-01 in alphabetical order
SELECT *
FROM Sales.employees
WHERE hire_date > '2021-01-01'
ORDER BY first_name ASC;

----------------------------------------------------------------

--22. Salary greater than 50000 and last name not starting with A
SELECT *
FROM Sales.employees
WHERE salary > 50000
AND last_name NOT LIKE 'A%';

----------------------------------------------------------------

--23. Employees whose salary is NOT NULL
SELECT *
FROM Sales.employees
WHERE salary IS NOT NULL;

----------------------------------------------------------------

--24. Names containing 'e' or 'i' and salary greater than 45000
SELECT *
FROM Sales.employees
WHERE
(
    first_name LIKE '%e%'
    OR first_name LIKE '%i%'
    OR last_name LIKE '%e%'
    OR last_name LIKE '%i%'
)
AND salary > 45000;

----------------------------------------------------------------
--25. Create departments table
CREATE TABLE Sales.departments
(
    department_id INT PRIMARY KEY,
    department_name VARCHAR(100),
    manager_id INT,

    CONSTRAINT FK_Departments_Manager
    FOREIGN KEY (manager_id)
    REFERENCES Sales.employees(employee_id)
);

----------------------------------------------------------------


--26. Add department_id to employees and create Foreign Key
ALTER TABLE Sales.employees
ADD department_id INT;

----------------------------------------------------------------

ALTER TABLE Sales.employees
ADD CONSTRAINT FK_Employees_Departments
FOREIGN KEY (department_id)
REFERENCES Sales.departments(department_id);


----------------------------------------------------------------

--Insert departments
INSERT INTO Sales.departments
    (department_id, department_name, manager_id)
VALUES
    (1, 'IT', 1),
    (2, 'HR', 2),
    (3, 'Finance', 3),
    (4, 'Sales', 4);

----------------------------------------------------------------

--Assign employees to departments
UPDATE Sales.employees
SET department_id =
    CASE
        WHEN employee_id IN (1, 5) THEN 1
        WHEN employee_id IN (2, 6) THEN 2
        WHEN employee_id IN (3, 7) THEN 3
        WHEN employee_id IN (4, 8) THEN 4
        ELSE NULL
    END;

----------------------------------------------------------------

--27. Retrieve all employees with their department names (INNER JOIN)
SELECT
    e.employee_id,
    e.first_name,
    e.last_name,
    d.department_name
FROM Sales.employees e
INNER JOIN Sales.departments d
    ON e.department_id = d.department_id;

----------------------------------------------------------------

--28. Retrieve employees who don't belong to any department (LEFT JOIN)
SELECT
    e.employee_id,
    e.first_name,
    e.last_name
FROM Sales.employees e
LEFT JOIN Sales.departments d
    ON e.department_id = d.department_id
WHERE d.department_id IS NULL;

----------------------------------------------------------------

--29. Show all departments and their employee count
SELECT
    d.department_id,
    d.department_name,
    COUNT(e.employee_id) AS EmployeeCount
FROM Sales.departments d
LEFT JOIN Sales.employees e
    ON d.department_id = e.department_id
GROUP BY
    d.department_id,
    d.department_name;

----------------------------------------------------------------

--30. Retrieve the highest-paid employee in each department
SELECT
    d.department_name,
    e.first_name,
    e.last_name,
    e.salary
FROM Sales.employees e
INNER JOIN Sales.departments d
    ON e.department_id = d.department_id
INNER JOIN
(
    SELECT
        department_id,
        MAX(salary) AS MaxSalary
    FROM Sales.employees
    GROUP BY department_id
) AS HighestSalary
    ON e.department_id = HighestSalary.department_id
    AND e.salary = HighestSalary.MaxSalary;
----------------------------------------------------------------


--Part 4: Stored Procedures and Triggers
--Part 1: Stored Procedures
Create Employees table
CREATE TABLE dbo.Employees
(
    Id INT PRIMARY KEY IDENTITY(1,1),
    FirstName VARCHAR(50),
    LastName VARCHAR(50),
    Salary DECIMAL(10,2)
);
----------------------------------------------------------------



--1. Create GetAllEmployees
CREATE PROCEDURE dbo.GetAllEmployees
AS
BEGIN
    SELECT *
    FROM dbo.Employees;
END;

----------------------------------------------------------------



--2. Create GetHighSalaryEmployees
CREATE PROCEDURE dbo.GetHighSalaryEmployees
    @MinSalary DECIMAL(10,2)
AS
BEGIN
    SELECT *
    FROM dbo.Employees
    WHERE Salary > @MinSalary;
END;

----------------------------------------------------------------



--3. Create AddEmployee
CREATE PROCEDURE dbo.AddEmployee
    @FirstName VARCHAR(50),
    @LastName VARCHAR(50),
    @Salary DECIMAL(10,2)
AS
BEGIN
    INSERT INTO dbo.Employees
        (FirstName, LastName, Salary)
    VALUES
        (@FirstName, @LastName, @Salary);
END;

----------------------------------------------------------------


--Part 2: Trigger
Create EmployeeLog table
CREATE TABLE dbo.EmployeeLog
(
    Id INT IDENTITY(1,1) PRIMARY KEY,
    EmployeeId INT,
    [Action] VARCHAR(50),
    ActionDate DATETIME
);

----------------------------------------------------------------


--Create AFTER INSERT Trigger
CREATE TRIGGER dbo.trg_AfterInsert_Employees
ON dbo.Employees
AFTER INSERT
AS
BEGIN
    INSERT INTO dbo.EmployeeLog
        (EmployeeId, [Action], ActionDate)
    SELECT
        Id,
        'INSERT',
        GETDATE()
    FROM inserted;
END;

----------------------------------------------------------------


--Test Stored Procedures and Trigger
EXEC dbo.AddEmployee
    @FirstName = 'Ahmed',
    @LastName = 'Mohamed',
    @Salary = 60000;

----------------------------------------------------------------

EXEC dbo.GetAllEmployees;

----------------------------------------------------------------

EXEC dbo.GetHighSalaryEmployees
    @MinSalary = 50000;
----------------------------------------------------------------


SELECT *
FROM dbo.EmployeeLog;

----------------------------------------------------------------

---------------------------------------------------------------
search task 
---------------
--------------
DELETE:Removes specific or all records from a table.
TRUNCATE:Removes all records while keeping the table structure.
Transaction:Log	Records database modifications and supports recovery.
Transaction:Log Backup	Saves log records and enables point-in-time recovery.
Database Job:Automates repetitive database tasks.






