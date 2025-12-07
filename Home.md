# Welcome to the npmGrafStats wiki!

This project analyzes the logs of the Nginx Proxy Manager and exports it to InfluxDB to be used in a Grafana Dashboard.

## NpmPlus
This Project also supports the NPM fork npmPlus. The following instructions are also valid for npmPlus. For the specific files see the [npmPlus-main Branch](https://github.com/smilebasti/npmGrafStats/tree/npmPlus-main)!

## Installation
1. [Requirements](https://github.com/smilebasti/npmGrafStats/wiki/Requirements)
2. Install [npmGrafStats](https://github.com/smilebasti/npmGrafStats/wiki/Installation)
3. Set up the [Grafana Dashboard](https://github.com/smilebasti/npmGrafStats/wiki/Grafana-installation)

### Installation of 
* [InfluxDBv2](https://github.com/smilebasti/npmGrafStats/wiki/InfluxDBv2-installation)
* [Grafana](https://github.com/smilebasti/npmGrafStats/wiki/Grafana-installation)
* [GeoLite2-City.mmdb](https://github.com/smilebasti/npmGrafStats/wiki/GeoLite-update-installation) from Maxmind.com
* [Nginx Proxy Manager](https://github.com/smilebasti/npmGrafStats/wiki/NginxProxyManager-installation)

A complete installation example is available in the [docker-compose.yml](https://github.com/smilebasti/npmGrafStats/blob/main/docker-compose.yml) file (including NPM, npmGrafStats, InfluxDB, Grafana, GeoIPupdate and Portainer).

## Update
For instructions see each Release information text in [Releases](https://github.com/smilebasti/npmGrafStats/releases).

See [changelog.md](https://github.com/smilebasti/npmGrafStats/blob/main/changelog.md) for changes made.