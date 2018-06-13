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

Here's a quick outline on how I integrated this camera into Home Assistant:

1. Download the latest
(OpenIPC firmware](https://github.com/openipcamera/openipc-firmware<Paste>)
2. Flash it onto a micro SD card
3. Copy `/Volumes/WYZE/system/sdcard/config/mqtt.conf.dist` to 
`/Volumes/WYZE/system/sdcard/config/mqtt.conf` to 
4. Edit `mqtt.conf` and put in my MQTT broker's info, along with the topic I
want
5. Copy `/Volumes/WYZE/system/sdcard/config/motion.conf.dist` to 
`/Volumes/WYZE/system/sdcard/config/motion.conf` to 
6. Edit `motion.conf` and change the value of `publish_mqtt_message` to `true` - 
this will ensure that motion detection is sent to the MQTT broker
7. Copy `/Volumes/WYZE/system/sdcard/config/wpasupplicant.conf.dist` to 
`/Volumes/WYZE/system/sdcard/config/wpasupplicant.conf` to 
8. Edit `wpasupplicant.conf` and change the SSID and password values
9. Put the SD card into the Cam and boot it (per the OpenIPC instructions)

After this, all of the MQTT data is available to Home Assistant, either via
discovery or when manually configured.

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
