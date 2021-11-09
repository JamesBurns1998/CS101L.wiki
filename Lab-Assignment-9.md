PROBLEM:
Create a program to ask the user for the file, use a try except so if the read_in_file function throws an error you can loop and ask for a filename again.  It should then output the month that has the highest crime rate.  The offense that occurs the most, and then ask for an offense and output a formatted report of the zip code and howmany times that offense occurs in that zip code. 

SCREENSHOTS:
![Image 1](https://github.com/JamesBurns1998/CS101L/blob/main/Assignment%209/Screenshots/Screenshot%20(144).png)
Image 1: Identifying information, problem, algorithm

![Image 2](https://github.com/JamesBurns1998/CS101L/blob/main/Assignment%209/Screenshots/Screenshot%20(145).png)
Image 2: define function read_in_file with parameter file_name to open a csv file and create and return a list containing each row in the file as an element. Define function create_reported_date_dict with a list as parameter. Creates a dictionary with keys as list element 1 and value as count of each key. Define function create_reported_month_dict with a list as parameter. Creates a dictionary with keys as month (as an integer) and values as number of crimes in that month

![Image 3](https://github.com/JamesBurns1998/CS101L/blob/main/Assignment%209/Screenshots/Screenshot%20(146).png)
Image 3: Define function create_offense_dict with a list as parameter.  Creates dictionary with keys as offense name in list position 7, and values as number of each offense in list. Define function create_offense_by_zip_dict with parameter list.  Creates a nested dictionary with keys as offenses, and values as a dictionary containing zip code as keys and count as value. Define function convert_num_to_month with parameter integer to if num == 1, sets month to string "January", etc for each month. 

![Image 4](https://github.com/JamesBurns1998/CS101L/blob/main/Assignment%209/Screenshots/Screenshot%20(148).png)
Image 4: Define function zip_code_report to take parameter of offense and a list. calls create_offense_by_dict funciton and prints each key and value for input key offense;

![Image 5](https://github.com/JamesBurns1998/CS101L/blob/main/Assignment%209/Screenshots/Screenshot%20(149).png)
Image 5: In Main: Create loop to try calling function read_in_file for input value except for FileNotFoundError. Sets output to variable "crime_list".  Call function create_reported_month_dict for crime_list. Find max value in reported_month_dict and call function convert_num_to_month. Call function create_offense_dict for crime_list. Find max value in create_offense_dict. Call function zip_code_report for input offense and crime_list except for KeyError

![Image 6](https://github.com/JamesBurns1998/CS101L/blob/main/Assignment%209/Screenshots/Screenshot%20(150).png)
![Image 7](https://github.com/JamesBurns1998/CS101L/blob/main/Assignment%209/Screenshots/Screenshot%20(151).png)
Images 6-7: Sample Output

Source Code: [Link](https://github.com/JamesBurns1998/CS101L/blob/main/Assignment%209/Source%20Code/Assignment%209.py)
