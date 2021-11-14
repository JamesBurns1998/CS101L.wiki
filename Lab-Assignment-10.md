PROBLEM:
Create a program that asks the user for a text file to read.  Program will read all the words and output a count of the words that are used the most, concerned only with words that have a length greater than 3.  Punctuation will be cleaned from the beginning and ending of words. Program will output the top 10 words that are used most, with the most frequently used words at the top. All words that are 3 characters or less will be excluded. Program will output the number of words that appear only once and output how many unique words there are.

SCREENSHOTS:
![Image 1](https://github.com/JamesBurns1998/CS101L/blob/main/Assignment%2010/Screenshots/Screenshot%20(152).png)
Image 1: Identifying information and Algorithm

![Image 2](https://github.com/JamesBurns1998/CS101L/blob/main/Assignment%2010/Screenshots/Screenshot%20(153).png)
Image 2: Define function open_file() to try opening and returning an input file except for file not found error.  If not found, loops until valid input. Define function clean_words() with parameter list to iterate through strings in a list. If punctuation is present, removes from string. Returns new list. Define funciton word_frequency_dict() with parameter list to return a dictionary with unique words as keys and number of occurances as values. Removes keys length 3 and shorter. Increments each occurence of key and sets as value 

![Image 3](https://github.com/JamesBurns1998/CS101L/blob/main/Assignment%2010/Screenshots/Screenshot%20(157).png)
Image 3: Define function sort_dict() with parameter dictionary to sort keys in dicitonary according to value in reverse. Define function output_top_ten() with parameter dictionary to print first ten keys and values of sorted dictionary. If shorter than 10 keys, prints length of dictionary. Define function output_occurs_once() with parameter dictionary. Iterates through dictionary, increments by one for each key with value 1. Prints count of incremented values.  

![Image 4](https://github.com/JamesBurns1998/CS101L/blob/main/Assignment%2010/Screenshots/Screenshot%20(158).png)
Image 4: Define funciton output_uniques() with parameteter dictionary to print the length of dictionary----In Main: Call funciton open_file(). Read file as a string and set to variable "str_file".  Split string by " ". Iterate through string, removing each occurance of "\n". Call function clean_words() for str_file, set to variable clean_list. call funciton word_frequency_dict() for clean_list, set to variable word_count. Call function output_top_ten() for word_count. Call funciton output_occurs_once() for word_count. Call function output_uniques() for word_count

![Image 5](https://github.com/JamesBurns1998/CS101L/blob/main/Assignment%2010/Screenshots/Screenshot%20(159).png)
Image 5: Sample output

![Image 6](https://github.com/JamesBurns1998/CS101L/blob/main/Assignment%2010/Screenshots/Screenshot%20(160).png)
Image 6: Sample output

Source Code: [Link](https://github.com/JamesBurns1998/CS101L/blob/main/Assignment%2010/Source%20Code/Assignment%2010.py)