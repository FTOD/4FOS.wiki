For the display, we are using an ILI9341 LCD touchscreen. We are not using the touchscreen so we have to deal only with the display part. To make it work as we want, we decide to build our own driver.

##  Why not using an existing driver?
Indeed, there are many existing drivers for Arduino and STM32 but none of them is using the LL library for STM32. Moreover, we are SIAME students, so that's what we do ;)

# Choosing the libraries we use
We have many libraries available for our screen :
* The [Adafruit TFTLC-Library](https://github.com/adafruit/TFTLCD-Library) is providing few low-level functions (_drawPixel_, _drawHLine_, _drawVLine_...) and can be combined with the [Adafruit GFX-Library](https://github.com/adafruit/Adafruit-GFX-Library) to get more functions wich allow to draw complex shapes (_drawCircle_, _drawTriangle_, _drawBitmap_...).  

# Problems encountered