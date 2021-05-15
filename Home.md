## Welcome to the Embedded_System_Project wiki!

For this project, I aimed to interface an Xbox One controller with an Arduino Uno. Ultimately, this was unsuccessful. Instead of using an Xbox controller to send out Bluetooth signals, I created an app instead. This app is compatible with Android and the .apk file can be found in this repo.  
Here is a link to the working project:  
[YouTube Video](https://youtu.be/xyUXhqfZSQ4)
  
### Workflow and Milestones  
To begin this project, I started with the HC-06 Bluetooth module. This is a 4 pin module used with the TX and RX pins on the Uno. It uses serial communications and doesn't require any additional Arduino libraries.  
  
The second step was to find a way to communicate with the Arduino from an external source. An Xbox controller had no intuitive way to connect to the Bluetooth module, so I used my phone. As a proof of concept, I downloaded an app from the Google Play store and used it to toggle an LED I wired up. This was successful, so this is the path I decided to pursue.  
  
I created an app with 4 arrows (one for each cardinal direction) to be used to control a remote controlled car. A button for connecting to Bluetooth was added, as was a button to toggle lights. This was successful, and creation of the Arduino code followed. The code tells the RC car to move in a specific direction while a button is being held. The car can only move in one direction at a time. Any new direction will overwrite an old direction.  
  
Finally a circuit was built to test the code. After some tinkering, it was implemented successfully. This left the task of making the car look more like a car. After moving the circuit to a mobile platform and re-wiring it, it no longer worked. There were issues with inconsistent Bluetooth connectivity. All of the issues went away when I added a decoupling capacitor. This was an extremely important step.  
  
### Screenshot of App
![Screenshot of app interface](https://github.com/corbitjb/Embedded_System_Project/blob/images_for_wiki/app_screenshot.jpg)
  
### Fritzing Diagram
![Fritzing Diagram of Project](https://github.com/corbitjb/Embedded_System_Project/blob/images_for_wiki/ard_bt.jpg)
  
### Parts List  
Arduino Uno  
HC-06 Bluetooth Module  
220 Ohm Resistors  
10 nF Capacitor  
FS90r Continuous Servo Motors  
Portable Power Supply (for truly wireless remote control)  
LEDs (optional)  
That is all it takes to replicate this project!  