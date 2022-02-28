For the display, we are using an ILI9341 LCD touchscreen. We are not using the touchscreen so we have to deal only with the display part. To make it work as we want, we decide to build our own driver.

## Why not using an existing driver?
Indeed, there are many existing drivers for Arduino and STM32 but none of them is using the LL library for STM32. Moreover, we are SIAME students, so that's what we do ;)

# Choosing the libraries we use
We have many libraries available for our screen :
* The [Adafruit TFTLC-Library](https://github.com/adafruit/TFTLCD-Library) is providing few low-level functions (_drawPixel_, _drawHLine_, _drawVLine_...) and can be combined with the [Adafruit GFX-Library](https://github.com/adafruit/Adafruit-GFX-Library) to get more functions wich allow to draw complex shapes (_drawCircle_, _drawTriangle_, _drawBitmap_...).
* We have also some STM32 libraries ([martnak/STM32-ILI9341](https://github.com/martnak/STM32-ILI9341), [RobertoBenjami/stm32_graphics_display_drivers](https://github.com/RobertoBenjami/stm32_graphics_display_drivers), [abhra0897/stm32f1_ili9341_parallel](https://github.com/abhra0897/stm32f1_ili9341_parallel)).

# Writing the driver
In order to write our driver we mainly used the Adafruit TFTLC-Library which is writen in C++ for arduino.
We first translated the "low layer" functions.
 - write8(int value) : write 8 bits on the data pins.
 - delay(int x) : wait x ms.
 - delayMicrosecond(int x) : wait x μs.
 - WRSrobe() : make the WR pin strobe.

Once these "low layer" functions translated we almost just had to copy paste the other functions from the Adafruit TFTLC-Library. 

DrawChar() and DrawText() are the only funtions for which we didn't use the Adafruit libraries but the library from martnak insteed [martnak/STM32-ILI9341](https://github.com/martnak/STM32-ILI9341). We made this choice because we found that martnak's solution was much simpler.


