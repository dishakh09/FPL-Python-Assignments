
# FPL Python Assignments

## FPL19: NumPy Array Analyzer

### Program
See `FPL19.py`.

### Sample Test Case 1
Input:
5
10 20 30 40 50

Output:
Maximum: 50
Minimum: 10
Mean: 30.00
Elements at odd indices: [20 40]
Array after adding 5: [15 25 35 45 55]

### Sample Test Case 2
Input:
6
-10 0 5 -5 10 20

Output:
Maximum: 20
Minimum: -10
Mean: 3.33
Elements at odd indices: [ 0 -5 20]
Array after adding 5: [-5  5 10  0 15 25]

### Sample Test Case 3
Input:
4
2 4 6 8

Output:
Maximum: 8
Minimum: 2
Mean: 5.00
Elements at odd indices: [4 8]
Array after adding 5: [ 7  9 11 13]


---

## FPL20: Pandas Filtering and Sorting

### Program
See `FPL20.py`.

### Sample Test Case 1: Eligible Students

**Input:**
```text
4
Disha 85 90
Aman 55 80
Riya 75 80
Karan 90 70
```

**Output:**
```text
 Name  Marks  Attendance
Disha     85        90.0
 Riya     75        80.0
Total Eligible Students: 2
```

### Sample Test Case 2: No Eligible Students

**Input:**
```text
3
Aman 50 80
Riya 85 60
Karan 40 50
```

**Output:**
```text
No Eligible Students
Total Eligible Students: 0
```

### Sample Test Case 3: Tied Marks

**Input:**
```text
4
Riya 80 90
Aman 80 85
Disha 95 80
Karan 80 95
```

**Output:**
```text
 Name  Marks  Attendance
Disha     95        80.0
 Aman     80        85.0
Karan     80        95.0
 Riya     80        90.0
Total Eligible Students: 4
```


