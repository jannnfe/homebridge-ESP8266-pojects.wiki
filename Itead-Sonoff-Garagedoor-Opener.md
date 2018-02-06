# Introduction
With this guide, you can turn your current garage door into a smart garage door. The project is a bit more complex but the end result is worth it. So, for example, you can say to Siri "Hey Siri, open the garage door" and the garage door will open. Please note that this project is a garage door that is switched with a closing contact. Means when the contact is closed, the garage will open. When the contact closes again, the garage door stops and when the contact closes again, the garage door will close.

# Pictures & Sample
To Do: Add example Gif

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
7. Use Board: Generic ESP8285 Module & Flash Size: 1M (512k SPIFFS) for this Module
8. Upload Sonoff-Tasmota Firmware
9. Find out IP Adress of your Module and connect to it by typing for example 192.168.178.23 in your browser
10. Change Module Type (Configuration -> Configure Module) to "12 1 Channel"

Now the Sonoff should turn on for a few seconds and then turn off alone when you switch it over the web interface. Check your Console in the web interface if MQTT commands are sent. Do you have trouble to flash this Sonoff Module mybe [this](https://github.com/arendst/Sonoff-Tasmota/issues/893) will help you.

### Flashing ESPEasy Firmware
To know if our garage door is up or down, we need sensors that give us the status. These Reed sensors are connected to an ESP8266 module, in this case the Wemos D1 mini. In order for us to configure a nice web interface on this module we are flashing the Wemos D1 mini with the ESPEasy firmware. The Wemos D1 is very easy to flash. All you need is a micro USB cable.

![wemosd1mini](https://user-images.githubusercontent.com/30130742/35861950-4189797c-0b4a-11e8-8dc3-351390b97186.jpg)

1. Download latest ESPEasy-mega Firmware [here](https://github.com/letscontrolit/ESPEasy/releases)
2. Open FlashESP8266 and choose your COM Port and Firmware (ESP_Easy_mega-XXX_dev_ESP8266_4096.bin)<br/>
Note: Mac/Linux user can use this command in Terminal to flash:<br/>
```
To Do: Add command
```
3. Flash ESP8266 Wemos D1 mini
4. Connect to WiFi "ESP_0" and add your WiFi Connections
5. Connect to your main WiFi and type in the IP Adress of your ESP8266 Module in your Browser

### ESPEasy Configuration
1. Add new Controller OpenHAB MQTT and add your MQTT Connections:<br/>
Watch out for the controller Subscribe and Publish!<br/>
![screenshot_1](https://user-images.githubusercontent.com/30130742/35862770-12ca17c4-0b4d-11e8-8463-2548250f04a2.png)
2. Add new Devices Switch input for both Reed Sensors:<br/>
A sensor detects whether the garage door is open and the other whether the garage door is closed. Of course, the sensor has to be attached to the garage the right way.
![unbenannt-5](https://user-images.githubusercontent.com/30130742/35863294-8e28b8c0-0b4e-11e8-82f2-ae48238d6b77.png)<br/>
![unbenannt-3](https://user-images.githubusercontent.com/30130742/35863174-217e15ee-0b4e-11e8-8f04-6d5987747120.png)
![unbenannt-4](https://user-images.githubusercontent.com/30130742/35863177-231b66c2-0b4e-11e8-87fe-fcb2c222b500.png)
3. Under Tools -> Advanced set NTP Settings
4. Set Fix IP Adress under Config for better Connection and Handling

### Install homebridge-mqtt
Follow the instructions on [this](https://github.com/cflurin/homebridge-mqtt) page to install the Homebridge plugin homebridge-mqtt. The plugin was programmed by @cflurin. Many thanks for this great plugin that offers so many possibilities!

All supported HomeKit devices can be found in [this file](https://github.com/KhaosT/HAP-NodeJS/blob/master/lib/gen/HomeKitTypes.js). A service is, so to speak, the device itself, which is displayed in HomeKit and these services then have characteristics for them to work. That's just a small description of the system. If you want to know more about it you should inform yourself on the internet.

* I have also created a Node Red Flow that lists all available services to test simple functions. You can find that list here and you can add this flow to your own Node-Red!

### Node-Red Program Logic
To Do: Add Code

# Wiring
Connect the Sonoff Module to the power via USB. The ESP8266 module, in turn, gets its power from the 3.3v pin on the Sonoff module. No idea if this is good or bad to power over the 3.3v pin of the sonoff module but it works and saves a USB cable.

| ESP8266  | Sonoff 1 Channel |
| ------------- | ------------- |
| 3.3v  | 3.3v  |
| GND  | GND  |

| ESP8266  | Reed Sensor 1 | Reed Sensor 2 |
| ------------- | ------------- | ------------- |
| GND  | Cable1  | Cable1  |
| D6  | Cable2  |   |
| D7  |   | Cable2  |

With my Reed contacts, it makes no difference which of the two cables is connected to GND and the respective GPIO pin. One cable must be connected to GND the other to a GPIO

# Remarks
If you have questions about this project, you can ask them [here](https://github.com/jannnfe/homebridge-ESP8266-pojects/issues)!

# Credentials
To Do: Add Credentials