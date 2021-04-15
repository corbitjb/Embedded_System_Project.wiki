This is the initial proposal for the final ECE 387 project.  
  
The initial goal of this project is to get an Xbox one controller to connect to the Arduino using Bluetooth and an HC-05 or HC-06 Bluetooth receiver. The controller would be used to send signals to the Arduino, which, in turn, would drive some sort of system such as an RC car. This, however, may not be easily achieved. Xbox uses a proprietary method of frequency hopping to communicate on the 2.4 GHz spectrum, and their methodology is not well-known. The complexity from this project would stem from the communications between the controller and the Arduino. There is little complexity in interfacing with continuous servo motors or any other simple RC car components, but there is some complexity in the processing.  
There is not a lot out there on this topic, but here is a Youtube video of someone who has done it:  
[https://www.youtube.com/watch?v=l7_aBSEitVA](https://www.youtube.com/watch?v=l7_aBSEitVA)
  
**This project would require the following parts:**  
* Arduino Uno x1  
* HC-05 or HC-06 Bluetooth receiver x1  
* Continuous servo motor and wheel x2  
* Xbox one controller x1
* Other basic electronic parts as needed (capacitors, resistors, wires, LEDs, etc.)  
* Parts for car chassis  
  
Because this project could prove to be too difficult, I have some other ideas I could pursue.  
  
One idea is reading from an SD card. This uses SPI protocol and would require an SD breakout board or a logic-level converter. This kind of project could involve reading a list of colors and changing a multicolor LED accordingly. An additional part of this project could include an LCD to act as a menu for reading the file. This would add additional complexity, as it would require I2C protocol. I2C would be needed to drive the LCD so as to not interfere in the SPI communication between the Arduino and the SD card.  
  
**This project would require the following parts:**  
* Arduino Uno x1  
* LCD display x1  
* I2C driver x1  
* SD card x1  
* SD card driver x1 (not completely necessary, but would make things much easier)  
* Multicolor LED x1  
* Other electronic components (buttons, resistors, wires, etc.)