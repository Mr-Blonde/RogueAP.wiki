# Welcome to the RogueAP wiki!


## # Hardware
Any ESP32 based board should do. Tested on [Wemos LOLIN32 Lite](https://wiki.wemos.cc/products:lolin32:lolin32_lite) (now retired).

![LOLIN32 with small powerbank](https://i.paste.pics/34bbada6f6581ea72574fe52b1437838.png)

## Installation
1. use [Arduino IDE](https://www.arduino.cc/en/Main/Software)
2. install ESP32 Arduino core SDK ([as described here](https://github.com/espressif/arduino-esp32#installation-instructions))
3. install [ESP32Webserver library](https://github.com/nhatuan84/esp32-webserver/tree/master/ESP32WebServer)
4. (optional) install [ESP32 sketch data uploader](https://github.com/me-no-dev/arduino-esp32fs-plugin) (can also be done directly by esptool included in the ESP32 Arduino core SDK)

After everything is setup, clone this github repo and open RogueAP.ino. After opening it, make sure to select your ESP32 board in the Arduino IDE Tools menu. Next you need to upload the flash content which is stored in the `data/` subfolder. The easy way is to use the plugin (step 4) by selecting "ESP32 Sketch Data Uploader" from within the Arduino IDE (again Tools menu). Otherwise you have to use mkspiffs und esptool.py manually. Finally, compile and upload the sketch.

## Configuration
* Connect to the RogueAP _(default SSID: Free_Wifi)_
* Open configuration page: http://**config.org**/config _(note: config.org is the default setting. In case you changed it, you have to use your newly set configuration domain)_
* Now, sit back and be patient
* Retrieve the logfile with this URL: http://**config.org**/logfile.txt
(NOTE: each restart of the device will add `--- restart ---` to the logfile. This lets you better keep track of when someone clicked on the submit button)

## Portals
Several different portals can be stored in the flash. You can select the current active portal via the configuration page.

### Included:
* _Template_ - Bare minimum, shows the mechanisms behind. Use as a starting point
* _Default demo page_ - For demonstration purposes

### Build your own
Use your social engineering skills to construct a more delicious honey trap...

Check the included template.html and base your portal on it. Make sure, it only consists of a single HTML file. Include CSS and IMAGES into the HTML file. CSS stuff between <style> </style> tags in the head and IMAGES as base64 in the <img> tag ([more info and converter here](https://www.base64-image.de/tutorial)).

For your convenience, there is a version of bootstrap (version 4.0 - bootstrap.min.css, bootstrap.min.js, jquery.min.js) included with the firmware. In your HTML file, reference it as
`<link rel="stylesheet" href="bootstrap.min.css" />`
`<script src="jquery.min.js"></script>`
`<script src="bootstrap.min.js"></script>`

The firmware will serve the appropriate files upon request. Please note, though, that including bootstrap will significantly slow down the response time of your portal!

### DISCLAIMER
```
This software is for educational and research purposes only.

Do not attempt to violate the law with anything contained here. If this is your intention,
then LEAVE NOW! The authors of this software, or anyone else affiliated in any way, is not
going to accept responsibility for your actions. We do NOT promote Hacking! We are documenting
the way hackers steal and perform activities. So it can be useful to Protect yourself.
```