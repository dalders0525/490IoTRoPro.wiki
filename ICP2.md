**Heartbeat Monitor with Thingspeak**

**Introduction**

This ICP is about networking several pieces of technology together to record, display, transmit, and remotely access the heartbeat of an individual finger sensor.

**Objectives**

By the end of this ICP, we should be able to hold the sensor, have an accurate heart rate be displayed on the LCD, then broadcast that information over WiFi hotspot to ThingSpeak and viewed remotely via ThingViewer.

**Workflow**

We began this project by following the circuit diagrams on the lesson plan. Similarly, we copied the code provided and began running the program as we were told this should, at the very least, display some number or the start up sequence on the LCD. After some troubleshooting, of which I will elaborate in approaches and methods, we competed part one, displaying the heart rate accurately and in real time. 

We moved on to part two, which required us to be able to broadcast the heart rate data to ThingSpeak. This took the rest of our time in class. We ran into multiple issues, which will also be elaborated on in approaches and methods. We finally were able to record, display, transmit, and access the data from the heart rate monitor in real time. We were told that the last two parts, involving buttons and a buzzer, were going to be analyzed for bonus points, so we opted to finish the project here.

**Apoproaches/Methods**

The first objective's dozen attempts were riddled with issues. We had to troubleshoot two different Arduino boards, and three LCD's before we found a pair that worked as intended. This ate up nearly an hour of time and was probably the most frustrating part of the night.

The second objectives troubles came in the form of software issues. Several times we were having issues with transmitting data or connecting with the WiFi hotspot. However, the hotspot issues were quickly resolved by asking another group to allow us to use theirs, and it worked. After another hour of trouble shooting, we learned that a crucial line of code had been commented out, and after adding it to the working code, we were able to execute the project without flaw from there on.

**Circuit Diagrams/Videos**

See Code section.

**Parameters**

Micro Controller: Arduino Uno
WiFi Module: ESP8266
Remote Viewing Software: ThingSpeak/ThingViewer for Android
Remote Viewing Hardware: Samsung Galaxy S9+
Finger Heart Rate Monitor: Standard Arduino Pulse Sensor
Heart Rate Visualization: LCD Screen

**Evaluation, Discussion, Conclusion**

In summary, this project was frustrating. It was a far cry in difficulty from the previous project so maybe an intermediary would be good in the future of this course. However, as far as my take away from the project, it was fun after seeing the finished project. Being able to network several working parts is great knowledge for future use.

Overall, I'm happy we did this project. ThingSpeak is interesting software I may not have found otherwise and I have already thought of other, personal projects I may use it for. I've ordered an Arduino kit for myself that includes these projects components.