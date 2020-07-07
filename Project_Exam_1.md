### Use case:
 Adafruit Visualization of the IOT sensors for professional Looks.
The Lab assignment is based on Smart IOT system that will have the capability of designing the Weather station. In order complete this project you will be required to use pulse sensor, Temperature sensor, Light sensor, UV Sensor, Barometer sensor and the dust sensor and MQ135 sensor. Finally, all the sensors data should be visualized in the adafruit dashboard as an alternative visualization for ThingSpeak server.



### Work Distribution:
### Akhil Kanugolu & Vattem Sai Pavan
1. Worked on the integration of the Temperature, barometer meter, MQ135 sensors and plotted graphs and displayed in the adafruit
1. Worked on the wifi module to transfer data to thingspeak
1. Implemented Temperature, barometer meter, MQ135 sensors data in MIT Inventor application
1. Integrated the buzzer for all the sensors
1. Added Bluetooth sensor for implementation of the MIT App Inventor 
### Jagadeesh Maroju & Pavan Yannamaneni        
1. Implemented the Light Sensor and integrated the Dust sensor module and plotted graphs in the thingspeak data.
1. Displayed all the Sensor results on LCD Screen
1. Implemented Light Sensor and Dust sensor in MIT Inventor application
1. Indicating the LED lights toggling for all the sensors
1. Documentation of all the modules

### Components Required:

1. Bread Board
1. Arduino
1. connecting wires
1. LCD
1. Bluetooth Module
1. Temperature sensor
1. Humidity Sensor
1. Dust sensor
1. Barometer sensor
1. Wi-Fi module
1. LEDs
1. Thingspeak Account
1. Adafruit IO account

### Implementation:

1. Write the sketch for every sensor operation and set threshold values.
1. These threshold values is to notify when the sensor shows reading above it by using LED blinking operation.
1. Connect the sensor connections as shown in the below images.
1. Connect Arduino and upload the code to it.
1. Now we can see each sensor giving the reading corresponding to it.
1. The green LED will be lighting when the sensor readings are below threshold values.
1. As soon as the readings cross threshold limit, green LED will be off, and the buzzer will start producing the sound along with the red LED lightning up.
1. Now as we are getting the readings from sensors, its time to send this data and visualize in thingspeak server.
1. We have created a channel in thingspeak and got the required API keys.
1. We have included the thingspeak code in the same code file and sending the sensors data received to thingspeak api.
1. Now we can see the sensor readings being visualized in thingspeak as shown in the below image.
1. From thingspeak, the data will be sending to adafruit using HTTP call.
1. We have created user account in adafruit.
1. We wrote a python script to send the data from thingspeak to adafruit.
1. In adafruit, there are several ways to visualize the data by selecting one and set the different features.
1. All the sensors data has been visualized and shown in adafruit (refer the below images).
1. We have also used MIT to develop an android application which controls all the sensors and notify the sensor data to the user in the application.


### Outputs:
![](https://github.com/JagadeeshMaroju/Internet-of-Things/blob/master/Project_Exam_1/Documentation/WhatsApp%20Image%202020-07-05%20at%209.25.14%20PM%20(1).jpeg)

![](https://github.com/JagadeeshMaroju/Internet-of-Things/blob/master/Project_Exam_1/Documentation/WhatsApp%20Image%202020-07-05%20at%209.25.14%20PM.jpeg)


![](https://github.com/JagadeeshMaroju/Internet-of-Things/blob/master/Project_Exam_1/Documentation/WhatsApp%20Image%202020-07-05%20at%209.25.15%20PM.jpeg)



![](https://github.com/JagadeeshMaroju/Internet-of-Things/blob/master/Project_Exam_1/Documentation/WhatsApp%20Image%202020-07-05%20at%209.25.16%20PM.jpeg)

![](https://github.com/JagadeeshMaroju/Internet-of-Things/blob/master/Project_Exam_1/Documentation/WhatsApp%20Image%202020-07-05%20at%209.25.17%20PM%20(1).jpeg)

![](https://github.com/JagadeeshMaroju/Internet-of-Things/blob/master/Project_Exam_1/Documentation/WhatsApp%20Image%202020-07-05%20at%209.25.18%20PM.jpeg)

![](https://github.com/JagadeeshMaroju/Internet-of-Things/blob/master/Project_Exam_1/Documentation/WhatsApp%20Image%202020-07-05%20at%209.25.18%20PM.jpeg)

![](https://github.com/JagadeeshMaroju/Internet-of-Things/blob/master/Project_Exam_1/Documentation/WhatsApp%20Image%202020-07-05%20at%209.26.36%20PM.jpeg)

![](https://github.com/JagadeeshMaroju/Internet-of-Things/blob/master/Project_Exam_1/Documentation/WhatsApp%20Image%202020-07-05%20at%209.28.05%20PM.jpeg)

![](https://github.com/JagadeeshMaroju/Internet-of-Things/blob/master/Project_Exam_1/Documentation/WhatsApp%20Image%202020-07-05%20at%209.29.41%20PM.jpeg)

![](https://github.com/JagadeeshMaroju/Internet-of-Things/blob/master/Project_Exam_1/Documentation/WhatsApp%20Image%202020-07-05%20at%209.31.56%20PM.jpeg)

![](https://github.com/JagadeeshMaroju/Internet-of-Things/blob/master/Project_Exam_1/Documentation/WhatsApp%20Image%202020-07-05%20at%209.32.13%20PM.jpeg)

![](https://github.com/JagadeeshMaroju/Internet-of-Things/blob/master/Project_Exam_1/Documentation/WhatsApp%20Image%202020-07-05%20at%209.32.37%20PM.jpeg)

![](https://github.com/JagadeeshMaroju/Internet-of-Things/blob/master/Project_Exam_1/Documentation/WhatsApp%20Image%202020-07-05%20at%209.33.06%20PM.jpeg)

![](https://github.com/JagadeeshMaroju/Internet-of-Things/blob/master/Project_Exam_1/Documentation/WhatsApp%20Image%202020-07-05%20at%209.33.21%20PM.jpeg)

![](https://github.com/JagadeeshMaroju/Internet-of-Things/blob/master/Project_Exam_1/Documentation/WhatsApp%20Image%202020-07-05%20at%209.36.08%20PM.jpeg)

![](https://github.com/JagadeeshMaroju/Internet-of-Things/blob/master/Project_Exam_1/Documentation/WhatsApp%20Image%202020-07-05%20at%209.36.32%20PM.jpeg)

![](https://github.com/JagadeeshMaroju/Internet-of-Things/blob/master/Project_Exam_1/Documentation/WhatsApp%20Image%202020-07-05%20at%209.38.20%20PM.jpeg)

![](https://github.com/JagadeeshMaroju/Internet-of-Things/blob/master/Project_Exam_1/Documentation/WhatsApp%20Image%202020-07-05%20at%209.38.43%20PM.jpeg)

![](https://github.com/JagadeeshMaroju/Internet-of-Things/blob/master/Project_Exam_1/Documentation/WhatsApp%20Image%202020-07-05%20at%209.39.03%20PM.jpeg)

![](https://github.com/JagadeeshMaroju/Internet-of-Things/blob/master/Project_Exam_1/Documentation/WhatsApp%20Image%202020-07-05%20at%209.53.16%20PM.jpeg)

![](https://github.com/JagadeeshMaroju/Internet-of-Things/blob/master/Project_Exam_1/Documentation/WhatsApp%20Image%202020-07-05%20at%209.54.04%20PM.jpeg)