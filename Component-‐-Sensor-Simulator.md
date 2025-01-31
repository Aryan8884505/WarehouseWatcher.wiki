## Sensor Simulator

[Library](https://github.com/eclipse-paho/paho.mqtt.python)

Description
The (Python) application publishes sensor data to the HiveMQ broker.


Pseudo (major function)
* Topic
> * Waterloo/Warehouse/Thermostat1/temperature
> * Waterloo/Warehouse/Thermostat2/temperature
> * Waterloo/Warehouse/Thermostat3/temperature
* 3 temperature sensors (Room temp, Refrigerator , Freezer)
* Thermostat temp data within normal range (i.e. no outage of freezer or refrigerator) is published to the topic every 3 seconds.

The json format for all the sensor are taken from the -https://support.monnit.com/article/211-rest-api-data-examples
### States in a sensor
* There are 4 states in a sensor
> * 0 = OK
> * 1 = Warning
> * 2 = Critical
> * 3 = Unknown.
> * https://docs.librenms.org/Developing/Sensor-State-Support/#key-concepts

### Thermostat Sensor

* Topic and Payload Best Practice
> * [MQTT design best practices](https://docs.aws.amazon.com/whitepapers/latest/designing-mqtt-topics-aws-iot-core/mqtt-design-best-practices.html)
> * [MQTT Topic and Payload Design](http://www.steves-internet-guide.com/mqtt-topic-payload-design-notes/)
> * [Sensor Value from MQTT message](https://stackoverflow.com/questions/72032484/get-sensor-value-from-complicated-mqtt-message-nested-object-queries)


### Air Quality Sensor
* Most of the Air Quality Sensor provide PM1 , PM2.5, AND PM 10 as output.
* PM1- are extremely small particles with a diameter of fewer than 1 microns
* PM 2.5 is the fine particulate matter- which can have a diameter of two or one-half microns or less
* PM10 are also fine particulate matter which has a diameter of 10 microns or less
* https://halodetect.com/docs/particulate-matter/#:~:text=PM%201%20are%20extremely%20fine,of%2010%20microns%20or%20less.


