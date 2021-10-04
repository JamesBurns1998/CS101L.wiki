Problem:
In this program you are going to simulate a slot machine in Pierson Hall.  The slot machine has 3 reels and each reel will have numbers ranging from 1 to 10.  The user can choose how many chips they start out with.  They are allowed to wager between 1 to the amount of bank they currently have on each spin.  If they match 3 numbers, they will win 10 times their wager.  If they match 2 numbers they will win 3 times their wager.

Screenshots:
![Image 1](https://github.com/JamesBurns1998/CS101L/blob/main/Assignment%204/Screenshots/Screenshot%20(91).png)
Image 1: Comments / Identifying information / Algorithm

![Image 2](https://github.com/JamesBurns1998/CS101L/blob/main/Assignment%204/Screenshots/Screenshot%20(97).png)
Image 2: Functions are defined for play_again(), get_wager(), get_slot_results()

![Image 3](https://github.com/JamesBurns1998/CS101L/blob/main/Assignment%204/Screenshots/Screenshot%20(98).png)
Image 3: Functions are defined for get_matches(), get_bank(), get_payout()

![Image 4](https://github.com/JamesBurns1998/CS101L/blob/main/Assignment%204/Screenshots/Screenshot%20(99).png)
Image 4:In main, a while loop is initiated to run as long as user inputs a valid string of Y/y/Yes/YES/yes or N/n/no/NO/No. Initial variables for bank and number of spins are specified. A while loop is initiated to run as long as bank is greater than 0. The above functions are called as specified in the algorithm to obtain results of the game; payout is added to bank; spins becomes spins+1; results are printed. The user must enter yes or no to play again and continue or break the loop.


Source Code:
[Source Code](https://github.com/JamesBurns1998/CS101L/blob/main/Assignment%204/Source%20Code/Lab%20Assignment%20Week%204.py)

