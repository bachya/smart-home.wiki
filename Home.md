# Aaron's Smart Home ⭐

[[ img/default.png ]]

This repository contains (almost) everything needed to run my smart home. I
make the details freely available in the hope that other home automation
enthusiasts might find value.

I use an Intel NUC i5 with the following apps running as Docker containers:

* [Home Assistant](http://home-assistant.io): the primary home automation software
* [Amazon Dash](https://github.com/Nekmo/amazon-dash): a service allowing Amazon Dash buttons to interact with the system
* [AppDaemon](https://appdaemon.readthedocs.io/en/latest/): Home Assistant-friendly automation in pure Python
* [Glances](https://nicolargo.github.io/glances/): system monitoring and stats
* [Grafana](https://grafana.com/): data visualization and analytics
* [ha-dockermon](https://github.com/philhawthorne/ha-dockermon): RESTful services to interact with Docker containers
* iBeacon: a container that allows my hub to act as an iBeacon for presence detection
* [Mosquitto](https://mosquitto.org/): an MQTT broker for fast, friendly service communication
* [NGINX](https://www.nginx.com/): a fast, secure web server behind which the other services live

# Contact

Questions? Please reach out as needed! I'm available on [Twitter](https://twitter.com/bachya)
and on the [Home Assistant Discord instance](https://discordapp.com/channels/330944238910963714/330990195199442944).
