### Title: 
Affects of temperature on gas concentration in air using Arduino and ThingSpeak

### ### Components:

* Arduino
* Temperature and humidity sensor
* MQ135 Air Quality Sensor
* WiFi module
* Bread board
* Connecting wires

### Procedure:

First we should code the display of LCD and later on connect Temperature & Humidity and MQ135 Gas sensor separately and check their results. After checking the response from sensor,the next part is to connect wifi module to sensor and check the collective response in thingspeak.

After this we have to collect sensor data and check the response in LCD, and should connect this system with wifi module and should check the result in thingspeak, we should give sensor separate field,so we could check the response of each correctly. Below output,connections and thingspeak response of these sensors in following images, 

### Conclusion:
For this entire system, we set different conditions for air quality follows,
Good: 1 - 50 ppm
Moderate: 50 - 100 ppm
Unhealthy to Sensitive Groups: 100 -150 ppm
Unhealthy: 150 above

By this we observed relation between Temperature and Air Quality is that the air quality gets reduces with the rise of high temperature.

### Output:
![](https://github.com/JagadeeshMaroju/Internet-of-Things/blob/master/ICP_3/Documentation/Connection%20Output.jpeg)

![](https://github.com/JagadeeshMaroju/Internet-of-Things/blob/master/ICP_3/Documentation/Thingspeak%20output.PNG)


### Video link:
[https://youtu.be/U6CZ-dGo9-E](https://youtu.be/U6CZ-dGo9-E)