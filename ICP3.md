**Weather Station with Thingspeak**

**Introduction**

This ICP is about networking several pieces of technology together to record, display, transmit, and remotely access the heartbeat of a series of weather based modules such as barometer, UV sensor, thermometer, light sensor, and humidity sensor.

**Objectives**

The final deliverable project will incorporate all six sensors in the same circuit, in addition to a WiFi module and LCD. We should, in real time, be able to see the temperature, humidity, altitude, air pressure, light intensity, UV radiation and dust amount in the room. 

*Note: the UV sensor should always read at or around 0 due to the minimal amount of UV radiation found inside.

**Workflow**

In the order listed above, we began this project by hooking up sensors to the skeleton of last week’s project. We decided to do this as the project from last week already had the WiFi module and LCD set up and code written. 

In part one, we hooked up the temperature and humidity sensor. The DHT22 sensor was a simple set up of three wires. Our group decided after last week’s troubleshooting issues with the LCDs that we would rely on the Serial Monitor that the Arduino IDE supplies for a more reliable idea of the sensor status. After finding a broken bus on our board, our second attempt succeeded and we moved on to the second part.

Starting part two, we began hooking up the barometric pressure and altitude sensor (henceforth referred to as BMP). This, too, was a simple set up of three wires. Knowing that the board had limited space, we opted to use a common bus for ground and power to save space. We forgot to close the serial monitor before uploading the new code so it shot an error. However, this was remedied and upon the second attempt, the sensor was working.

Next, for part three, we hooked up the dust sensor. No trouble shooting required here. All libraries worked, code was integrated flawlessly, and the dust sensor began transmitting accurately. It should be noted that we are not transmitting to Thingspeak yet, as we want to limit the number of troubleshooting opportunities to a minimum.

Moving on to the light sensor for part four, this required a new library. As the last part, integration was simple and our first attempt was a success. 

Part five was composed of attaching the UV sensor. This sensor used analog pins so there wasn’t much of a struggle finding available ports on the board. We hooked up three wires: VCC, GND, and DATAPIN; then opened up the serial monitor to see that the sensor was working successfully

Finally, with all sensors working as expected, we began our work in hooking up the LCD and integrating the code for ThingSpeak. We ran into a small issue of not having enough serial communication pins on the arduino, as we needed two sets of serial pins. We switched the barometer to a digital pin to see if that would work. When it did not, we realized a key detail we had overlooked previously. Our solution was to jumper the serial input and output pins to the breadboard and then hook up the barometer to the input and the LCD to the output. This is because each item, respectively, only needs one kind of serial port and so we economized the ports we had effectively.

After that, we wrote a short code to update the information after each loop iteration to the ThingSpeak servers, and they accurately showed up in turn on the ThingViewer app on my phone. 

**Approaches/Methods**


This week’s ICP was, in my opinion, significantly easier than last week. There’s little to elaborate on for differing approaches or methods as most of this project went off without a hitch. 

**Circuit Diagrams/Videos**

See Code section.

**Parameters**

Micro Controller: Arduino Uno 
WiFi Module: ESP8266 
Remote Viewing Software: ThingSpeak/ThingViewer for Android 
Remote Viewing Hardware: Samsung Galaxy S9+ 
Visualization: LCD Screen
Temperature/Humidity Sensor: DHT22
Barometric Sensor (Altitude/Air Pressure) 
Light Sensor (Intensity)
Dust Sensor (Concentration)
UV Sensor (V<50v = 0UV)

**Evaluation, Discussion, Conclusion**

In summary, this project is a good look at real-time networking of multiple components together like a great many professional engineers do. Learning these skills now, and becoming familiar with how to troubleshoot the errors and mistakes is a key part of our education and this was a valuable lesson. As a bonus, it was fun to show off what we did to others afterwards.


