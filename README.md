Attendance Management System
A simple C++ console application that allows users to mark, view, and search attendance using file handling.
The program saves attendance data in a CSV file and supports multi-word names.
Features
Mark attendance with Roll Number, Name, Date, and Status (P/A)
View all stored attendance records in a formatted table
Search attendance records by Roll Number
Automatically stores data in attendance.csv
Handles multi-word names properly
Input validation for attendance status
Technologies Used
Language: C++
Concepts: Classes, File Handling, Input/Output Streams, CSV, String Formatting
File Structure
Attendance-Management-System/
│
├── attendance.cpp        # Main C++ source code
├── attendance.csv        # Attendance data file (created automatically)
└── README.md             # Project documentation
How to Compile and Run
Using g++ (Command Line)
g++ attendance.cpp -o attendance
./attendance
Using an IDE
Open attendance.cpp in your IDE (e.g., Code::Blocks, Dev-C++, Visual Studio, etc.)
Build and run the program.
Program Menu
======= Attendance Management System =======
1. Mark Attendance
2. View All Attendance
3. Search Attendance by Roll No
4. Exit
Enter your choice:
Example Usage
Mark Attendance
Enter Roll Number: 101
Enter Name: John Doe
Enter Date (DD-MM-YYYY): 10-11-2025
Enter Status (P/A): P
Attendance Marked Successfully.
View Attendance
----- Attendance Records -----
Roll No        Name                     Date           Status
---------------------------------------------------------------
101            John Doe                 10-11-2025     P
Search Attendance
Enter Roll Number to Search: 101

Record Found:
Roll No: 101
Name: John Doe
Date: 10-11-2025
Status: P
Data Format (attendance.csv)
The data is stored in a CSV format like this:
101, John Doe,10-11-2025, P
102, Jane Smith,10-11-2025, A
Possible Future Improvements
Prevent duplicate entries for the same Roll Number and Date
Add options to edit or delete attendance records
Generate attendance reports
Create a GUI-based version (e.g., using Qt or SFML)
