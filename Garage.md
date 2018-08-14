# Home Assistant Tab: Garage

[[ img/garage-new.png ]]

# Purpose

This tab displays all relevant information on the garage and things in the garage:

* Camera and Garage Interior
* Cars
* Sprinkler System
* Trash

## Garage Camera

**Purpose:**

The first card is a combo of the garage camera and two controls: a cover to open/close the door and a switch for the lights.

The camera monitoring our garage is a Wyze Cam 1080p HD Camera. When hacked with [a custom firmware](https://github.com/EliasKotlyar/Xiaomi-Dafang-Hacks), it provides a lot of additional sensors and switches, which we include with the camera. Detailed instructions can be found [here](https://github.com/EliasKotlyar/Xiaomi-Dafang-Hacks/blob/master/integration/homeassistant/homeassistant.md).

**Relevant Items:**

* [Cameras Package](https://github.com/bachya/smart-home/blob/master/home-assistant/settings/conf/packages/cameras.yaml)
* [Garage Package](https://github.com/bachya/smart-home/blob/master/home-assistant/settings/conf/packages/garage.yaml)
* [UI](https://github.com/bachya/smart-home/blob/master/home-assistant/settings/ui-lovelace.yaml)

## Cars

**Purpose:**

We track our cars here (using Automatic device trackers). I'm trying to convince my wife that it's worth the time.

**Relevant Items:**

* [Cars Package](https://github.com/bachya/smart-home/blob/master/home-assistant/settings/conf/packages/cars.yaml)
* [Car Automations](https://github.com/bachya/smart-home/blob/master/appdaemon/settings/apps/car.py) (and [accompanying definition](https://github.com/bachya/smart-home/blob/master/appdaemon/settings/apps/car.yaml))
* [UI](https://github.com/bachya/smart-home/blob/master/home-assistant/settings/ui-lovelace.yaml)

## Sprinkler System

**Purpose:**

My first integration! We integrate with our various RainMachine programs and zones here (for manual watering).

**Relevant Items:**

* [Sprinkler System Package](https://github.com/bachya/smart-home/blob/master/home-assistant/settings/conf/packages/sprinkler_system.yaml)
* [UI](https://github.com/bachya/smart-home/blob/master/home-assistant/settings/ui-lovelace.yaml)

## Trash

**Purpose:**

Via [a custom component](https://github.com/bachya/smart-home/blob/master/home-assistant/settings/custom_components/sensor/denvertrash.py), I monitor the trash, recycling, etc. schedule for our city. I also get notifications on what to put out the night before, regardless of what day pickup occurs on.

**Relevant Items:**

* [Trash Package](https://github.com/bachya/smart-home/blob/master/home-assistant/settings/conf/packages/trash.yaml)
* [Trash Manager and Automations](https://github.com/bachya/smart-home/blob/master/appdaemon/settings/apps/trash.py) (and [accompanying definition](https://github.com/bachya/smart-home/blob/master/appdaemon/settings/apps/trash.yaml))
* [Custom Component](https://github.com/bachya/smart-home/blob/master/home-assistant/settings/custom_components/sensor/denvertrash.py)
* [UI](https://github.com/bachya/smart-home/blob/master/home-assistant/settings/ui-lovelace.yaml)