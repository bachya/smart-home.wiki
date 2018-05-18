# Home Assistant Tab: Home

[[ img/home.png ]]

# Purpose

This is the at-a-glance-screen for our Home Assistant. With it, we want key information and nothing else. To that end, it's made up of four key cards:

* Climate
* People
* Security Overview
* Valuables

## Climate

**Purpose:**

With this card, we can see:

* Average temperature throughout the house
* Average humidity throughout the house
* Whether our Nest is in away mode or not (especially useful when we want to turn off away mode to heat/cool the house well before we get home)

**Relevant Items:**

* [Climate Package](https://github.com/bachya/smart-home/blob/master/conf/home-assistant/conf/packages/climate.yaml)
* [Climate Manager App and Automations](https://github.com/bachya/smart-home/blob/master/conf/appdaemon/apps/climate.py)

## People

**Purpose:**

With this card, we can quickly see where key family members are. Two key features of these sensors:

* We utilize a more comprehensive set of presence values ([special thanks to Phil Hawthorne for the idea](https://philhawthorne.com/making-home-assistants-presence-detection-not-so-binary/)). In addition to the key values (`Home`, `Just Arrived`, `Just Left`, `Away`, and `Extended Away`), the sensors will show configured zones by name if we happen to be in them.
* The icon changes to a monochromatic version of the person isn't `Just Arrived` or `Home`.

**Relevant Items:**

* [Home Presence Package](https://github.com/bachya/smart-home/blob/master/conf/home-assistant/conf/packages/home_presence.yaml)
* [Presence Manager App and Automations](https://github.com/bachya/smart-home/blob/master/conf/appdaemon/apps/presence.py)
* [OwnTracks Configuration](https://github.com/bachya/smart-home/blob/master/conf/home-assistant/conf/device_trackers/owntracks.yaml)

## Security Overview

**Purpose:**

With this card, we get:

* a quick overview of whether the house is secure overall (i.e., are all of the "secure items" in their secure state)
* quick access to various scenes that lock up, open up, etc.

**Relevant Items:**

* [Security Package](https://github.com/bachya/smart-home/blob/master/conf/home-assistant/conf/packages/security.yaml)
* [Security Manager App and Automations](https://github.com/bachya/smart-home/blob/master/conf/appdaemon/apps/security.py)

## Valuables

**Purpose:**

With this card, we get a quick view of where valuables are (home or away).

**Relevant Items:**

* [Valuables Package](https://github.com/bachya/smart-home/blob/master/conf/home-assistant/conf/packages/valuables.yaml)
* [Valuables Automations](https://github.com/bachya/smart-home/blob/master/conf/appdaemon/apps/valuables.py)