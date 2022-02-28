On this page, you will find all the informations you need to create your own game using our OS. 

# Using the screen
For the screen display, we rewrote some basic functions (primitives can be found in _ILI9341_Driver.h_): 
* **initScreen()** : must be called at the beginning of your program
* **DrawText()** : draws a text with a specific size and color
* **FillRect()** : draws a rectangle and fill it with a color
* **drawPixel()** : draws a pixel with a specific color
* **drawFast[V/H]Line()** : draws a line with a specific color
* **floodScreen()** : floods all the screen with a single color


# Using the buttons
For the game controls, we wrote buttons function (primitives can be found in _os.h_) : 
* **set**[button]**function()** : there is one function for each button. You have to give it a pointer to the function you want to call for this button. **emptyFunc()** can be used to turn off a button.
* **SystemCheckUp()** : must be called whenever you want to perform the pressed buttons actions. We recommand to use it one time per game loop for maximum reactivity.

# Using the synchronisation 
To synchronize your program, we wrote 2 functions (primitives can be found in _os.h_) : 
* **setSync()** : sets the synchronization time (in microseconds). You can go from 1 to 65535.
* **sync()** : will wait that the setted time passed since last synchronization.

# Saving a score (or any int)
To save/load an int in the flash memory, and then be sure that it won't disappear. We added saving/loading feature (primitives can be found in _os.h_) : 
* **saveHighScore()** : saves any int in the memory.
* **getHighScore()** : returns the int saved in memory.
* **updateHighScore()** : compares the saved highscore and the given score. Save the highest.
