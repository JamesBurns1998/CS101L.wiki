Problem:
This program must encode and decode an input string according to the Caesar Cipher.  It should ask the user to enter 1,2, or Q to encode, decode, or quit.  The user will enter a string and a number to shift by. The program must print the encoded/decoded text.

Screenshots:
![Image 1](https://github.com/JamesBurns1998/CS101L/blob/main/Assignment%206/Screenshots/Screenshot%20(110).png)
Image 1: Comments and identifying information.
![Image 2](https://github.com/JamesBurns1998/CS101L/blob/main/Assignment%206/Screenshots/Screenshot%20(111).png)
Image 2: Define function Print_Menu() - does not interact with user, prints options (1) Encode, (2) Decode, (Q) Quit.  Defines function Get_Input() - prompts user to input a choice (1,2,Q), verifies input is valid, returns choice.  Defines function Encode() - iterates through user string; converts character to ascii value, adds shift value, corrects for end of alphabet if value > 90, converts to character. Returns new string.
![Image 3](https://github.com/JamesBurns1998/CS101L/blob/main/Assignment%206/Screenshots/Screenshot%20(112).png)
Image 3: Defines function Decode() - iterates through user string; converts character to ascii value, adds shift value, corrects for beginning of alphabet if value <65, converts to character, returns new string.
![Image 4](https://github.com/JamesBurns1998/CS101L/blob/main/Assignment%206/Screenshots/Screenshot%20(113).png)
Image 4: Main code: Initiates while loop to run while Again = True. Calls function Print_Menu(). Calls function Get_Input(). If input '1', prompts user for input string, shift value, calls Encode() function. If input '2', prompts user for input string, converts to uppercase, calls function Decode().  If input 'q' or 'Q', breaks loop, Again = False.  
![Image 5](https://github.com/JamesBurns1998/CS101L/blob/main/Assignment%206/Screenshots/Screenshot%20(114).png)
Image 5: Sample output.  Displays menu, asks for user input of choice 1, 2, Q. Prompts user for text and shift value. Returns encoded/decoded string. Loops until q is entered. 

Source Code:
[https://github.com/JamesBurns1998/CS101L/blob/main/Assignment%206/Source%20Code/Assignment%206.py](Source Code)
