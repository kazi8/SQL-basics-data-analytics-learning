select @@VERSION;

--Create database
create DATABASE TestDB;
GO

--This retrieves the names of all databases on SQL Server instance.
SELECT name FROM sys.databases;
GO

--This simply returns a constant string value as a result set to confirm that your query execution (and database connection) is working.
SELECT 'Connected successfully!' AS Status;

--This returns detailed information about the installed version of Microsoft SQL Server.
SELECT @@VERSION AS SqlVersion;

--Create database
CREATE DATABASE DemoDB;

--This retrieves the names of all databases on SQL Server instance.
SELECT name FROM sys.databases;

-- Check SQL Server version
SELECT @@VERSION AS SqlVersion;

-- Create a sample database
CREATE DATABASE SampleDB;

-- Switch to the new database
USE SampleDB;

-- Create a table
CREATE TABLE People (
    Id INT IDENTITY(1,1) PRIMARY KEY,
    Name NVARCHAR(100),
    Age INT
);

-- Insert sample data
INSERT INTO People (Name, Age)
VALUES ('Alice', 30),
       ('Bob', 25),
       ('Charlie', 35);

-- Query the table
SELECT * FROM People;

-- List all databases
SELECT name FROM sys.databases;

--Create table
create table Employees (
    EmployeeID int primary key,
    FirstName Varchar(50),
    LastName Varchar(50),
    Department varchar(50),
    Salary int,
    JoiningDate Date
);

--drop table Employees;

--Retrieve all the columns from the table
Select * from Employees;

--Insert value to columns
insert into Employees (EmployeeID, FirstName, LastName, Department, Salary, JoiningDate)
VALUES
(1, 'Kazi','Islam','IT', 5000, '2022-01-15'),
(2, 'Shirajum','Monira','Data Analyst', 6000, '2023-06-30'),
(3, 'Bushra','Fareeha', 'HR', 7000, '2026-04-25');

--Retrieve all the columns from the table
select * from Employees;

--select specific columns
select FirstName, LastName, Department from Employees;

--where clause
select FirstName, LastName, Salary from Employees
where Department = 'HR';

--Order by clause
select FirstName, Department, Salary from Employees
order by Salary Desc;

--Combining where and order by clause
select FirstName, Department, Salary from Employees
where Salary > 5000
order by salary Desc;

--Create table
create table Students(
    student_id int primary key,
    student_name varchar(50),
    class_name varchar(50)
);

--Create table
create table Courses(
    course_id int primary key,
    course_name varchar(50),
    teacher_name varchar(50)
);

--Create table
create table Enrollments(
    enrollment_id int,
    student_id int,
    course_id int,
    grade varchar(10),
    foreign key (student_id) references Students(student_id),
    foreign key (course_id) references Courses (course_id)
);

--Retrieve all the columns from the table
select * from Enrollments;

--insert value to the columns
insert into Students (student_id, student_name, class_name)
    values
    (1, 'Noor Ruhan', 'AI in Medicine'),
    (2, 'Bushra Hossain','Scientific algorithm'),
    (3, 'Kazi Islam','Database for Data Analyst'),
    (4, 'Afsana Liza','Banking Finance'),
    (5, 'Redwan Ahmed','Cryptography');

--Retrieve all the columns from the table
select * from Students;

--insert value to the columns
insert into Courses (course_id, course_name, teacher_name)
    values 
    (1, 'Randomized Algorithms','Andreas Jakoby'),
    (2, 'Simulation and Modeling','Syed Akter Hossain'),
    (3, 'Numerical Methods','Syed Ashiqur Rahman'),
    (4, 'Database with Oracle','Fayezur Rahman'),
    (5, 'English 1 and 2','Howard Etkinson');

--Retrieve all the columns from the table
select * from Courses;

--insert value to the columns
insert into Enrollments (enrollment_id, course_id, grade)
    VALUES
    (1, 2, 5, 'A-'),
    (2, 3, 2, 'B-'),
    (3, 1, 3, 'B+'),
    (4, 4, 1, 'C'),
    (5, 5, 4, 'A');

--Retrieve all the columns from the table
select * from Enrollments;

--Inner join between tables
select s.student_name, c.course_name, e.grade
from Enrollments e Inner Join Students s ON e.student_id = s.student_id 
Inner Join Courses c on e.course_id = c.course_id;

--Left join between tables
select s.student_name, c.course_name, e.grade
from Students s Left Join Enrollments e on s.student_id = e.student_id
left join Courses c on e.course_id = c.course_id;

--Right join between tables
select s.student_name, c.course_name, e.grade
from Students s Right Join Enrollments e on s.student_id = e.student_id
Right Join Courses c on e.course_id = c.course_id;

--Full outer join between tables
select s.student_name, c.course_name, e.grade
from Students s full outer join Enrollments e on s.student_id = e.student_id
full outer join Courses c on e.course_id = c.course_id;

--Create table
create table Employee (
    EMPID int Primary Key,
    FirstName varchar (50),
    LastName varchar (50),
    Department varchar (50),
    Salary decimal (10,2),
    HireDate Date
);

--insert value to the columns
insert into Employee (EMPID, FirstName, LastName, Department, Salary, HireDate)
VALUES(101, 'Afsana','Liza','IT',45000.00,'2025-02-25');

--Retrieve all the columns from the table
select * from Employee;

--Modify value in the column
update Employee
set Salary = 55000
where EMPID = 101;

--delete data from column
delete from Employee
where EMPID = 101;

--Retrieve all the columns from the table
select * from Employee;


--Retrieve all the columns from the table
select * from Employees;

--Start grouping my SQL operations together so they are treated as one unit
begin transaction;
update Employees
set Salary = salary +1000
where Department = 'HR';

--Save everything (make permanent)
commit;

--Retrieve all the columns from the table
select * from Employees;

--Start grouping my SQL operations together so they are treated as one unit
begin transaction;
delete from Employees
where Department = 'HR';

--used to undo changes made during a transaction. It cancels everything you did after BEGIN TRANSACTION.
Rollback;

--Retrieve all the columns from the table
select * from Employees;
