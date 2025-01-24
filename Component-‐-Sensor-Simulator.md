## Sensor Simulator

[Library](https://github.com/eclipse-paho/paho.mqtt.python)

Description
The (Python) application publishes sensor data to the HiveMQ broker

Sensors
Thermostat Sensor

Pseudo (major function)
* Topic
> * Waterloo/Warehouse/Thermostat1/temperature
> * Waterloo/Warehouse/Thermostat2/temperature
> * Waterloo/Warehouse/Thermostat3/temperature
* 3 temperature sensors (Room temp, Refrigerator , Freezer)
* Thermostat temp data within normal range (i.e. no outage of freezer or refrigerator) is published to the topic every 3 seconds.

### Thermostat Sensor



