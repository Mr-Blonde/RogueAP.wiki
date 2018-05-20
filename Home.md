# Welcome to the RogueAP wiki!


## # Hardware
Any ESP32 based board should do. Tested on [Wemos LOLIN32 Lite](https://wiki.wemos.cc/products:lolin32:lolin32_lite) (now retired).


## Installation

## Configuration
* Connect to the RogueAP _(default SSID: Free_Wifi)_
* Open configuration page: http://**config.org**/config _(note: config.org is the default setting. In case you changed it, you have to use your newly set configuration domain)_

## Portals
Several different portals can be stored in the flash. You can select the current active portal via the configuration page.

### Included:
* Template - Bare minimum, shows the mechanisms behind. Use as a starting point
* Default demo page - For demonstration purposes

### Build your own
Use your social engineering skills to construct a more delicious honey trap...

Check the included template.html and base your portal on it. Make sure, it only consists of a single HTML file. Include CSS and IMAGES into the HTML file. CSS stuff between <style> </style> tags in the head and IMAGES as base64 in the <img> tag.

For your convenience, there is a version of bootstrap (version 4.0 - bootstrap.min.css, bootstrap.min.js, jquery.min.js) included with the firmware. In your HTML file, reference it as
`<link rel="stylesheet" href="bootstrap.min.css" />`
`<script src="jquery.min.js"></script>`
`<script src="bootstrap.min.js"></script>`

The firmware will serve the appropriate files upon request. Please note, though, that including bootstrap will significantly slow down the response time of your portal!