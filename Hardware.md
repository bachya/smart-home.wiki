# Infrastructure

My smart home lives on a series of 5 Raspberry Pi 3s, each with a 32 GB mini SD card. Of course, because I'm a child of the late 90s, each Raspberry Pi is named after a school house from the [Harry Potter](https://en.wikipedia.org/wiki/Harry_Potter) franchise. ⚡️

## Durmstrang

Durmstrang is the VPN of the group:

* [PiVPN](http://www.pivpn.io/): self-explanatory

## Gryffindor

Gryffindor is the brave workhorse of my smart home. It runs:

* [AppDaemon](https://appdaemon.readthedocs.io/): home automation
* [Glances](https://github.com/nicolargo/glances): Raspberry Pi system monitoring 
* [ha-dockermon](https://github.com/philhawthorne/ha-dockermon): programmatic control of Docker containers
* [Home Assistant](https://www.home-assistant.io/): home control
* [NGINX](https://www.nginx.com/): reverse proxying from the world into these various systems.

Gryffindor has a [Aeotec Z-Stick Gen5](https://www.amazon.com/gp/product/B00X0AWA6E/ref=oh_aui_search_detailpage?ie=UTF8&psc=1) to manage all of its Z-Wave communication.

## Hufflepuff

Hufflepuff is the every-man server that runs various utilities:

* [Glances](https://github.com/nicolargo/glances): Raspberry Pi system monitoring 
* [ha-dockermon](https://github.com/philhawthorne/ha-dockermon): smart control of Docker containers
* iBeacon: a customized Docker container that runs an iBeacon server
* [Mosquitto](https://mosquitto.org/): local, private MQTT broker
* [NGINX](https://www.nginx.com/): reverse proxying to my various services
* [Pi-hole](https://github.com/pi-hole/pi-hole): network-wide ad blocking
* [plantgateway](https://github.com/ChristianKuehnel/plantgateway): MQTT hub for Xiaomi Mi Flora plant sensors

## Ravenclaw

Ravenclaw is where my parents' Home Assistant instance runs. Aren't I a good son?

* [Glances](https://github.com/nicolargo/glances): Raspberry Pi system monitoring 
* [Home Assistant](https://www.home-assistant.io/): home control
* [NGINX](https://www.nginx.com/): reverse proxying from the world into these various systems.

## Slytherin

Slytherin is hanging out at the moment; eventually, I intend to make it a perfect copy of Gryffindor (as a fallback in case Gryffindor goes down).

# Smart Hardware

* [Aeotec Smart Switch 6](https://www.amazon.com/gp/product/B00VQISOCG/ref=oh_aui_search_detailpage?ie=UTF8&psc=1)
* [Aeotec Z-Stick Gen5](https://www.amazon.com/gp/product/B00X0AWA6E/ref=oh_aui_search_detailpage?ie=UTF8&psc=1)
* [Amazon Echo Dot (x2)](https://www.amazon.com/Amazon-Echo-Dot-Portable-Bluetooth-Speaker-with-Alexa-Black/dp/B01DFKC2SO)
* [Anker Roav VIVA (Alexa-Enabled 2-Port USB Car Charger)](https://www.amazon.com/gp/product/B079FYG5TC/ref=oh_aui_detailpage_o00_s00?ie=UTF8&psc=1)
* [Automatic PRO AUT-350 Connected Car OBD II Adapter](https://www.amazon.com/Automatic-Connected-Realtime-Diagnostics-Detection/dp/B01JRBQ9PC/ref=sr_1_1_sspa?ie=UTF8&qid=1526513687&sr=8-1-spons&keywords=automatic+pro&psc=1)
* [Belkin WeMo Mini Smart Plug](https://www.amazon.com/Smart-Wi-Fi-Enabled-Google-Assistant/dp/B01NBI0A6R/ref=sr_1_3?s=lamps-light&ie=UTF8&qid=1526513952&sr=1-3&keywords=wemo+smart+plug)
* [Belkin WeMo Switch Smart Plug](https://www.amazon.com/WeMo-Switch-Smart-Works-Alexa/dp/B00BB2MMNE/ref=sr_1_9?s=lamps-light&ie=UTF8&qid=1526513952&sr=1-9&keywords=wemo+smart+plug)
* [Chamberlain MyQ Smart Garage Door Hub](https://www.amazon.com/Smart-Garage-Opener-Chamberlain-MYQ-G0301/dp/B075H7Z5L8/ref=sr_1_1?s=lawn-garden&ie=UTF8&qid=1526513771&sr=8-1&keywords=chamberlain+myq)
* Custom-built Home Theater PC
* [GE Z-Wave Plus Smart Switches (x4)](https://www.amazon.com/gp/product/B01M1AHC3R/ref=oh_aui_search_detailpage?ie=UTF8&psc=1)
* [Logitech Harmony Hub](https://www.amazon.com/gp/product/B079FYG5TC/ref=oh_aui_detailpage_o00_s00?ie=UTF8&psc=1)
* [Nest Learning Thermostat](https://www.amazon.com/Nest-Thermostat-Temperature-Stainless-Generation/dp/B0131RG6VK/ref=sr_1_3?s=hi&ie=UTF8&qid=1526513546&sr=1-3&keywords=nest+thermostat)
* [RainMachine Touch HD-12 Irrigation Controller](https://www.amazon.com/RainMachine-HD-12-Independent-Irrigation-Controller/dp/B00CT5PNBU)
* [Remotec Zwave Dry Contact Fixture Module](https://www.amazon.com/gp/product/B00913ATFI/ref=oh_aui_search_detailpage?ie=UTF8&psc=1) (smart fireplace)
* [Roku Ultra](https://www.amazon.com/Roku-streaming-headphone-Certified-Refurbished/dp/B0779LM75Y/ref=sr_1_1_sspa?s=electronics&ie=UTF8&qid=1526601398&sr=1-1-spons&keywords=roku+ultra&psc=1)
* [Samsung UN50ES6150 50" 1080P WiFi LED TV](https://www.amazon.com/Samsung-SAMSUNG-UN50ES6150-1080P-REFURBISHED/dp/B0094K6CKY/ref=cm_cr_arp_d_product_top?ie=UTF8)
* [Schlage Z-Wave Connect Century Touchscreen Deadbolt (x2)](https://www.amazon.com/gp/product/B00AGK9KJG/ref=oh_aui_search_detailpage?ie=UTF8&psc=1)
* [SimpliSafe Wireless Home Security System](https://www.amazon.com/SimpliSafe-Wireless-Security-Command-Bravo/dp/B001PBYQHG/ref=sr_1_1?ie=UTF8&qid=1526513600&sr=8-1&keywords=simplisafe)
* [Sonoff Basic (x2)](http://sonoff.itead.cc/en/products/sonoff/sonoff-basic)
* [Sonos CONNECT:AMP](https://www.amazon.com/Sonos-CONNECT-Wireless-Amplifier-Streaming/dp/B001CROHU4/ref=sr_1_3?ie=UTF8&qid=1526601314&sr=8-3&keywords=sonos+amp&dpID=41BbKL2uKbL&preST=_SY300_QL70_&dpSrc=srch)
* [Sonos PLAYBAR](https://www.amazon.com/Sonos-PLAYBAR-Soundbar-Wireless-Streaming/dp/B00AEMGGU2/ref=sr_1_3?s=electronics&ie=UTF8&qid=1526601342&sr=1-3&keywords=sonos+playbar&dpID=31xjXasI6NL&preST=_SY300_QL70_&dpSrc=srch_
* [Sonos Play:1](https://www.amazon.com/Original-Sonos-Play-Wireless-Streaming/dp/B00EWCUK1Q/ref=sr_1_3?s=electronics&ie=UTF8&qid=1526601365&sr=1-3&keywords=sonos+play+1&dpID=51Yu8U7eneL&preST=_SY300_QL70_&dpSrc=srch)
* [Sony Playstation 4](https://www.amazon.com/PlayStation-4-Slim-1TB-Console/dp/B071CV8CG2/ref=sr_1_1?s=electronics&ie=UTF8&qid=1526514151&sr=1-1&keywords=playstation+4)
* [Ubiquiti Networks 8-Port UniFi Switch](https://www.amazon.com/gp/product/B01DKXT4CI/ref=oh_aui_search_detailpage?ie=UTF8&psc=1)
* [Ubiquiti Unifi Cloud Key](https://www.amazon.com/gp/product/B017T2QB22/ref=oh_aui_search_detailpage?ie=UTF8&psc=1)
* [Ubiquiti Networks UAP-AC-PRO-E Access Point (x2)](https://www.amazon.com/gp/product/B079DSW6XX/ref=oh_aui_search_detailpage?ie=UTF8&psc=1)
* [Ubiquiti Unifi Security Gateway (USG)](https://www.amazon.com/gp/product/B00LV8YZLK/ref=oh_aui_search_detailpage?ie=UTF8&psc=1)
* [Wemos D1 Mini ESP8266 Microcontroller](https://wiki.wemos.cc/products:d1:d1_mini) (a home-brewed temperature/humidity/pressure sensor)
* [Wyze Cam 1080p HD Indoor Wireless Smart Home Camera](https://www.amazon.com/gp/product/B076H3SRXG/ref=oh_aui_search_detailpage?ie=UTF8&psc=1) 
* [Xiaomi Mi Flora Plant Sensor (x2)](https://www.aliexpress.com/item/English-Version-Xiaomi-Mi-Flora-Monitor-Digital-Grass-Flower-Care-Soil-Water-Light-Smart-Tester/32816679268.html?src=google&albslr=221245084&isdl=y&aff_short_key=UneMJZVf&source=%7Bifdyn:dyn%7D%7Bifpla:pla%7D%7Bifdbm:DBM&albch=DID%7D&src=google&albch=shopping&acnt=708-803-3821&isdl=y&albcp=653153647&albag=34728528644&slnk=&trgt=68416666751&plac=&crea=en32816679268&netw=g&device=c&mtctp=&aff_platform=google&gclid=Cj0KCQjwre_XBRDVARIsAPf7zZgej3wxQmuaSAMS9NPkDYp1JkSBK0r_j4Uv5J99G4j-FbC4pgmmNLEaAjfMEALw_wcB&gclsrc=aw.ds)
* [Xiaomi Mi Robot Vacuum Cleaner Robot](https://www.amazon.com/Xiaomi-Cleaner-Guidance-Powerful-Planning/dp/B01MU4WAUI/ref=sr_1_1?s=lawn-garden&ie=UTF8&qid=1526513884&sr=8-1&keywords=xiaomi+mi+vacuum)
* [YI 1080p Home Camera (x2)](https://www.amazon.com/gp/product/B01CW4AR9K/ref=oh_aui_search_detailpage?ie=UTF8&psc=1)