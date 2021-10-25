CS101 Lab: Assignment 7:

Problem: his program will ask user for a minimum mpg and a txt file to be read.  The program will loop using try and except until valid file entry is provided. File will be read and an output file will be created containing information for vehicles with mpg >= minimum mpg. 

ALGORITHM:
  1. define function get_minimum_mpg() to optain user input, an integer between 1 and 100, looping until valid entry is given.
  2. define function open_input_file() to obtain input for file name.  Reads file except if FileNotFound Error occurs.
  3. define function open_outpu_file() to obtain input for outfile name.  Writes file except if IO Error.
  4. Call get_minimum_mpg() and set to variable min_mpg
  5. Call open_input_file() and readlines of file
  6. iterate through lines in file, splitting by "\t"
  7.  for each line in file, if combined mpg > min_mpg, Year, make, model, combined mpg are written to output file, except for value error.

Screenshots:
![Image 1](https://github.com/JamesBurns1998/CS101L/blob/main/Assignment%207/Screenshots/Screenshot%20(122).png)
Image 1: Identifying information, problem, algorithm, error handling

![Image 2](https://github.com/JamesBurns1998/CS101L/blob/main/Assignment%207/Screenshots/Screenshot%20(123).png)
Image 2: Define function get_minimum_mpg() to obtain user input, an integer between 1 and 100, looping until valid entry is given. Define function open_input_file() to obtain input for file name.  Reads file except if FileNotFound Error occurs. Define function open_outpu_file() to obtain input for outfile name.  Writes file except if IO Error.

![Image 3](https://github.com/JamesBurns1998/CS101L/blob/main/Assignment%207/Screenshots/Screenshot%20(124).png)
Image 3: Call get_minimum_mpg() and set to variable min_mpg.  Call open_input_file() and readlines of file. Iterate through lines in file, splitting by "\t".  For each line in file, if combined mpg > min_mpg, Year, make, model, combined mpg are written to output file, except for value error.

![Image 4](https://github.com/JamesBurns1998/CS101L/blob/main/Assignment%207/Screenshots/Screenshot%20(120).png)
Image 4: Sample output

![Image 5](https://github.com/JamesBurns1998/CS101L/blob/main/Assignment%207/Screenshots/Screenshot%20(121).png)
Image 5: Sample output file. 

Source Code:
