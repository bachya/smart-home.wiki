# Home Assistant Tab: Garage

[[ img/garage.png ]]

# Purpose

This tab displays all relevant information on the garage and things in the garage:

* Cars
* Garage Camera
* Sprinkler System
* Trash
* Cover (Garage Door)

## Cars

**Purpose:**

We track our cars here (using Automatic device trackers). I'm trying to convince my wife that it's worth the time.

**Relevant Items:**

* [Cars Package](https://github.com/bachya/smart-home/blob/master/conf/home-assistant/conf/packages/cars.yaml)
* [Car Automations](https://github.com/bachya/smart-home/blob/master/conf/appdaemon/apps/car.py)

## Garage Camera

**Purpose:**

We have a Wyze Cam 1080p HD Camera monitoring our garage. When hacked with [a custom firmware](https://github.com/EliasKotlyar/Xiaomi-Dafang-Hacks), they provide a lot of additional sensors and switches, which we include with the camera.

**Relevant Items:**

* [Garage Camera Package](https://github.com/bachya/smart-home/blob/master/conf/home-assistant/conf/packages/garage_camera.yaml)

## Sprinkler System

**Purpose:**

My first integration! We integrate with our various RainMachine programs and zones here (for manual watering).

**Relevant Items:**

* [Sprinkler System Package](https://github.com/bachya/smart-home/blob/master/conf/home-assistant/conf/packages/sprinkler_system.yaml)

## Trash

**Purpose:**

Via a custom component, I monitor the trash, recycling, etc. schedule for our city. I also get notifications on what to put out the night before, regardless of what day pickup occurs on.

**Relevant Items:**

* [Trash Package](https://github.com/bachya/smart-home/blob/master/conf/home-assistant/conf/packages/sprinkler_system.yaml)
* [Trash Manager and Automations](https://github.com/bachya/smart-home/blob/master/conf/appdaemon/apps/trash.py)
* [Custom Component](https://github.com/bachya/smart-home/blob/master/conf/home-assistant/custom_components/sensor/denvertrash.py)

## Cover (Garage Door)

**Purpose:**

After all, one of the key things is being able to control our smart garage door.

**Relevant Items:**

* [Garage Package](https://github.com/bachya/smart-home/blob/master/conf/home-assistant/conf/packages/garage.yaml)
* [Security Manager and Automations](https://github.com/bachya/smart-home/blob/master/conf/appdaemon/apps/security.py)