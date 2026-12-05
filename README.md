
# Pandas Filtering and Sorting

## Aim
To create a Python program using Pandas to filter and sort student records based on marks and attendance percentage.

## Problem Statement
Write a Python program that reads student records containing name, marks, and attendance percentage and stores them in a Pandas DataFrame.

A student is eligible if:
- Marks are at least 60.
- Attendance is at least 75%.

The program filters eligible students, sorts them by marks in descending order, and sorts names alphabetically when marks are equal.

## Requirements
- Python 3
- Pandas library

## Program File
`q2.py`

## How the Program Works
1. Reads the number of students.
2. Accepts student names, marks, and attendance.
3. Creates a Pandas DataFrame.
4. Filters students who satisfy both eligibility conditions.
5. Sorts eligible students by marks in descending order.
6. Sorts students alphabetically when marks are equal.
7. Displays eligible records and total eligible count.
8. Displays "No Eligible Students" if nobody qualifies.

## Sample Input/Output

### Sample 1: Eligible Students

**Input:**
```text
4
Aman 85 90
Riya 70 80
Karan 55 90
Neha 90 95
```

**Output:**
```text
Name  Marks  Attendance
Neha     90          95
Aman     85          90
Riya     70          80
Total Eligible Students: 3
```

### Sample 2: No Eligible Students

**Input:**
```text
3
Aman 50 90
Riya 80 60
Karan 55 70
```

**Output:**
```text
No Eligible Students
Total Eligible Students: 0
```

### Sample 3: Equal Marks

**Input:**
```text
4
Riya 80 90
Aman 80 85
Neha 90 95
Karan 80 80
```

**Output:**
```text
Name  Marks  Attendance
Neha     90          95
Aman     80          85
Karan    80          80
Riya     80          90
Total Eligible Students: 4
```

## How to Run
Install Pandas:

```bash
pip install pandas
```

Run the program:

```bash
python q2.py
```

## Conclusion
The program successfully uses Pandas DataFrame operations to filter eligible students, sort records, and display the total number of eligible students.
