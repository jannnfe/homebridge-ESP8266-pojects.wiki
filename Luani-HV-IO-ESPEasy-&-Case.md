# Introduction
This post is about a very great project: [Luani HV I/O Board](https://luani.de/projekte/esp8266-hvio/)! Especially in the European area, this project could be very interesting, because it is a two-channel relay, which also provides the I2C interface to install exterene sensors on it and it is powered by high voltage. So be careful when working with main voltage!

# Pictures & Sample
![links](https://user-images.githubusercontent.com/30130742/52011774-32c84680-24d9-11e9-94f4-bbc4fbd9d859.png)
![oben](https://user-images.githubusercontent.com/30130742/52011775-32c84680-24d9-11e9-8056-4bff1b89fcad.png)
![rechts](https://user-images.githubusercontent.com/30130742/52011777-32c84680-24d9-11e9-980c-7d6ced05684a.png)


# Requirements
The board is not ready to buy! You have to solder everything yourself. More information on the [project page](https://luani.de/projekte/esp8266-hvio/). What is different in this tutorial than in the project creator, I list here:
### Hardware
* ESP8266 ESP-08S instead of ESP-07
* CAT5 core as antenna
### Software
* [ESPEasy Firmware](https://www.letscontrolit.com/wiki/index.php/ESPEasy)

# Explanations
### Flashing ESPEasy Firmware
We use the ESP8266 ESP-08S due to its larger flash memory. On the ESP-07 the ESPEasy software would not fit. The disadvantage of the ESP-08S is that it does not have an onboard antenna. But we simply use a piece of CAT5 internet cable wire as antenna on the antenna pad of the ESP-08S. The whole thing looks like this:

![seite08](https://user-images.githubusercontent.com/30130742/52012493-fc8bc680-24da-11e9-9d1c-530f007fc996.png)
![oben08](https://user-images.githubusercontent.com/30130742/52012494-fc8bc680-24da-11e9-8ed2-0d142fa55865.png)

Via the board you have direct easy access to the RX and TX for data transfer. To temporarily power the module, simply use 5v USB power and connect it to the pads where the power supply will output its 5v. So you can test restlessly before you work with main voltage.

**Attention!** Power supply via the 3v3 pin is not possible. This is a pure output and not an input. Your ESP-08S will hang forever in the bootloop because it always resets itself.

1. Download latest ESPEasy-mega Firmware [here](https://github.com/letscontrolit/ESPEasy/releases)
2. Connect the Flash Pads on the back while the module is switching on!
3. Open FlashESP8266 and choose your COM Port and Firmware (ESP_Easy_mega-XXX_dev_ESP8266_4096.bin)<br/>
Note: Mac/Linux user can use this command in Terminal to flash and have to install [esptool](https://github.com/espressif/esptool) (Edit USB Port and .bin to your own):<br/>
```
esptool.py --port /dev/tty.wchusbserial1420 write_flash 0x00000 ESP_Easy_mega-20180104_dev_ESP8266_4096.bin
```
4. Flash ESP8266 ESP-08S
5. Connect to WiFi "ESPEasy_0" and add your WiFi Connections
6. Connect to your main WiFi and type in the IP Adress of your ESP8266 Module in your Browser

### ESPEasy Configuration
1. Under Tools -> Advanced set NTP Settings and enable Rules
2. Set Fix IP Adress under Config for better Connection and Handling
3. Add four switch inputs in "Device" tab as shown in the photos:

![devices](https://user-images.githubusercontent.com/30130742/52013354-1dedb200-24dd-11e9-9504-64c620457c73.png)
![output1](https://user-images.githubusercontent.com/30130742/52013804-4de98500-24de-11e9-8278-146a393813eb.png)
![output2](https://user-images.githubusercontent.com/30130742/52013805-4e821b80-24de-11e9-82bc-a2683f52e858.png)
![input1](https://user-images.githubusercontent.com/30130742/52013806-4e821b80-24de-11e9-96fb-c7b67ca2866e.png)
![input2](https://user-images.githubusercontent.com/30130742/52013807-4e821b80-24de-11e9-956e-1977520aa589.png)

4. Add following rule:

```
//Output
on Output1#Switch do
  if [Output1#Switch]=1
    GPIO,4,1
  else
    GPIO,4,0
  endif
endon

on Output2#Switch do
  if [Output2#Switch]=1
    GPIO,5,1
  else
    GPIO,5,0
  endif
endon

//Input switch Output
on Input1#Switch do
  if [Input1#Switch]=1
    GPIO,4,1
  else
    GPIO,4,0
  endif
endon

on Input2#Switch do
  if [Input2#Switch]=1
    GPIO,5,1
  else
    GPIO,5,0
  endif
endon
```
5. Change Hardware Settings SDA and SCL:

![hardware](https://user-images.githubusercontent.com/30130742/52014056-d9631600-24de-11e9-8ba8-573887fa3027.png)

That was all. Under Controller you can create a new MQTT controller and simply control the relays via MQTT, for example, with your home automation software. All you have to do is assign an index to the outputs in the switch inputs, for example if you use Domoticz.

# Modified Casing
The suitable housing for the module is also available for download from the project creator on the [https://luani.de/projekte/esp8266-hvio/unterputz-leergehaeuse/](website). I've made two improvements to the case that make it even better. For one, the power adapter did not quite fit into the case. I have adapted this small recess. Likewise, it was not possible to reach the I/O pins with housing. That's why I exposed them with one hole each.

![overview](https://user-images.githubusercontent.com/30130742/52072881-5b5a4a00-2586-11e9-8f18-4105bbd09920.png)
![side](https://user-images.githubusercontent.com/30130742/52072878-5b5a4a00-2586-11e9-8e56-9485eb491a23.png)
![top](https://user-images.githubusercontent.com/30130742/52072879-5b5a4a00-2586-11e9-826a-c4d4975ffed0.png)
![front](https://user-images.githubusercontent.com/30130742/52072880-5b5a4a00-2586-11e9-86c0-2d3bab7bec20.png)

Download: [https://minhaskamal.github.io/DownGit/#/home?url=https://github.com/jannnfe/homebridge-ESP8266-pojects/blob/master/files/Luani%20HV%20IO%20Case/LuaniESP8266-Deckel-IO.stl](LuaniESP8266-Deckel-IO)

# Remarks
If you have questions about this project, you can ask them [here](https://github.com/jannnfe/homebridge-ESP8266-pojects/issues)!

# Credentials
[Luani HV/IO Board](https://luani.de/projekte/esp8266-hvio/), [ESPEasy Firmware](https://www.letscontrolit.com/wiki/index.php/ESPEasy)