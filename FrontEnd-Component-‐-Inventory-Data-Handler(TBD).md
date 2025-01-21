Description
* js/ts component or backend application
* Get inventory data from the SQL 
* Using SQL client or 
* TBD (pulling data is not efficient for each user request. We can make the backend app that loads initial data and publishes it to MQTT topics (each location ID topic) and reads the inventory data from the MQTT broker. The MQTT handler will work for all (sensor, inventory data) at once.