# Introduction
This page is about the plugin "homebridge-mqtt", which makes it really easy to create and manage all kinds of HomeKit devices. How to install and configure the plugin should not be an issue here, because there is a good documentation on the plugin page. But how to use it exactly and how to use it I would like to make something clearer in this page.

# Pictures & Sample
![ios10-badge-works-with-apple-homekit](https://user-images.githubusercontent.com/30130742/36328637-1ff3a2bc-1363-11e8-842d-6ba7fcb5df2d.png)

# Requirements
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

# Explanations
I have also created a Node Red Flow that lists all available services to test simple functions. You can add this flow to your own Node-Red!

# Remarks

# Credentials