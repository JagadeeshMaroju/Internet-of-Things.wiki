*INTRODUCTION:*

In this assignment, we are going to play with the NAO Robot.

*

*Software Installation:*

*  You need to download the choregraphe software related to NAO robot

Download link -  [https://www.robotlab.com/choregraphe-download](https://www.robotlab.com/choregraphe-download)

*

*Tasks:*

*1. Have the NAO to introduce and greet the class *

For this, we need to drag and drop the SAY TEXT icon and configure the message and run the code 

![](https://github.com/akhilkanugolu/IOT/blob/master/ICP13/Screenshots/1.png)

*


*2. Perform the same task through the python script*

For this task we need to add the python blog initially later we need to add these 2 line code in function onInput_onStart()

ttsProxy = ALProxy("ALTextToSpeech")
ttsProxy.say("Greeting message from Python Script") // here we are displaying the message

![](https://github.com/akhilkanugolu/IOT/blob/master/ICP13/Screenshots/2.PNG)

The output of the task

![](https://github.com/akhilkanugolu/IOT/blob/master/ICP13/Screenshots/3.png)


*

**Video Link: [https://umkc.hosted.panopto.com/Panopto/Pages/Viewer.aspx?id=eb1a3b08-ebb7-4004-a363-ac04014e4b17](https://umkc.hosted.panopto.com/Panopto/Pages/Viewer.aspx?id=eb1a3b08-ebb7-4004-a363-ac04014e4b17)**