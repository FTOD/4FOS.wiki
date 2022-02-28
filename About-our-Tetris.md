# Writing Tetris in C++/C

For the Tetris game, we found an [online tutorial](https://tfeysal.wordpress.com/2011/01/10/programmer-un-tetris-en-c-partie-1/) but it wasn't full. So we followed it and finished it. At this point, the Tetris game was in C++, so we rewrote it in C for an easier integration.  

# Playing Tetris with our OS

We have a function for each direction buttons, A, B (UP to drop the current piece to the bottom, DOWN to move the current piece down, LEFT to move the current piece to left, RIGHT to move the current piece to right, A to rotate the current piece right and B to rotate the current piece left). 
To understand how we know which button has been pressed you can look at the subsection "How it works ?" in [control buttons](https://github.com/FTOD/4FOS/wiki/Control-buttons#how-it-works-).

# Speeding up game and randomizing pieces

To implement the speed of the game we use a timer that will make the current piece down faster each 30 seconds until it reach the limit of maximun speed we chose. And for the random of the new piece we use the function srand() that is called with the counter of a timer as argument (this counter depends on when the player press the button start to play the game wich guarantee a different pattern of piece for each games).

# Saving best score

After each game we compare the score of the game and the best score which is saved in the flash memory of the card, then we save the best into the same space of the flash memory. We used functions that we found usefull to use in the [controllerstech's github](https://github.com/controllerstech/STM32/tree/master/FLASH_PROGRAM/F4%20SERIES).  
For now, our OS can help you to save 1 int in the flash memory. It could be upgraded to save many int (or others types) in the memory.
