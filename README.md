Project Title

Database-Oriented Hostel Management for Better Administration

📖 Project Description

The Hostel Management System is a DBMS-based application designed to simplify and automate hostel administration tasks. It centralizes major hostel operations such as room booking, room allocation, resident data management, fee tracking, complaint handling, and access log monitoring.

This system reduces manual workload, ensures accurate data handling, improves security through authentication and logs, and provides a transparent system for hostel administrators and residents.

🎯 Objectives

Automate hostel room booking and allocation

Maintain accurate resident and room information

Track hostel fee details and food preferences

Provide secure login for users and admins

Maintain access logs for security and tracking

Improve efficiency in hostel administration

🧩 System Modules
1. Dashboard

Shows overview of hostel system

Displays user-specific updates and status

2. Book Hostel

Allows users to book hostel rooms

Stores booking details such as duration, food option, etc.

3. Room Details

Displays available rooms

Shows room fee, seater type, and amenities

4. My Profile

Allows users to view and update their personal details

5. Change Password

Secure option for updating password

6. Access Log

Tracks login/logout activities of users and admins

Helps in security monitoring

7. User Login

Login interface for registered hostel users

8. Admin Login

Separate login for hostel administrators

Provides admin-level control

9. User Registration

New users can register and create an account

Includes input validation

📝 User Registration Fields

Registration Number

First Name

Middle Name

Last Name

Gender

Contact Number

Email ID

Password

🛏️ Book Hostel Module Fields
Room Information

Room Number

Seater Type

Fees per Month

Food Status (With / Without Food)

Stay From Date

Duration of Stay

📂 Information Categories
a) Personal Information

Name details

Contact information

Identification details

b) Room-Related Information

Room allocation details

Room type and seater capacity

Occupancy information

c) Correspondence Address

Permanent address

Communication details

🔐 Authentication
Login Method

Email and Password

Separate Interfaces

User Login

Admin Login

✅ Key Functional Requirements

User registration with validation

Room booking process

Profile management

Secure login mechanism

Access log tracking for both users and admins

Password change functionality

⚙️ System Constraints

Must comply with data privacy rules

Secure storage of sensitive user data

Strong authentication to prevent unauthorized access

Proper database constraints (PK, FK, data types)

🗃️ Database Design (ER to Relational Schema)

The database schema is designed based on the ER diagram and includes the following tables:

📌 Main Tables

Users → stores user details

Rooms → stores room information

RoomAllocation → handles relationship between users and rooms

Registration → stores registration information

AccessLog → tracks login/logout activities

The schema uses:

Primary Keys (PK)

Foreign Keys (FK)

Proper normalization

Data validation constraints

🛠️ Technologies Used

Frontend: (Add your frontend tech here, ex: HTML/CSS/Bootstrap/React)

Backend: (Add backend tech here, ex: PHP / Java / Python / Node.js)

Database: MySQL / PostgreSQL (mention what you used)

Tools: XAMPP / WAMP / VS Code / MySQL Workbench

🚀 How to Run the Project

Clone or download the project

Import the database file into MySQL

Configure DB connection settings

Run the project server (XAMPP / Node / Django / etc.)

Open the application in the browser

Login as User or Admin

👨‍💻 User Roles
👤 User

Register and login

View room details

Book hostel room

Update profile

Change password

View access log

🛡️ Admin

Login securely

View users and room allocation

Monitor access logs

Manage rooms and allocations

📌 Future Enhancements

Fee payment gateway integration

Complaint management module (with tracking)

Automated room availability updates

Email notifications for booking and payments

Admin analytics dashboard (charts, occupancy, fees collected)
