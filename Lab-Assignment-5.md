Problem:
Create a program to verify library card numbers according to the new numbering system.  The card number’s first 5characters are A-Z, which will normally be the first five characters of the student’s name.  The next character at index 5is a string value either 1, 2, or 3 which represents the different schools; SCE, School of Law, or College of arts and Sciences.  The character at index 6is either 1, 2, 3, or 4.  These are the grade levels; Freshman, Sophomore, Junior, and Senior. The next 2 characters are 0-9, and the last character at index 9 is the check digit to verify the previous values.  The last character is also 0-9.

Screenshots:
![Image 1](https://github.com/JamesBurns1998/CS101L/blob/main/Assignment%205/Screenshots/Screenshot%20(100).png)
Image 1: Identifying information and Algorithm
![Image 2](https://github.com/JamesBurns1998/CS101L/blob/main/Assignment%205/Screenshots/Screenshot%20(101).png)
![Image 3](https://github.com/JamesBurns1998/CS101L/blob/main/Assignment%205/Screenshots/Screenshot%20(102).png)
![Image 4](https://github.com/JamesBurns1998/CS101L/blob/main/Assignment%205/Screenshots/Screenshot%20(103).png)
Images 2-4: Define functions get_school(), get_grade(), get_check_digit(), verify_check_digit(), character_value()
![Image 5](https://github.com/JamesBurns1998/CS101L/blob/main/Assignment%205/Screenshots/Screenshot%20(104).png)
Image 5: Initiate while loop to run while user input is not ENTER. Obtain user input, a string set to variable card_num.  Call function verify_check_digit() to verify that the string input is valid for all conditions. If valid, prints valid library card, and calls function specifying student's grade and school. If invalid, prints invalid library card and prints the error. 

Source Code: https://github.com/JamesBurns1998/CS101L/blob/main/Assignment%205/Source%20Code/Lab%20Assignment%20Week%206.py
