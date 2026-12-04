Student Ranking System

A menu-driven Java console application that stores student marks, ranks students by performance, searches records by roll number or name, and shows the topper. Data is saved to students.txt so records persist between runs.

Project number: PS No. 32
Course: Data Structures and Algorithms
Roll number: RU-25-10175
Prepared by: [Your Name]

Features
Add student: enter a name and marks (0 to 100). Each student gets a unique roll number, starting at R101.
Display rank list: shows all students sorted by marks, highest first. Equal marks share a rank.
Search: find a student by exact roll number (for example, R101) or by a partial, case-insensitive name.
Show topper: displays the student or students with rank 1.
Save and load: records are loaded from students.txt at startup and saved when you exit.
Concepts Used
Array of objects: Student[] with a count of stored records.
Sorting: insertion sort on a copy of the array, so the original entry order is kept.
Searching: linear search for roll numbers and names.
Methods: each feature is implemented in its own method.
File handling: BufferedReader and BufferedWriter for students.txt.
