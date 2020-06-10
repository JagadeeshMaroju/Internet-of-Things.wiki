### Introduction:
The first ICP is about traffic signaling system with predefined time gaps.

### Video Link:
(https://drive.google.com/file/d/19NszYpykQFF_U6ibK5jzSEZ-y5dZpPy6/view?usp=sharing)

### Components:

1. 3 different LED’s (Red, Yellow, Green)
1. 3 Resistors of same value (680 ohms)
1. Connecting wires
1. Breadboard (for circuit connection)
1. Arduino UNO Board
1. Connector (to connect from Arduino board to PC)
1. PC installed with Arduino Software

### Circuit Connection:

![](https://github.com/JagadeeshMaroju/Internet-of-Things/blob/master/ICP_1/Documentation/Circuit%20Diagram.PNG)

![](https://github.com/JagadeeshMaroju/Internet-of-Things/blob/master/ICP_1/Documentation/Circuit%20Connection.jpeg)

### Steps in circuit connection:

1. Connect the positive end of Green LED to one end of resistor; the other end of resistor is connected to the 3rd pin of Arduino Board. The negative end of the LED is grounded to -ve end of breadboard with the help of connecting wire.

1. Connect the positive end of Red LED to one end of resistor; the other end of resistor is connected to the 4th pin of Arduino Board. The negative end of the LED is grounded to -ve end of breadboard with the help of connecting wire.

1. Connect the positive end of Yellow LED to one end of resistor; the other end of resistor is connected to the 5th pin of Arduino Board. The negative end of the LED is grounded to -ve end of breadboard with the help of connecting wire.

1. Connect the ground pin of Arduino board to the breadboard ground with the help of connecting wire.

1. Connect the Arduino board to PC with the help of USB connector for program compilation and output display. Even this cable is used as a power source for the Arduino.

1. Program code is written defining the required inputs and outputs in the Arduino software. Run the code to check for the errors. Once compilation is completed, dump the code into Arduino board to check for output.

If we have connected Red LED starts blinking first. After few seconds RED LED turns off and yellow LED blinks. Then after yellow LED turns off and green LED will start blinking. This process continues.

### Output:

![](https://github.com/JagadeeshMaroju/Internet-of-Things/blob/master/ICP_1/Documentation/Output%201.jpeg)

![](https://github.com/JagadeeshMaroju/Internet-of-Things/blob/master/ICP_1/Documentation/Output.jpeg)

![](https://github.com/JagadeeshMaroju/Internet-of-Things/blob/master/ICP_1/Documentation/Output%203.jpeg)