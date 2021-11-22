Assignment 11:
James Burns

PROBLEM: create a clock class that can keep track of hours, minutes and seconds. Contains attributes for hours, minutes, seconds, and clocktype.  Formats time as a string using either 24-hour clock or 12-hour clock. Program takes input for hour, minute, second and outputs time of day, incrementing time at each second and printing current time continuously.

SCREENSHOTS:
Image 1: Identifying info

Image 2: Create Clock class, initiating "__init__()" method containing parameters hours, minutes, seconds, and clocktype(default 0) Create clock method __str__() to print formatted time. Create clock method "tick()" to increment seconds by 1. If seconds is 60, changes seconds to 0, increments minutes by 1. If minutes = 60, changes minutes to 0, increments hours by 1/

Image 3:In Main: import time module. Obtain input for hours, minutes, seconds. Set to respective variables. create an instance of Clock called time_of_day with arguments hour, minute, second. Initiate while loop to print time_of_day then sleep one second 

Image 4: Sample output, 24 hour clock type

Image 5: Sample output, 12 hour clock type