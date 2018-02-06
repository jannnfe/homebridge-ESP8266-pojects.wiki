# Introduction
With this guide, you can turn your current garage door into a smart garage door. The project is a bit more complex but the end result is worth it. So, for example, you can say to Siri "Hey Siri, open the garage door" and the garage door will open.

# Pictures & Sample

# Requirements
Be sure to check out the [main page](https://github.com/jannnfe/homebridge-ESP8266-pojects) for the basic requirements!
### Hardware
* Itead Sonoff 1 Channel Inching/Self-lockIing
* ESP8266 Wemos D1 Mini
* 2x Reed Switchs
* Wires

### Software
* Sonoff-Tasmota Firmware
* ESPEasy Firmware
* homebridge-mqtt

# Explanations
### Flashing Tasmota Firmware
We have to flash our Sonoff module with a new firmware called Sonoff-Tasmota. With this we are able to send and receive MQTT commands. Likewise, we no longer need the annoying Itead's China servers and the whole system runs locally on our network. To flash the Sonoff-Tasmota firmware there are many instructions but few for the 1 Channel module of Itead. That's why I want to go into the process with this module in more detail. There are some types of this Module with diffrent access to TX and RX, the pins we need for flashing:

![unbenannt-1](https://user-images.githubusercontent.com/30130742/35859337-f029041c-0b3f-11e8-8f79-f883ee986993.png)
![unbenannt-2](https://user-images.githubusercontent.com/30130742/35859474-7a84bfb6-0b40-11e8-89a8-cef15bb19512.png)
![unbenannt-3](https://user-images.githubusercontent.com/30866642/29122265-fc2e6cbe-7d11-11e7-89d5-3e6db378b2fc.jpg)

# Wiring

# Remarks

# Credentials