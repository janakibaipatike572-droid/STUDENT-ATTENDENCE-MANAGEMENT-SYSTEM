# Python Student Attendance Management System

## Description

A command-line attendance management system built using Python.
It allows users to mark student attendance, view records, and
calculate attendance percentages.

## Features

- Mark students present or absent
- Automatically record the current date
- View attendance records
- Calculate attendance percentages
- Prevent duplicate daily attendance for the same name
- Save data in CSV format
- Interactive menu

## Technologies Used

- Python 3
- CSV module
- datetime module
- pathlib module

## Project Structure

```text
python-attendance-management-system/
├── main.py
├── README.md
└── .gitignore
```

The program creates attendance.csv automatically when
attendance is first recorded.

## Installation

1. Download or clone the repository.
2. Install Python 3.
3. Open the project folder.
4. Run the program.

```bash
python main.py
```

No external libraries are required.

## How to Use

1. Select Mark Attendance.
2. Enter the student name.
3. Enter P for present or A for absent.
4. Select View Attendance to see saved records.
5. Select Attendance Report to view percentages.
6. Select Exit to close the application.

## Example Output

```text
=== Attendance Management System ===
1. Mark Attendance
2. View Attendance
3. Attendance Report
4. Exit
Enter choice: 1
Enter student name: Ravi
Present or Absent (P/A): P
Attendance saved!
```

## Future Improvements

- Add unique student IDs
- Add class and subject fields
- Support attendance corrections
- Export monthly reports
- Add a graphical interface
- Use SQLite for storage

## Author

Your Name
