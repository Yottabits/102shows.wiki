102shows consists of two parts:
 - the **lightshow server**, which should run on a Raspberry Pi
   - it controls the LED strip via SPI
   - it listens for MQTT messages that tell it which show to start (and what the paramters for the show are)
 - the **UI**
   - it delivers a nice web interface
   - it sends the MQTT messages to the server

For the two elements to be able to communicate (via MQTT) you need an MQTT broker, e.g. Mosquitto