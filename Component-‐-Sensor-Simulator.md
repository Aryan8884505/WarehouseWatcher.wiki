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


### States in a sensor
* There are 4 states in a sensor
> * 0 = OK
> * 1 = Warning
> * 2 = Critical
> * 3 = Unknown.
> * Reference link-https://docs.librenms.org/Developing/Sensor-State-Support/#key-concepts

### Thermostat Sensor

* Topic and Payload Best Practice
> * [MQTT design best practices](https://docs.aws.amazon.com/whitepapers/latest/designing-mqtt-topics-aws-iot-core/mqtt-design-best-practices.html)
> * [MQTT Topic and Payload Design](http://www.steves-internet-guide.com/mqtt-topic-payload-design-notes/)
> * [Sensor Value from MQTT message](https://stackoverflow.com/questions/72032484/get-sensor-value-from-complicated-mqtt-message-nested-object-queries)

