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
