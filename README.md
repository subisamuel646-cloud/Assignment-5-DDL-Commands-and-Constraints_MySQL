# Assignment-5-DDL-Commands-and-Constraints_MySQL
MySQL_Assignment 5: DDL Commands and Constraints
DDL Commands :
1. Table Creation (CREATE): Write the SQL statements to create a database named “employee” and the following tables based on the provided schema:
⦿ Departments
⦿ Location
⦿ Employees

Sol:  Use CREATE TABLE command of DDL
e.g create database Employee;
use Employee;

create table Employees (
employee_id int primary key auto_increment,
employee_name varchar(50) not null,
gender ENUM('M', 'F') not null default 'M',
.......
Department_id int , foreign key(Department_id) references
Departments(Department_id),
location_id int , foreign key(location_id) references
location(location_id)
);

2. Table Alteration (ALTER): Consider the following scenarios and write the SQL statements to alter the structure of the tables accordingly:
⦿ Add a new column named "email" to the Employees table to store employee email addresses.

Sol: ALTER TABLE Employees ADD COLUMN email VARCHAR(100) unique;

⦿ Modify the data type of the "designation" column in the Employees table to support a wider range of values.

Sol: ALTER TABLE Employees MODIFY COLUMN designation VARCHAR(150);

⦿ Drop the “age” column from the Employees table.

Sol: ALTER TABLE Employees DROP COLUMN age;

⦿ Rename the “hire_date” column to “date_of_joining”.

Sol: ALTER TABLE Employees RENAME COLUMN hire_date TO date_of_joining;


3. Table Renaming (RENAME): Rewrite the SQL statements to rename the
following tables:
⦿ Rename the "Departments" table to "Departments_Info".

Sol: RENAME TABLE Departments TO Departments_info;

⦿ Rename the "Location" table to "Locations".

Sol: RENAME TABLE Location TO Locations;


4. Table Truncation (TRUNCATE): Write an SQL statement to truncate the
Employees table.

Sol: TRUNCATE TABLE Employees;

5. Database & Table Dropping (DROP): Write the SQL statements to drop the
Employees table and then the “employee” database.

Sol: drop table Employees;
drop database Employee;


Constraints :
1. Database Recreation:
⦿ Drop the 'employee' database if it exists and recreate it using the
provided schema, ensuring that all tables are created with the
appropriate constraints as instructed.

Sol: Use the Create table command to create the tables as the above with same constraints

2. Departments Table:
⦿ Ensure that the "department_id" uniquely identifies each department.
⦿ Set up constraints on the "department_name" to avoid duplicate and null
entries.

Sol: Use create table command
create table Departments_Info (Department_id int primary key auto_increment, 
department_name varchar(100) unique not null);

3. Location Table:
⦿ Establish a mechanism to automatically generate unique identifiers for
each location, ensuring that they are incremented sequentially.
⦿ Implement constraints to prevent the insertion of null and duplicate
locations.

Sol: create table Locations (location_id int primary key auto_increment, 
location varchar(30) unique not null);

4. Employees Table:
⦿ Guarantee that each employee has a distinct identifier.
⦿ Create a restriction to ensure that the employee's name is always
provided.
⦿ Limit the acceptable values for the "gender" field to only 'M' or 'F'.
⦿ Enforce a condition to ensure that the employee's age is 18 or above.
⦿ Automatically assign the current date to the "hire_date" field if not
specified.
⦿ Establish links between the "department_id" and "location_id" fields in
the "employees" table and their respective tables.

Sol: create table Employees (
employee_id int primary key auto_increment,
employee_name varchar(50) not null,
gender ENUM('M', 'F') not null check (gender IN ('M', 'F')),
age int not null check(age >= 18) ,
email VARCHAR(100) unique ,
hire_date date default (current_date),
designation varchar(150) ,
salary decimal(10,2) default 0,
Department_id int , foreign key(Department_id) references 
Departments_Info(Department_id),
location_id int , foreign key(location_id) references 
locations(location_id)
);
