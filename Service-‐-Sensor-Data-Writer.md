[Git Library](https://github.com/eclipse-paho/paho.mqtt.python)
[InfluxDB Client Document](https://docs.influxdata.com/influxdb/cloud/api-guide/client-libraries/python/)

### Description
The (Python) application subscribes sensor topics from the MQTT broker using the MQTT library and inserts the data to the InfluxDB using the InfluxDB Client.
### Pseudo (major function)
* Topic
> * Waterloo/Warehouse/Termostat1/temperature
> * Waterloo/Warehouse/Termostat2/temperature
> * Waterloo/Warehouse/Termostat2/temperature
* Subscribe topics
* Insert data into the database (data can be stored in Queue, and the DB can be written at certain intervals for the DB performance. i.e., we don’t need to write the DB every 3 seconds as the topic is published)
