For the display, we are using an ILI9341 LCD touchscreen. We are not using the touchscreen so we have to deal only with the display part. To make it work as we want, we decide to build our own driver.

## Why not using an existing driver?
Indeed, there are many existing drivers for Arduino and STM32 but none of them is using the LL library for STM32. Moreover, we are SIAME students, so that's what we do ;)

# Choosing the libraries we use
We have many libraries available for our screen :
* The [Adafruit TFTLC-Library](https://github.com/adafruit/TFTLCD-Library) is providing few low-level functions (_drawPixel_, _drawHLine_, _drawVLine_...) and can be combined with the [Adafruit GFX-Library](https://github.com/adafruit/Adafruit-GFX-Library) to get more functions wich allow to draw complex shapes (_drawCircle_, _drawTriangle_, _drawBitmap_...).
* We have also some STM32 libraries ([martnak/STM32-ILI9341](https://github.com/martnak/STM32-ILI9341), [RobertoBenjami/stm32_graphics_display_drivers](https://github.com/RobertoBenjami/stm32_graphics_display_drivers), [abhra0897/stm32f1_ili9341_parallel](https://github.com/abhra0897/stm32f1_ili9341_parallel)).

We mainly use the Adafruit TFTLC-Library.

# What have we done ?
We took the Adafruit TFTLC-Library and rewrote all the necessary functions for our project using the LL library. These functions are used to communicate with the screen and do some basic displays (fillScreen, fillRect, drawVLine...).
Now we are testing them but it's not easy knowing that the debug with ST-link is not working. We are using LEDs to see if it works as it should. 