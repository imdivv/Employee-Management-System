🧑‍💼 Simple Employee Management System (EMS)

A basic Employee Management System built using Java Swing for the graphical user interface and MySQL for data storage. The application supports standard CRUD operations (Create, Read, Update, Delete) for managing employee records.

🚀 Getting Started

Follow these steps to set up the project on your local machine.

Prerequisites

Java Development Kit (JDK)

MySQL Server

MySQL JDBC Driver (uses com.mysql.cj.jdbc.Driver)

External Library: net.proteanit.sql.DbUtils (used in ViewEmployee.java)

🛢️ Database Setup
1. Create the Database
CREATE DATABASE employeemanagementsystem;

2. Create Tables

Employee Table:

CREATE TABLE employee (
    name VARCHAR(30),
    fname VARCHAR(30),
    dob VARCHAR(30),
    salary VARCHAR(30),
    address VARCHAR(100),
    phone VARCHAR(15),
    email VARCHAR(50),
    education VARCHAR(30),
    designation VARCHAR(30),
    aadhar VARCHAR(15),
    empId VARCHAR(15)
);


Login Table:

CREATE TABLE login (
    username VARCHAR(20),
    password VARCHAR(20)
);

3. Insert Default Login Credentials
INSERT INTO login VALUES ('admin', '12345');

4. Update MySQL Connection (If Needed)

In Conn.java, update the username/password if they differ:

c = DriverManager.getConnection("jdbc:mysql:///employeemanagementsystem", "root", "codeforinterview");


Replace "root" and "codeforinterview" with your MySQL credentials.

▶️ Running the Application
Compile and Run
javac -cp .:mysql-connector-java-8.0.28.jar:rs2xml.jar *.java
java employee.management.system.Splash

Login Credentials

Username: admin

Password: 12345

🛠️ Features

Add new employee records

View all employees with table search functionality

Update employee information

Remove employee records

Simple and clean Java Swing UI

Database connectivity through JDBC

Includes splash screen and login interface

📁 Project Structure

Splash.java – Application splash/loading screen

Login.java – User authentication

Conn.java – Database connection manager

Home.java – Main navigation menu

AddEmployee.java – Add employee form

ViewEmployee.java – Table view of employee data

UpdateEmployee.java – Edit existing employee details

RemoveEmployee.java – Delete employee records by ID

✍️ Built With

Java

Java Swing

MySQL

JDBC

rs2xml.jar