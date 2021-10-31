PROBLEM: Create a program which allows the user to enter 2 types of grades; Tests and Programs.  Each of our scores is assumed to be out of 100, so we only need the users score.  The tests are 60% of a student’sgrade, while the assignments are 40%. Program will print a menu of options: add test, remove test, clear tests, add assignment, remove assignment, clear assignments, display grades, quit.  Display will show number of each type, minimum and maximum scores, average, standard deviation, and weighted average.
import math module




SCREENSHOTS:
![Image 1](https://github.com/JamesBurns1998/CS101L/blob/main/Assignment%208/Screenshots/Screenshot%20(124)(1).png)
Image 1: Identifying information, problem, algorithm 

![Image 2](https://github.com/JamesBurns1998/CS101L/blob/main/Assignment%208/Screenshots/Screenshot%20(126).png)
Image 2: Define function print_menu() to display 8 options: add test, remove test, clear tests, add assignment, remove assignment, clear assignments, display grades, quit. Define function get_new_score() with argument (prompt) to return a score to add. Try converts argument to float zero or greater except value error. Define function remove_score() with two parameters list1 and prompt to remove a score from list1.  

![Image 4](https://github.com/JamesBurns1998/CS101L/blob/main/Assignment%208/Screenshots/Screenshot%20(130).png)
Image 3: Define function avg() with parameter list1 to compute average of values in list1 and return as a float with 2 decimals. Define function std() with parameter list1 to compute standard deviation. Iterates through list, subtracts each value from average (calling funciton avg()), and computes std, returns as a float with 2 decimals. Define function weighted_average() with parameters list1 and list2. calls function avg() for each list, multiplies list 1 by .6, list 2 by .4. Returns weighted average to two decimals.

![Image 5](https://github.com/JamesBurns1998/CS101L/blob/main/Assignment%208/Screenshots/Screenshot%20(131).png)
Image 4: Define function display_scores() with 2 parameters list1 and list2. Formats results into rows containing score type (Test/Assignment), length of each list, min in each list, max in each list, average of list (calling avg()), std (calling std()), and weighted average (calling weighted_average()).

![Image 3](https://github.com/JamesBurns1998/CS101L/blob/main/Assignment%208/Screenshots/Screenshot%20(129).png)
Image 5: Create empty list "tests" and empty list"assignments". Create while loop to break with "q" or "Q". Call funciton print_menu(). Prompt user for input from menu. Initiate while loop to run until valid input is given for choice. If choice 1: call get_new_score() for user input and append value to tests. If choice 2: call remove_score() for argument tests and user input. If choice 3: clear list tests. If choice 4: call get_new_score() for user input and append value to assignments. If choice 5: call remove_score() for argument assignments and user input. If choice 6: clear list assignments.
If choice d or D: call display() for tests and assignments. If choice q or Q: break. 

SAMPLE OUTPUT:
![Image 7](https://github.com/JamesBurns1998/CS101L/blob/main/Assignment%208/Screenshots/Screenshot%20(133).png)
![Image 8](https://github.com/JamesBurns1998/CS101L/blob/main/Assignment%208/Screenshots/Screenshot%20(134).png)
![Image 9](https://github.com/JamesBurns1998/CS101L/blob/main/Assignment%208/Screenshots/Screenshot%20(135).png)
![Image 10](https://github.com/JamesBurns1998/CS101L/blob/main/Assignment%208/Screenshots/Screenshot%20(136).png)
![Image 11](https://github.com/JamesBurns1998/CS101L/blob/main/Assignment%208/Screenshots/Screenshot%20(137).png)

SOURCE CODE: [Source Code](https://github.com/JamesBurns1998/CS101L/blob/main/Assignment%208/Source%20Code/Assignment%208.py)

