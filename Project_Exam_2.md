### Team Memebers:

* Akhil Kanugolu - 16297766
* Vattem Sai Pavan - 16296461
* Jagadeesh Maroju - 16297112
* Pavan Yannamaneni - 16301933


### Title:
Connect all the possible sensors discussed in previous lectures with node red  and visualize the data on the dashboard also posting to social net apps.

### Work distribution:

### Akhil Kanugolu & Vattem Sai Pavan:
1. Worked on the Raspberry integration of the Temperature and humidity sensor (DHT), barometer meter(BMP280)
1. Worked on the displaying the outputs using node-red dashboard
1. Triggered the data on the social platforms like Twitter
1. Sending an email notification when the sensors are triggered
1. Implemented the node-red visualization

### Jagadeesh Maroju & Pavan Yannamaneni:
1. Worked on the Aurdino integration of the light,Dust and Gas
1. Worked on the displaying the outputs using node-red dashboard
1. Triggered the data on the social platforms like Twitter
1. Sending an email notification when the sensors are triggered
1. Implemented the node-red visualization

### Components Used:
1. MQ 135 sensor
1. Temperature sensor
1. Dust sensor
1. Barometer
1. Light sensor
1. Arduino
1. Raspberry Pi
1. Bread board
1. Connecting wires
1. Twitter account
1. Gmail account
1. Node red

### Procedure:
1. We have integrated dust sensor, light sensor and MQ135 with Arduino
1. Integrated barometer and temperature sensor with Raspberry Pi.
1. Installed required node modules in Raspberry Pi and gave time stamp to start the sensors.
1. Connected Raspberry Pi with its IP address.
1. Now downloaded standard firmata and provided the code for sensing the values from sensors.
1. Used COM3 arduino port, customized data and converted that data into ASCII string.
1. Now split the function into 3 output values for gas, dust and light sensors respectively.
1. Visualized sensor data in node red, the node red ip address will give us the visualizations in web browser.
1. Integrated twitter using its API keys, and posting the sensor data to twitter for every 30 seconds.
1. Integrated Gmail account to Arduino, which will send email updates to the gmail with sensors data for every 30 seconds.

### Video link:
[https://youtu.be/5bSAbwt9xsc](https://youtu.be/5bSAbwt9xsc)

### Outputs:
![](https://github.com/JagadeeshMaroju/Internet-of-Things/blob/master/Project_Exam_2/Documentation/Screenshot%20(85).png)

![](https://github.com/JagadeeshMaroju/Internet-of-Things/blob/master/Project_Exam_2/Documentation/Screenshot%20(84).png)

![](https://github.com/JagadeeshMaroju/Internet-of-Things/blob/master/Project_Exam_2/Documentation/Screenshot%20(83).png)

![](https://github.com/JagadeeshMaroju/Internet-of-Things/blob/master/Project_Exam_2/Documentation/Screenshot%20(82).png)

![](https://github.com/JagadeeshMaroju/Internet-of-Things/blob/master/Project_Exam_2/Documentation/Screenshot%20(81).png)

![](https://github.com/JagadeeshMaroju/Internet-of-Things/blob/master/Project_Exam_2/Documentation/Screenshot%20(80).png)

![](https://github.com/JagadeeshMaroju/Internet-of-Things/blob/master/Project_Exam_2/Documentation/Screenshot%20(79).png)

![](https://github.com/JagadeeshMaroju/Internet-of-Things/blob/master/Project_Exam_2/Documentation/Screenshot%20(78).png)

![](https://github.com/JagadeeshMaroju/Internet-of-Things/blob/master/Project_Exam_2/Documentation/Screenshot%20(77).png)

![](https://github.com/JagadeeshMaroju/Internet-of-Things/blob/master/Project_Exam_2/Documentation/Screenshot%20(76).png)

![](https://github.com/JagadeeshMaroju/Internet-of-Things/blob/master/Project_Exam_2/Documentation/Screenshot%20(75).png)

![](https://github.com/JagadeeshMaroju/Internet-of-Things/blob/master/Project_Exam_2/Documentation/Screenshot%20(74).png)

![](https://github.com/JagadeeshMaroju/Internet-of-Things/blob/master/Project_Exam_2/Documentation/Screenshot%20(71).png)

![](https://github.com/JagadeeshMaroju/Internet-of-Things/blob/master/Project_Exam_2/Documentation/Screenshot%20(70).png)

![](https://github.com/JagadeeshMaroju/Internet-of-Things/blob/master/Project_Exam_2/Documentation/Screenshot%20(69).png)

