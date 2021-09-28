PROBLEM:
Write a program for a game which will let the user choose a number in their head from 1 to 100.  It will then ask the remainder of this number when divided by 3, 5 and 7.  The program must validate proper input on each.  The remainder when divided by 3 can only be 0, 1 or 2.  The remainders for 5 and 7 are different.  To find what number the user is thinking of, the program will find the number from 1 to 100 that has the same remainder for 3, 5, and 7 and astound the user with the result. The user is then asked if they want to play again.  The player may enter Y or N only.

SCREENSHOTS:

Source Code:
![Source Code 1](https://github.com/JamesBurns1998/CS101L/blob/main/Assignment%203/Screenshot%20(86).png)
![](https://github.com/JamesBurns1998/CS101L/blob/main/Assignment%203/Screenshot%20(87).png)

I used various nested loops in order to create the program.  The outer loop is a while loop which continues only if the player inputs "Y" or "y."  Within this loop, there are three additional while loops, each of which loops until the user has entered a value within the specified range.  Once appropriate remainder values have been input by the user, the user's chosen number is found.  I used a for loop to check for all values in the range 1 to 100 whether each remainder value input by the user matches with the remainder value for each number in the range.  When the correct value has been found, the loop prints the correct value.  

Output:
![](https://github.com/JamesBurns1998/CS101L/blob/main/Assignment%203/Screenshot%20(88).png)
![](https://github.com/JamesBurns1998/CS101L/blob/main/Assignment%203/Screenshot%20(89).png)

These two screenshots show output for the program given various inputs.  It is seen that when values outside of the specified range are given, the nested while loops continue until an appropriate value is input.  The program runs until the user inputs either "N" or "n" when prompted.  