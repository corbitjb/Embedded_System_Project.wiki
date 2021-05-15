This explains the complexity of this project.  
  
Overall, this project was fairly simple to create. It would have been much more difficult to code it directly in C to the ATMEGA chip. The servo motors use PWM to control their direction and speed. Writing PWM from scratch would be difficult.  
Bluetooth, however, is simply a serial communication method. This makes it arguably more simple than SPI or I2C. The Bluetooth was also easy to implement because it comes with a lot of hardware that eliminated the need for a lot of software controls.  
The complexity of this project comes from the use of Bluetooth (I have never used it before) and from the creation of an app to control my system.  
It is worth mentioning that there is some constrain on the system in terms of current draw. That is one reason I decided not to add additional LEDs to my final project, even though it is fully coded in both the Arduino code and the app.