# Introduction
With this guide, you can turn your current garage door into a smart garage door. The project is a bit more complex but the end result is worth it. So, for example, you can say to Siri "Hey Siri, open the garage door" and the garage door will open. Please note that this project is a garage door that is switched with a closing contact. Means when the contact is closed, the garage will open. When the contact closes again, the garage door stops and when the contact closes again, the garage door will close.

# Pictures & Sample
![ezgif com-video-to-gif](https://user-images.githubusercontent.com/30130742/36121445-7a746886-1046-11e8-8e2c-2ba4577bd825.gif)

# Requirements
Be sure to check out the [main page](https://github.com/jannnfe/homebridge-ESP8266-pojects) for the basic requirements!
### Hardware
* Itead Sonoff 1 Channel Inching/Self-lockIing
* ESP8266 Wemos D1 Mini
* 2x Reed Switchs
* Wires
* Jumper Cables

### Software
* [Sonoff-Tasmota Firmware](https://github.com/arendst/Sonoff-Tasmota)
* [ESPEasy Firmware](https://www.letscontrolit.com/wiki/index.php/ESPEasy)
* [homebridge-mqtt](https://github.com/cflurin/homebridge-mqtt)

# Explanations
### Flashing Tasmota Firmware
We have to flash our Sonoff module with a new firmware called Sonoff-Tasmota. With this we are able to send and receive MQTT commands. Likewise, we no longer need the annoying Itead's China servers and the whole system runs locally on our network. To flash the Sonoff-Tasmota firmware there are many instructions but few for the 1 Channel module of Itead. That's why I want to go into the process with this module in more detail. There are some types of this Module with diffrent access to TX and RX, the pins we need for flashing:

![unbenannt-1](https://user-images.githubusercontent.com/30130742/35859337-f029041c-0b3f-11e8-8f79-f883ee986993.png)
![unbenannt-2](https://user-images.githubusercontent.com/30130742/35859474-7a84bfb6-0b40-11e8-89a8-cef15bb19512.png)<br/>
PSF-B01 Chip:<br/>
![unbenannt-3](https://user-images.githubusercontent.com/30866642/29122265-fc2e6cbe-7d11-11e7-89d5-3e6db378b2fc.jpg)

1. Set Up Arduino IDE like [here](https://github.com/arendst/Sonoff-Tasmota/wiki/Arduino-IDE)
2. Load latest Sonoff-Tasmota (Source Code) Firmware [here](https://github.com/arendst/Sonoff-Tasmota/releases)
3. Open Source Code in Arduino IDE and edit user_config.h.<br/>
Change PULSETIME to a value above 10 :
```
#define APP_PULSETIME       10      // [PulseTime] Time in 0.1 Sec to turn off power for relay 1 (0 = disabled)
```
4. Add also in the user_config.h your WiFi and MQTT Connections
5. Connect the Jumper Cables from your FTDI to the module shown in the pictures above<br/>
Note: If you have a module with which you need to connect RX and TX directly to the chip, it is enough if you just hold the two cables to the contacts "pins" seen in this [video](https://www.youtube.com/watch?v=vzoM4op60jo)
6. Get into flashing Mode: Connect 3.3V while pressing both buttons and than press the bottom one like in this [video](https://www.youtube.com/watch?v=E0WBoFCcnYY)
7. Use Board: Generic ESP8266 Module & Flash Size: 1M (no SPIFFS) for this Module
8. Upload Sonoff-Tasmota Firmware
9. Find out IP Adress of your Module and connect to it by typing for example 192.168.178.23 in your browser
10. Change Module Type (Configuration -> Configure Module) to "12 1 Channel"

Now the Sonoff should turn on for a few seconds and then turn off alone when you switch it over the web interface. Check your Console in the web interface if MQTT commands are sent. Do you have trouble to flash this Sonoff Module mybe [this](https://github.com/arendst/Sonoff-Tasmota/issues/893) will help you.

### Flashing ESPEasy Firmware
To know if our garage door is up or down, we need sensors that give us the status. These Reed sensors are connected to an ESP8266 module, in this case the Wemos D1 mini. In order for us to configure a nice web interface on this module we are flashing the Wemos D1 mini with the ESPEasy firmware. The Wemos D1 is very easy to flash. All you need is a micro USB cable.

![wemosd1mini](https://user-images.githubusercontent.com/30130742/35861950-4189797c-0b4a-11e8-8dc3-351390b97186.jpg)

1. Download latest ESPEasy-mega Firmware [here](https://github.com/letscontrolit/ESPEasy/releases)
2. Open FlashESP8266 and choose your COM Port and Firmware (ESP_Easy_mega-XXX_dev_ESP8266_4096.bin)<br/>
Note: Mac/Linux user can use this command in Terminal to flash and have to install [esptool](https://github.com/espressif/esptool) (Edit USB Port and .bin to your own):<br/>
```
esptool.py --port /dev/tty.wchusbserial1420 write_flash 0x00000 ESP_Easy_mega-20180104_dev_ESP8266_4096.bin
```
3. Flash ESP8266 Wemos D1 mini
4. Connect to WiFi "ESP_0" and add your WiFi Connections
5. Connect to your main WiFi and type in the IP Adress of your ESP8266 Module in your Browser

### ESPEasy Configuration
1. Add new Controller OpenHAB MQTT and add your MQTT Connections:<br/>
Watch out for the controller Subscribe and Publish!<br/>
![screenshot_1](https://user-images.githubusercontent.com/30130742/35862770-12ca17c4-0b4d-11e8-8463-2548250f04a2.png)
2. Add new Devices Switch input for both Reed Sensors:<br/>
A sensor detects whether the garage door is open and the other whether the garage door is closed. Of course, the sensor has to be attached to the garage the right way.<br/>
![unbenannt-5](https://user-images.githubusercontent.com/30130742/35863294-8e28b8c0-0b4e-11e8-82f2-ae48238d6b77.png)<br/>
![unbenannt-3](https://user-images.githubusercontent.com/30130742/35863174-217e15ee-0b4e-11e8-8f04-6d5987747120.png)
![unbenannt-4](https://user-images.githubusercontent.com/30130742/35863177-231b66c2-0b4e-11e8-87fe-fcb2c222b500.png)
3. Under Tools -> Advanced set NTP Settings
4. Set Fix IP Adress under Config for better Connection and Handling

### Install homebridge-mqtt
Follow the instructions on [this](https://github.com/cflurin/homebridge-mqtt) page to install the Homebridge plugin homebridge-mqtt. The plugin was programmed by @cflurin. Many thanks for this great plugin that offers so many possibilities!

My Config looks like this in config.json of Homebridge:
```
{
  "platform": "mqtt",
  "name": "MQTT Bridge",
  "url": "mqtt://<adress>",
  "topic_type": "multiple",
  "topic_prefix": "homebridge",
  "username": "username",
  "password": "password"
}
```

All supported HomeKit devices can be found in [this file](https://github.com/KhaosT/HAP-NodeJS/blob/master/lib/gen/HomeKitTypes.js). A service is, so to speak, the device itself, which is displayed in HomeKit and these services then have characteristics for them to work. That's just a small description of the system. If you want to know more about it you should inform yourself on the internet.

* I have also created a Node Red Flow that lists all available services to test simple functions. You can find that list [here](https://github.com/jannnfe/homebridge-ESP8266-pojects/wiki/Homebridge-MQTT-Plugin) and you can add this flow to your own Node-Red!

### Node-Red Program Logic
![screenshot_2](https://user-images.githubusercontent.com/30130742/35887663-56f0128a-0b95-11e8-8a87-fab261d13e1d.png)

To program the logic behind the whole system we use Node-Red. Make sure that Node-Red also starts automatically after a reboot of your server, otherwise the garage opener will not work. If you have named your Sonoff or Wemos D1 mini module differently than I have to adjust the names in the purple nodes, otherwise no MQTT commands can be received. You probably also need to change the address to your MQTT broker in the purple Nodes. With the blue nodes you add the device in Homebridge and you have a physical button in the Apple Home app. 

Copy this code and import it in Node-Red:
```
[{"id":"17f5027e.f7380e","type":"inject","z":"376a0137.0dad2e","name":"ADD Garagentor","topic":"","payload":"{\"name\": \"Garagentor\", \"service_name\": \"Garagentor\", \"service\": \"GarageDoorOpener\", \"manufacturer\": \"ITEAD Sonoff\", \"model\": \"1 Channel\", \"serialnumber\": \"192.168.178.16\", \"firmwarerevision\": \"5.10.0\"}","payloadType":"str","repeat":"","crontab":"","once":false,"x":120,"y":180,"wires":[["ff6a8598.1d579"]]},{"id":"8bb6037b.0e457","type":"mqtt in","z":"376a0137.0dad2e","name":"GET Homebridge","topic":"homebridge/#","qos":"2","broker":"217e1468.8470e4","x":100,"y":80,"wires":[["32baf861.6a012"]]},{"id":"32baf861.6a012","type":"debug","z":"376a0137.0dad2e","name":"","active":true,"console":"false","complete":"false","x":310,"y":80,"wires":[]},{"id":"f2bffea8.55d2c8","type":"comment","z":"376a0137.0dad2e","name":"MQTT Homebridge Messages","info":"","x":140,"y":40,"wires":[]},{"id":"ed547d63.21aba","type":"comment","z":"376a0137.0dad2e","name":"Add Device","info":"","x":90,"y":140,"wires":[]},{"id":"470afc85.859834","type":"comment","z":"376a0137.0dad2e","name":"Program","info":"","x":80,"y":220,"wires":[]},{"id":"4a3d462a.b3a81","type":"mqtt out","z":"376a0137.0dad2e","name":"Output","topic":"homebridge/to/get","qos":"","retain":"","broker":"217e1468.8470e4","x":770,"y":80,"wires":[]},{"id":"40582e99.39c728","type":"inject","z":"376a0137.0dad2e","name":"Display all","topic":"","payload":"{\"name\": \"*\"}","payloadType":"str","repeat":"","crontab":"","once":false,"x":580,"y":80,"wires":[["4a3d462a.b3a81"]]},{"id":"e2398979.c47ff","type":"comment","z":"376a0137.0dad2e","name":"Display all accessories","info":"","x":600,"y":40,"wires":[]},{"id":"914f362b.bd0d78","type":"inject","z":"376a0137.0dad2e","name":"DEL Garagentor","topic":"","payload":"{\"name\": \"Garagentor\"}","payloadType":"str","repeat":"","crontab":"","once":false,"x":600,"y":180,"wires":[["6dc50e2c.fd163"]]},{"id":"f2735407.d5c69","type":"comment","z":"376a0137.0dad2e","name":"Delete Device","info":"","x":570,"y":140,"wires":[]},{"id":"6dc50e2c.fd163","type":"mqtt out","z":"376a0137.0dad2e","name":"Löschen","topic":"homebridge/to/remove","qos":"","retain":"","broker":"217e1468.8470e4","x":820,"y":180,"wires":[]},{"id":"8033cde7.ac1aa","type":"mqtt in","z":"376a0137.0dad2e","name":"GET SensorClosed","topic":"GaragentorSensor/Sensor1/State","qos":"2","broker":"217e1468.8470e4","x":110,"y":360,"wires":[["817806b1.a2b298"]]},{"id":"f99cd022.028df8","type":"mqtt out","z":"376a0137.0dad2e","name":"SET Sonoff","topic":"cmnd/Garagentor/POWER","qos":"","retain":"","broker":"217e1468.8470e4","x":810,"y":480,"wires":[]},{"id":"8d173eb2.b404e","type":"mqtt out","z":"376a0137.0dad2e","name":"SET Homebridge","topic":"homebridge/to/set","qos":"","retain":"","broker":"217e1468.8470e4","x":910,"y":340,"wires":[]},{"id":"60f5d7f9.c6b27","type":"mqtt in","z":"376a0137.0dad2e","name":"GET Homebridge","topic":"homebridge/from/set","qos":"2","broker":"217e1468.8470e4","x":100,"y":480,"wires":[["7c55322c.6f08e4"]]},{"id":"baddc3b0.a6375","type":"template","z":"376a0137.0dad2e","name":"TargetDoorState","field":"payload","fieldType":"msg","format":"handlebars","syntax":"mustache","template":"{\"name\":\"Garagentor\",\"characteristic\":\"TargetDoorState\",\"value\": {{payload}}}","output":"str","x":570,"y":340,"wires":[["8d173eb2.b404e"]]},{"id":"745331d4.4c3628","type":"template","z":"376a0137.0dad2e","name":"CurrentDoorState","field":"payload","fieldType":"msg","format":"handlebars","syntax":"mustache","template":"{\"name\":\"Garagentor\",\"characteristic\":\"CurrentDoorState\",\"value\": {{payload}}}","output":"str","x":610,"y":260,"wires":[["8d173eb2.b404e"]]},{"id":"817806b1.a2b298","type":"switch","z":"376a0137.0dad2e","name":"ON/OFF","property":"payload","propertyType":"msg","rules":[{"t":"eq","v":"0","vt":"str"},{"t":"eq","v":"1","vt":"str"}],"checkall":"false","outputs":2,"x":300,"y":360,"wires":[["baddc3b0.a6375"],["baddc3b0.a6375","3a95c3c.790f83c","ddf6c3b5.5df8c"]]},{"id":"213f476a.18b7d","type":"change","z":"376a0137.0dad2e","name":"0=Opend","rules":[{"t":"set","p":"payload","pt":"msg","to":"0","tot":"str"}],"action":"","property":"","from":"","to":"","reg":false,"x":400,"y":260,"wires":[["745331d4.4c3628"]]},{"id":"3a95c3c.790f83c","type":"change","z":"376a0137.0dad2e","name":"1=Closed","rules":[{"t":"set","p":"payload","pt":"msg","to":"1","tot":"str"}],"action":"","property":"","from":"","to":"","reg":false,"x":480,"y":380,"wires":[["2dde7618.a3504a"]]},{"id":"2dde7618.a3504a","type":"template","z":"376a0137.0dad2e","name":"CurrentDoorState","field":"payload","fieldType":"msg","format":"handlebars","syntax":"mustache","template":"{\"name\":\"Garagentor\",\"characteristic\":\"CurrentDoorState\",\"value\": {{payload}}}","output":"str","x":690,"y":380,"wires":[["8d173eb2.b404e"]]},{"id":"9f81a99.e7311d8","type":"template","z":"376a0137.0dad2e","name":"0=ON","field":"payload","fieldType":"msg","format":"handlebars","syntax":"mustache","template":"ON","output":"str","x":650,"y":460,"wires":[["f99cd022.028df8"]]},{"id":"ef4f47bc.45904","type":"switch","z":"376a0137.0dad2e","name":"ON/OFF","property":"payload.value","propertyType":"msg","rules":[{"t":"eq","v":"0","vt":"str"},{"t":"eq","v":"1","vt":"str"}],"checkall":"false","outputs":2,"x":480,"y":480,"wires":[["9f81a99.e7311d8"],["ac8d3e27.e089b8"]]},{"id":"7c55322c.6f08e4","type":"json","z":"376a0137.0dad2e","name":"Object to JSON","pretty":true,"x":300,"y":480,"wires":[["ef4f47bc.45904"]]},{"id":"ac8d3e27.e089b8","type":"template","z":"376a0137.0dad2e","name":"1=ON","field":"payload","fieldType":"msg","format":"handlebars","syntax":"mustache","template":"ON","output":"str","x":650,"y":500,"wires":[["f99cd022.028df8"]]},{"id":"2650eba2.ed1574","type":"mqtt in","z":"376a0137.0dad2e","name":"GET SensorOpen","topic":"GaragentorSensor/Sensor2/State","qos":"2","broker":"217e1468.8470e4","x":190,"y":280,"wires":[["213f476a.18b7d","d3eb4ed4.f3b4d"]]},{"id":"ff6a8598.1d579","type":"mqtt out","z":"376a0137.0dad2e","name":"Hinzufügen","topic":"homebridge/to/add","qos":"","retain":"","broker":"217e1468.8470e4","x":350,"y":180,"wires":[]},{"id":"97d29c22.723268","type":"template","z":"376a0137.0dad2e","name":"ContactSensorState","field":"payload","fieldType":"msg","format":"handlebars","syntax":"mustache","template":"{\"name\":\"Garagentor\",\"characteristic\":\"ContactSensorState\",\"value\": {{payload}}}","output":"str","x":620,"y":300,"wires":[["8d173eb2.b404e"]]},{"id":"7d44130f.3a280c","type":"template","z":"376a0137.0dad2e","name":"ContactSensorState","field":"payload","fieldType":"msg","format":"handlebars","syntax":"mustache","template":"{\"name\":\"Garagentor\",\"characteristic\":\"ContactSensorState\",\"value\": {{payload}}}","output":"str","x":700,"y":420,"wires":[["8d173eb2.b404e"]]},{"id":"d3eb4ed4.f3b4d","type":"change","z":"376a0137.0dad2e","name":"1=NoContact","rules":[{"t":"set","p":"payload","pt":"msg","to":"1","tot":"str"}],"action":"","property":"","from":"","to":"","reg":false,"x":420,"y":300,"wires":[["97d29c22.723268"]]},{"id":"ddf6c3b5.5df8c","type":"change","z":"376a0137.0dad2e","name":"0=Contact","rules":[{"t":"set","p":"payload","pt":"msg","to":"0","tot":"str"}],"action":"","property":"","from":"","to":"","reg":false,"x":490,"y":420,"wires":[["7d44130f.3a280c"]]},{"id":"217e1468.8470e4","type":"mqtt-broker","z":"","broker":"192.168.178.10","port":"1883","clientid":"","usetls":false,"compatmode":true,"keepalive":"60","cleansession":true,"willTopic":"","willQos":"0","willRetain":"false","willPayload":"","birthTopic":"","birthQos":"0","birthRetain":"false","birthPayload":""}]
```

# Wiring
Connect the Sonoff Module to the power via USB. The ESP8266 module, in turn, gets its power from the 3.3v pin on the Sonoff module. No idea if this is good or bad to power over the 3.3v pin of the sonoff module but it works and saves a USB cable.

| ESP8266  | Sonoff 1 Channel |
| ------------- | ------------- |
| 3.3v  | 3.3v  |
| GND  | GND  |

| ESP8266 | Reed Sensor 1 | Reed Sensor 2 |
| ------------- | ------------- | ------------- |
| GND | Cable1 | Cable1 |
| D6 |  | Cable2 |
| D7 | Cable2 |  |

With my Reed contacts, it makes no difference which of the two cables is connected to GND and the respective GPIO pin. One cable must be connected to GND the other to a GPIO

# Remarks
If you have questions about this project, you can ask them [here](https://github.com/jannnfe/homebridge-ESP8266-pojects/issues)!

# Credentials
[Sonoff-Tasmota Firmware](https://github.com/arendst/Sonoff-Tasmota), [ESPEasy Firmware](https://www.letscontrolit.com/wiki/index.php/ESPEasy), [homebridge-mqtt](https://github.com/cflurin/homebridge-mqtt)