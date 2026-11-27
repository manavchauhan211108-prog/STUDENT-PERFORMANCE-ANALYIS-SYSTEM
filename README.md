# Student Performance Analysis System

A command-line Python application for managing student records and analyzing academic performance in Python, Maths and English. It uses SQLite for persistent storage and Matplotlib for grouped bar charts.

## Features

- Add, display, search, update and delete student records.
- Validate marks between 0 and 100 and prevent duplicate roll numbers.
- Calculate total marks, percentages and grades.
- Rank students by total marks in descending order.
- Calculate subject-wise averages using SQL.
- Visualize subject marks with grouped bar charts.

## Technologies

- Python 3: application logic and terminal interface.
- SQLite (`sqlite3`): built-in database module.
- Matplotlib: data visualization.

## Installation and usage

Install Python 3 and run these commands in the project folder:

```bash
python -m pip install -r requirements.txt
python manav_capstone.py
```

On Linux, use `python3` instead of `python` if necessary. A graphical desktop or supported GUI backend is needed to display charts.

## Menu

```text
1. Add Student
2. Display Students
3. Search Student
4. Update Student
5. Delete Student
6. Results and Rankings
7. Subject Average
8. Performance Chart
9. Exit
```

## Example

Enter fictional student details: roll number 101, name Demo Student, Python 90, Maths 80 and English 70. The total is 240/300, percentage is 80%, and grade is A.

## Database and grading

The application automatically creates `students.db` in the working directory. The `students` table stores roll number (primary key), name and marks for the three subjects. Percentage is calculated as total marks divided by 3. Grades are A+ (90 and above), A (80–89.99), B (70–79.99), C (60–69.99), D (40–59.99), and F (below 40).

## Project structure

```text
manav_capstone.py  # Main application
README.md         # Documentation
requirements.txt  # External dependency
.gitignore        # Excludes local files and databases
```

## Limitations and future improvements

This educational project uses a terminal interface and has no login system. Non-numeric input can cause an error. Future improvements could include input exception handling, a graphical interface and export functionality.

## Privacy

Use fictional student records for demonstrations. Do not publish real student names, roll numbers, marks or local database files.
