We decided to use EXTI to get interrupts when our GPIOs are toggling (=button pressed). This will be simpler for us to be sure that we don't miss an user's action.

## STM32CubeMX configuration

With the STM32CubeMX tool, we can decide whether a GPIO is an input, output, ADC, I2C or SPI line. We can also set our timers and chose between the LL and HAL libraries.  
Once everything has been configured, the tool generate the code we need to start programming (GPIOs and timers initialization functions).

INSERT AN SCREENSHOT 

Here you can see that we set GPIOs B0-7 to EXTI0-7. The tool will generate the stm32f4xx_it.c file in which we can modify the EXTI handlers. In these handlers, we decided to call functions that stand in main.c to make the code easier to understand.

### Problem with EXTI lines
The problem is that EXTI5-9 are on the same line, so we have to find out which GPIO turned the line on in order to find which button has been pressed. We will do that in the EXTI5-9 handler in the stm32f4xx_it.c file created by the STM32CubeMX tool.


