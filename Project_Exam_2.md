### Title:
Connect all the possible sensors discussed in previous lectures with node red  and visualize the data on the dashboard also posting to social net apps.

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

