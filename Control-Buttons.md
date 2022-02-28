We decided to use EXTI to get interrupts when our GPIOs are toggling (=button pressed). This will be simpler for us to be sure that we don't miss an user's action.

# STM32CubeMX configuration

With the STM32CubeMX tool, we can decide whether a GPIO is an input, output, ADC, I2C or SPI line. We can also set our timers and chose between the LL and HAL libraries.  
Once everything has been configured, the tool generate the code we need to start programming (GPIOs and timers initialization functions).

INSERT AN SCREENSHOT 

Here you can see that we set GPIOs B0-7 to EXTI0-7. The tool will generate the stm32f4xx_it.c file in which we can modify the EXTI handlers. In these handlers, we decided to call functions that stand in main.c to make the code easier to understand.

## Problem with EXTI lines
The problem is that EXTI5-9 are on the same line, so we have to find out which GPIO turned the line on in order to find which button has been pressed. We will do that in the EXTI5-9 handler function that we wrote in the main.c file.

## Button rebounce and double interrupts
We encounter issues using the button. Sometimes, when we push the button, it looks like we pressed it multiple times. This happens because of the button rebounce which is a well known hardware problem. It can be solved using a timer and waiting few milliseconds between 2 presses.  
Then we have an other issue. When we press the button, it rises 2 interrupts and calls the handler 2 times. This happens because an EXTI rises an exception on rising edge AND on a falling edge. To solve that, we can set a boolean to use the handler only 1 on 2 times. 

## Real-time concerns
We realized that calling the game function in the interruption handler would create really big time variation for a loop.  
So we decided to use state variables.
### How it works ? 
When a interruption is raised, we will only memorise which button has been pressed in a state. Of course, we disable the interruption until we handle the state (that avoids double interruptions too). Then, in our main loop, we call a function that will look at the states and act in consequences.



