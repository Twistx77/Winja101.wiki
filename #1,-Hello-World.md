# Winja Lab Guide #1, Hello World!

In this first exercise, we will be implementing the most famous beginner program, the Hello World, using in the **Winja 101** which will basically blink a LED at a desired rate. This will allow you to get comfortable with the programming environment and the basics of the board.

# Objectives

1. Learn the basic structure of an Arduino Sketch.
2. Learn to control basic IO pins.
3. Learn the basics about LEDs. 
4. Using delays.
5. Program the board using the USB port.

# Hardware Introduction
The hardware used for this exercise is really simple since it only consists on three components, the LED (D3), the resistor (R17) and the ESP32 which will only be using a general purpose pin (IO17, Pin 28). In the schematic we can see that the ESP32 pin and the LED are connected using a label designed "LED" which basically connects both nodes electrically and it is used to reduce the number of lines in the schematic making in it easily readable. 

![](https://github.com/Twistx77/Winja101/blob/master/docs/_static/lab-guides/Schematic_LED.png)      ![](https://github.com/Twistx77/Winja101/blob/master/docs/_static/lab-guides/Schematic_LED_ESP32.png)


As shown in the picture above the LED has one lead connected in series to a the resistor which connects it to the supply power (3.3V). The second lead of the LED is connected to the IO17 of the ESP32. This way, the LED will turn on when the current flows through it which only happens when the IO17 pin is at a low voltage (~ 0V), a digital _LOW_. On the contrary, when the IO17 pin is set to _HIGH_, which in this case corresponds to a voltage close to the supply power (~ 3.3V), the LED will not light up since there is no potential difference between both sides of the LED.


![](https://github.com/Twistx77/Winja101/blob/master/docs/_static/lab-guides/PCB_LED_sketch.png)


