# Home Assistant Tab: Automation Controls

[[ img/automation-controls-new.png ]]

# Purpose

This tab displays a series of "constraints": toggle-able switches that allow me to turn various automations on and off at will. By tying most of my automations to a constraint, I'm able to easily activate/deactivate them based on desire, "mode" change (e.g., turning on "Vacation Mode"), and more.

Constraints can be defined for an entire automation or feature by feature. More on that to come!

**Relevant Items:**

* [A list of all feature constraints](https://github.com/bachya/smart-home/blob/master/home-assistant/settings/conf/input-booleans/feature-constraints.yaml) – note that this file is generated through [`bin/constraints`](https://github.com/bachya/smart-home/blob/master/bin/constraints)
* Example: check out [the constraints listed in the `cameras` AppDaemon package](https://github.com/bachya/smart-home/blob/master/appdaemon/settings/apps/cameras.yaml)
* [The `Feature` object](https://github.com/bachya/smart-home/blob/master/appdaemon/settings/apps/automation.py)
* [UI](https://github.com/bachya/smart-home/blob/master/home-assistant/settings/ui-lovelace.yaml)