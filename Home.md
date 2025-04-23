Welcome to the student-management-system wiki!
Student Management System
A simple console-based application written in C that allows you to manage student records through a user-friendly menu interface.

Features
Add a student (ID, Name, GPA)

Display all students

Search for a student by ID

Delete a student by ID

Menu-driven interface with basic input validation

🛠️ Technologies Used
Language: C

Compiler: GCC or any C99-compatible compiler

Environment: Command-line (Terminal/Console)

🚀 Getting Started
✅ Prerequisites
Make sure you have a C compiler installed, such as:

GCC (sudo apt install gcc on Linux)

Code::Blocks or Dev-C++ on Windows

📦 Compiling the Program
Open a terminal or command prompt and run:

bash
Copy
Edit
gcc -o student_management main.c
./student_management

 Code Structure
main() – Menu and main loop

addStudent() – Adds a new student

displayStudents() – Lists all students

searchStudent() – Finds a student by ID

deleteStudent() – Removes a student from the list

 Notes
Maximum students: 100 (modifiable via #define MAX_STUDENTS)

Input is taken from the console

No file/database storage (in-memory only)