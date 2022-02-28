On this page, you will find all the informations you need to create your own game using our OS. 

# Using the screen
For the screen display, we rewrote some basic functions (primitives can be found in _ILI9341_Driver.h_): 
* **initScreen()** : must be called at the beginning of your program
* **DrawText()** : draw a text with a specific size and color
* **FillRect()** : draw a rectangle and fill it with a color
* **drawPixel()** : draw a pixel with a specific color
* **drawFast[V/H]Line()** : draw a line with a specific color
* **floodScreen()** : flood all the screen with a single color


# Using the buttons
For the game controls, we wrote buttons function (primitives can be found in _os.h_) : 
* **set**[button]**function()** : there is one function for each button. You have to give it a pointer to the function you want to call for this button. **emptyFunc()** can be used to turn off a button.
* **SystemCheckUp()** : must be called whenever you want to perform the pressed buttons actions. We recommand to use it one time per game loop for maximum reactivity.

# Using the synchronisation 
To synchronize your program, we wrote 2 functions (primitives can be found in _os.h_) : 
* **setSync()** : set the synchronization time (in microseconds). You can go from 1 to 65 535.
* **sync()** : will wait that the setted time passed since last synchronization.
