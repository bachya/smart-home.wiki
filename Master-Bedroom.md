# Home Assistant Tab: Master Bedroom

[[ img/master-bedroom.png ]]

# Purpose

This tab manages all of the devices and related activities for our master bedroom. It currently contains three cards:

* Salt Lamp
* Climate
* Bathroom Fans

Also in the same package (but invisible to the UI), we define a [Bayesian Sensor](https://www.home-assistant.io/components/binary_sensor.bayesian/) to track if we're in bed.

## Salt Lamp

**Purpose:**

With this card, we have access to the salt lamp on my bedside table (made possible via a [Sonoff Basic](http://sonoff.itead.cc/en/products/sonoff/sonoff-basic)). In addition to the switch itself, there's also a sleep timer.

**Relevant Items:**

* [Master Bedroom Package](https://github.com/bachya/smart-home/blob/master/conf/home-assistant/conf/packages/master_bedroom.yaml)
* [Switch Automation](https://github.com/bachya/smart-home/blob/master/conf/appdaemon/apps/switches.py)

## Climate

**Purpose:**

This card shows a single climate sensor (built with a [Wemos D1 Mini](https://wiki.wemos.cc/products:d1:d1_mini) and [a BME280 temperature/humidity/pressure sensor](https://www.bosch-sensortec.com/bst/products/all_products/bme280), all running [Tasmota](https://github.com/arendst/Sonoff-Tasmota)). In addition to providing climate information on the master bedroom outright, these values are used to calculate [average temperature and average humidity](Home-(Default)#climate).

**Relevant Items:**

* [Climate Package](https://github.com/bachya/smart-home/blob/master/conf/home-assistant/conf/packages/master_bedroom.yaml)
* [Climate Manager and Automations](https://github.com/bachya/smart-home/blob/master/conf/appdaemon/apps/climate.py)

## Bathroom Fans

**Purpose:**

We've replaced our two bathroom fan switches (one for the bathroom itself and one for the toilet room) with Z-Wave switches, allowing for easier access via automations and Alexa.

**Relevant Items:**

* [Master Bedroom Package](https://github.com/bachya/smart-home/blob/master/conf/home-assistant/conf/packages/master_bedroom.yaml)
* [Switch Automations](https://github.com/bachya/smart-home/blob/master/conf/appdaemon/apps/switches.py)