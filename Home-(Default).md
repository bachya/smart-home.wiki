# Home Assistant Tab: Home

[[ img/default.png ]]

# Purpose

This is the at-a-glance-screen for our Home Assistant. With it, we want key information and nothing else. To that end, it's made up of a few key cards:

* People
* Valuables
* Security Status
* Modes
* Climate

## People

**Purpose:**

With this card, we can quickly see where family members are. Two key features of these sensors:

* We utilize a more comprehensive set of presence values ([special thanks to Phil Hawthorne for the idea](https://philhawthorne.com/making-home-assistants-presence-detection-not-so-binary/)). In addition to the key values (`Home`, `Just Arrived`, `Just Left`, `Away`, and `Extended Away`), the sensors will show configured zones by name if we happen to be in them.
* The icon changes to a monochromatic version if the person isn't `Just Arrived` or `Home`.

**Relevant Items:**

* [Home Presence Package](https://github.com/bachya/smart-home/blob/master/home-assistant/settings/conf/packages/home_presence.yaml)
* [Presence Manager App](https://github.com/bachya/smart-home/blob/master/appdaemon/settings/apps/presence.py) (and [accompanying definition](https://github.com/bachya/smart-home/blob/master/appdaemon/settings/apps/presence.yaml))
* [OwnTracks Configuration](https://github.com/bachya/smart-home/blob/master/home-assistant/settings/conf/platforms/mosquitto.yaml)
* [UI](https://github.com/bachya/smart-home/blob/master/home-assistant/settings/ui-lovelace.yaml)

## Valuables

**Purpose:**

With this card, we get a quick view of where valuables are (home or away).

**Relevant Items:**

* [Valuables Package](https://github.com/bachya/smart-home/blob/master/home-assistant/settings/conf/packages/valuables.yaml)
* [Valuables Automations](https://github.com/bachya/smart-home/blob/master/appdaemon/settings/apps/valuables.py) (and [accompanying definition](https://github.com/bachya/smart-home/blob/master/appdaemon/settings/apps/valuables.yaml))
* [UI](https://github.com/bachya/smart-home/blob/master/home-assistant/settings/ui-lovelace.yaml)

## Security Status

**Purpose:**

With this card, we get:

* a quick overview of whether the house is secure overall (i.e., are all of the "secure items" in their secure state – are doors locked, is the garage door down, etc.)
* quick access to various scenes that lock up, open up, etc.

**Relevant Items:**

* [Security Package](https://github.com/bachya/smart-home/blob/master/home-assistant/settings/conf/packages/security.yaml)
* [Security Manager App and Automations](https://github.com/bachya/smart-home/blob/master/appdaemon/settings/apps/security.py) (and [accompanying definition](https://github.com/bachya/smart-home/blob/master/appdaemon/settings/apps/security.yaml))
* [UI](https://github.com/bachya/smart-home/blob/master/home-assistant/settings/ui-lovelace.yaml)

## Modes

**Purpose:**

In this card, we control several "modes" that our house can be in:

* Do Not Disturb: silences all notifications, regardless of their type
* Guest Mode: disables some automations that might be too much for our guests to handle
* Vacation Mode: takes care of various functions while we're on vacation (e.g., randomly cycling lights to make it appear as though we're home)

**Relevant Items:**

* [Modes Package](https://github.com/bachya/smart-home/blob/master/home-assistant/settings/conf/packages/modes.yaml)
* [Mode App](https://github.com/bachya/smart-home/blob/master/appdaemon/settings/apps/mode.py) (and [accompanying definition](https://github.com/bachya/smart-home/blob/master/appdaemon/settings/apps/modes.yaml))
* [UI](https://github.com/bachya/smart-home/blob/master/home-assistant/settings/ui-lovelace.yaml)

## Climate

**Purpose:**

With this card, we can see:

* Average temperature throughout the house
* Average humidity throughout the house
* Whether our Nest is in away mode or not (especially useful when we want to turn off away mode to heat/cool the house well before we get home)

**Relevant Items:**

* [Climate Package](https://github.com/bachya/smart-home/blob/master/home-assistant/settings/conf/packages/climate.yaml)
* [Climate Manager App and Automations](https://github.com/bachya/smart-home/blob/master/appdaemon/settings/apps/climate.py) (and [accompanying definition](https://github.com/bachya/smart-home/blob/master/appdaemon/settings/apps/climate.yaml))
* [UI](https://github.com/bachya/smart-home/blob/master/home-assistant/settings/ui-lovelace.yaml)