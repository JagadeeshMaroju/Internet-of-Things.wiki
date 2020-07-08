# Team 3

**Video Link-[https://youtu.be/Zd8mtHTogzU](https://youtu.be/Zd8mtHTogzU)**

### Team Members:

* Akhil Kanugolu           - 16297766
* Vattem Sai Pavan         - 16296461
* Jagadeesh Maroju         - 16297112
* Pavan Yannamaneni        - 16301933

### Work Distribution:
### Akhil Kanugolu & Vattem Sai Pavan
1. Worked on the integration of the Temperature, barometer meter, MQ135 sensors and plotted graphs and displayed in the adafruit
2. Worked on the wifi module to transfer data to thingspeak
3. Implemented Temperature, barometer meter, MQ135 sensors data in MIT Inventor application
4. Integrated the buzzer for all the sensors
5. Added Bluetooth sensor for implementation of the MIT App Inventor 
### Jagadeesh Maroju & Pavan Yannamaneni        
1. Implemented the Light Sensor and integrated the Dust sensor module and plotted graphs in the thingspeak data.
2. Displayed all the Sensor results on LCD Screen
3. Implemented Light Sensor and Dust sensor in MIT Inventor application
4. Indicating the LED lights toggling for all the sensors
5. Documentation of all the modules


### Use case:
 Adafruit Visualization of the IoT sensors for professional Looks.
The Lab assignment is based on a Smart IOT system that will have the capability of designing the Weather station. In order to complete this project you will be required to use a pulse sensor, Temperature sensor, Light sensor, UV Sensor, Barometer sensor, and the dust sensor and MQ135 sensor. Finally, all the sensor's data should be visualized in the adafruit dashboard as an alternative visualization for the ThingSpeak server.

### Components Required:

1. Bread Board
2. Arduino
3. connecting wires
4. LCD
5. Bluetooth Module
6. Temperature sensor
7. Humidity Sensor
8. Dust sensor
9. Barometer sensor
10. Wi-Fi module
11. LEDs
12. Thingspeak Account
13. Adafruit IO account

### Implementation:

1. Write the sketch for every sensor operation and set threshold values.
2. These threshold values are to notify when the sensor shows reading above it by using an LED blinking operation.
3. Connect the sensor connections as shown in the below images.
4. Connect Arduino and upload the code to it.
5. Now we can see each sensor giving the reading corresponding to it.
6. The green LED will be lighting when the sensor readings are below threshold values.
7. As soon as the readings cross the threshold limit, the green LED will be off, and the buzzer will start producing the sound along with the red LED lights up.
8. Now as we are getting the readings from sensors, its time to send this data and visualize in thingspeak server.
9. We have created a channel in thingspeak and got the required API keys.
10. We have included the thingspeak code in the same code file and sending the sensors data received to thingspeak API.
11. Now we can see the sensor readings being visualized in thingspeak as shown in the below image.
12. From thingspeak, the data will be sending to adafruit using an HTTP call.
13. We have created a user account in adafruit.
14. We wrote a python script to send the data from thingspeak to adafruit.
15. In adafruit, there are several ways to visualize the data by selecting one and set different features.
16. All the sensors' data has been visualized and shown in adafruit (refer to the below images).
17. We have also used MIT to develop an android application that controls all the sensors and notify the sensor data to the user in the application.



### MIT App Inventor
This is used to make the companion app for the project. With the app inventor, we can make utilization of various data provided by the sensor and display it on our app on the smartphone.

### Adafruit Dashboard
The Adafruit Dashboard allows you to visualize data that we received data from Thingspeak

### Outputs:

![](https://github.com/vattemsaipavan/IOT/blob/master/Exam1/Documentation/1.jpg)
![](https://github.com/vattemsaipavan/IOT/blob/master/Exam1/Documentation/2.jpg)
![](https://github.com/vattemsaipavan/IOT/blob/master/Exam1/Documentation/3.jpg)
![](https://github.com/vattemsaipavan/IOT/blob/master/Exam1/Documentation/4.jpg)
![](https://github.com/vattemsaipavan/IOT/blob/master/Exam1/Documentation/5.jpg)
![](https://github.com/vattemsaipavan/IOT/blob/master/Exam1/Documentation/6.jpg)
![](https://github.com/vattemsaipavan/IOT/blob/master/Exam1/Documentation/7.jpg)
![](https://github.com/vattemsaipavan/IOT/blob/master/Exam1/Documentation/8.jpg)
![](https://github.com/vattemsaipavan/IOT/blob/master/Exam1/Documentation/9.jpg)
![](https://github.com/vattemsaipavan/IOT/blob/master/Exam1/Documentation/10.jpg)
![](https://github.com/vattemsaipavan/IOT/blob/master/Exam1/Documentation/11.jpg)
![](https://github.com/vattemsaipavan/IOT/blob/master/Exam1/Documentation/12.jpg)
![](https://github.com/vattemsaipavan/IOT/blob/master/Exam1/Documentation/13.jpg)
![](https://github.com/vattemsaipavan/IOT/blob/master/Exam1/Documentation/14.jpeg)
![](https://github.com/vattemsaipavan/IOT/blob/master/Exam1/Documentation/15.jpeg)
![](https://github.com/vattemsaipavan/IOT/blob/master/Exam1/Documentation/16.jpeg)
![](https://github.com/vattemsaipavan/IOT/blob/master/Exam1/Documentation/17.jpeg)
![](https://github.com/vattemsaipavan/IOT/blob/master/Exam1/Documentation/18.jpeg)