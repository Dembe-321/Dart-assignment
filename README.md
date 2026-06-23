[README.txt](https://github.com/user-attachments/files/29252306/README.txt)
============================================
STUDENT COURSE REGISTRATION SYSTEM - README
============================================

A console-based application to manage students, courses, and registrations
for a small training centre. Built with Dart.

--------------------------------------------
PREREQUISITES
--------------------------------------------
1. Install the Dart SDK from https://dart.dev/get-dart
2. Verify installation by opening a terminal / command prompt and typing:
       dart --version
   You should see the Dart version number.

--------------------------------------------
FILES INCLUDED
--------------------------------------------
- main.dart           : Complete application source code.
- students.txt        : (auto-generated) Stores student records.
- courses.txt         : (auto-generated) Stores course records.
- registrations.txt   : (auto-generated) Stores registration records.
- README.txt          : This file.

--------------------------------------------
HOW TO RUN
--------------------------------------------
1. Place main.dart (and this README) in a folder of your choice.
2. Open a terminal / command prompt in that folder.
3. Run the program with:
       dart main.dart
4. The main menu will appear.

--------------------------------------------
MENU OPTIONS
--------------------------------------------
1. Add Student
   - Enter: Student ID, First name, Last name, Cellphone.
   - Validates that all fields are filled and ID is unique.

2. View Students
   - Displays a table of all stored students.
   - Shows ID, name, and cellphone.

3. Add Course
   - Enter: Course code, Course name, Duration (weeks), Level.
   - Suggested levels: Beginner, Intermediate, Advanced.
   - Validates that code is unique and duration is a positive number.

4. View Courses
   - Displays a table of all stored courses.
   - Shows code, name, duration, and level.

5. Register Student for Course
   - Enter: Student ID, Course code, Registration date (YYYY-MM-DD).
   - Validates that student and course exist, registration is not a duplicate,
     and the date is not in the future.

6. View All Registrations
   - Displays a table of all registrations.
   - Shows registration ID, student details, course details.

7. View Registrations by Student
   - Enter a student ID to see only that student's registrations.
   - Includes course code, course name, and registration date.

8. View Registrations by Course
   - Enter a course code to see all students enrolled in that course.
   - Includes student ID, student name, and registration date.

9. Save Data
   - Saves all current students, courses, and registrations to text files.
   - Files: students.txt, courses.txt, registrations.txt (CSV format).
   - Overwrites any existing files.

10. Load Data
    - Reads the saved text files and restores all data into memory.
    - After loading, displays a detailed summary:
        - List of loaded students
        - List of loaded courses
        - List of loaded registrations
    - If files are missing, the lists remain empty.

11. Exit
    - Exits the program.
    - Data is NOT automatically saved – use option 9 to save first.

--------------------------------------------
TIPS
--------------------------------------------
- The screen clears after every menu choice to keep input clean.
- After each operation, press "Enter" to return to the main menu.
- Always save (option 9) before exiting if you want to keep your data.
- On next run, use Load Data (option 10) to restore your saved records.
- The three .txt files are plain CSV; you can open them with any text editor.

--------------------------------------------
EXAMPLE WORKFLOW
--------------------------------------------
1. Run: dart main.dart
2. Add two students (option 1).
3. Add two courses (option 3).
4. Register students for courses (option 5).
5. View registrations (option 6).
6. Save data (option 9).
7. Exit (option 11).
8. Run the program again.
9. Choose option 10 (Load Data) to restore your previous session.
10. View students/courses to confirm everything loaded.

============================================
