PROBLEM:
Create three functions in Grades.py module to take list of integers as argument and return total, average, and median of list values.  Create a program containing a class to test each function using unittest. 

SCREEN SHOTS:

![Image 1](https://github.com/JamesBurns1998/CS101L/blob/main/Assignment%2013/Screenshots/Screenshot%20(190).png)
Image 1: Identifying information; import unittest, math, Grades.py


![Image 2](https://github.com/JamesBurns1998/CS101L/blob/main/Assignment%2013/Screenshots/Screenshot%20(191).png)
Image 2: create method test_total_returns_total_of list() to test total() funcion. Create method test_test_total_returns_zero() to test total() function when empty list as argument. Create method test_average_one() to test average() returns proper value for list [2,5,9] using self.assertAlmostEqual. Create method test_average_one() to test average() returns proper value for list [2,15,22,9] using self.assertAlmostEqual. Create method test_average_returns_nan() to test average() returns math.nan for empty list. Create method test_median_one() and test_median_two() to test median() returns proper value using self.AssertEqual.  Create method test_median_returns_ValueError() to test median() raises ValueError for empty list. Call unittest.main()

![Image 3](https://github.com/JamesBurns1998/CS101L/blob/main/Assignment%2013/Screenshots/Screenshot%20(192).png)
Image 3: Grades.py module, functions for total, average, and median

SOURCE CODE: 
[Assignment 13 Link](https://github.com/JamesBurns1998/CS101L/blob/main/Assignment%2013/Source%20Code/Assignment%20%2013.py)
[Grades.py Link](https://github.com/JamesBurns1998/CS101L/blob/main/Assignment%2013/Source%20Code/Grades.py)

