### Use case:
 Adafruit Visualization of the IOT sensors for professional Looks.
The Lab assignment is based on Smart IOT system that will have the capability of designing the Weather station. In order complete this project you will be required to use pulse sensor, Temperature sensor, Light sensor, UV Sensor, Barometer sensor and the dust sensor and MQ135 sensor. Finally, all the sensors data should be visualized in the adafruit dashboard as an alternative visualization for ThingSpeak server.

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


