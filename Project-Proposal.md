This is the  proposal for the final ECE 387 project.  
  
The initial goal of this project is to get an Xbox one controller to connect to the Arduino using Bluetooth and an HC-05 or HC-06 Bluetooth receiver. The controller would be used to send signals to the Arduino, which, in turn, would drive some sort of system such as an RC car. This, however, may not be easily achieved. Xbox uses a proprietary method of frequency hopping to communicate on the 2.4 GHz spectrum, and their methodology is not well-known. The complexity from this project would stem from the communications between the controller and the Arduino. There is little complexity in interfacing with continuous servo motors or any other simple RC car components, but there is some complexity in the processing.  
There is not a lot out there on this topic, but here is a Youtube video of someone who has done it:  
[https://www.youtube.com/watch?v=l7_aBSEitVA](https://www.youtube.com/watch?v=l7_aBSEitVA)
  
**This project would require the following parts:**  
* Arduino Uno x1  
* HC-05 or HC-06 Bluetooth receiver x1  
* Continuous servo motor and wheel x2  
* Xbox one controller x1
* Other basic electronic parts as needed (capacitors, resistors, wires, LEDs, etc.)  
* Parts for car chassis (most likely cardboard and glue)  
  
Because it is not intuitive on how to connect an Xbox controller to the HC-06 Bluetooth module, I am replacing the Xbox controller's function with a custom Android app. The apk file for the app will be uploaded to the repo.    
