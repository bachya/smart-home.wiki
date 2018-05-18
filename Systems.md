# Home Assistant Tab: Systems

[[ img/systems.png ]]

# Purpose

This tab provides a holistic look at the various software/hardware systems I want to monitor. It contains several cards:

* Battery Levels
* Links
* Network Speed
* Pi-hole
* Raspberry Pis
* Versions

## Battery Levels

**Purpose:**

This card shows battery levels that I want to monitor (with underlying automations notifying me when they go below a certain level). Easy peesy!

**Relevant Items:**

* [Systems Package](https://github.com/bachya/smart-home/blob/master/conf/home-assistant/conf/packages/systems.yaml)
* [Systems Automations](https://github.com/bachya/smart-home/blob/master/conf/appdaemon/apps/systems.py)

## Links

**Purpose:**

This card contains links to several system configuration webpages that I want to easily access.

**Relevant Items:**

* [Weblinks](https://github.com/bachya/smart-home/blob/master/conf/home-assistant/conf/weblinks.yaml)

## Network Speed

**Purpose:**

This card contains information to help me make sure I'm getting the speed my ISP claims I am. I also track the number of days before the SSL certificate protecting my Home Assistant instance expires

**Relevant Items:**

* [HASS Automations](https://github.com/bachya/smart-home/blob/master/conf/appdaemon/apps/hass.py)
* [Systems Package](https://github.com/bachya/smart-home/blob/master/conf/home-assistant/conf/packages/systems.yaml)
* [Systems Automations](https://github.com/bachya/smart-home/blob/master/conf/appdaemon/apps/systems.py)

## Pi-hole

**Purpose:**

This card contains information about how many ads Pi-hole is slaying across my network.

**Relevant Items:**

* [Systems Package](https://github.com/bachya/smart-home/blob/master/conf/home-assistant/conf/packages/systems.yaml)
* [Systems Automations](https://github.com/bachya/smart-home/blob/master/conf/appdaemon/apps/systems.py)

## Raspberry Pis

**Purpose:**

[Each Raspberry Pi in my network](Hardware) gets its own card. With each, we can see uptime, disk and memory usage, temperature, and can control the on/off state of the various Docker containers on that host.

**Relevant Items:**

* [Systems Package](https://github.com/bachya/smart-home/blob/master/conf/home-assistant/conf/packages/systems.yaml)
* [Systems Automations](https://github.com/bachya/smart-home/blob/master/conf/appdaemon/apps/systems.py)

## Versions

**Purpose:**

I use these sensors to monitor the:

* currently installed version
* highest available version

...of software I care about.

**Relevant Items:**

* [HASS Automations](https://github.com/bachya/smart-home/blob/master/conf/appdaemon/apps/hass.py)
* [Systems Package](https://github.com/bachya/smart-home/blob/master/conf/home-assistant/conf/packages/systems.yaml)
* [Systems Automations](https://github.com/bachya/smart-home/blob/master/conf/appdaemon/apps/systems.py)