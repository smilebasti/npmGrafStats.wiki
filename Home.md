# Welcome to the npmGrafStats wiki!

This project analyzes the logs of the Nginx Proxy Manager and exports them to InfluxDB to be used in a Grafana Dashboard.

## NPMplus
This project also supports the NPM fork [NPMplus](https://github.com/ZoeyVid/NPMplus). The instructions here apply to NPMplus as well, the differences (log volume, image tag, root user, no redirection setting) are listed on the [NPMplus page](https://github.com/smilebasti/npmGrafStats/wiki/NPMplus). For the files see the [npmPlus-main Branch](https://github.com/smilebasti/npmGrafStats/tree/npmPlus-main).

## Installation
1. [Requirements](https://github.com/smilebasti/npmGrafStats/wiki/Requirements)
2. Install [npmGrafStats](https://github.com/smilebasti/npmGrafStats/wiki/Installation)
3. Set up the [Grafana Dashboard](https://github.com/smilebasti/npmGrafStats/wiki/Grafana-installation)

### Installation of
* [InfluxDBv2](https://github.com/smilebasti/npmGrafStats/wiki/InfluxDBv2-installation)
* [Grafana](https://github.com/smilebasti/npmGrafStats/wiki/Grafana-installation)
* [GeoLite2-City.mmdb](https://github.com/smilebasti/npmGrafStats/wiki/GeoIPupdate-installation) from Maxmind.com
* [Nginx Proxy Manager](https://github.com/smilebasti/npmGrafStats/wiki/NginxProxyManager-installation) or [NPMplus](https://github.com/smilebasti/npmGrafStats/wiki/NPMplus)

A complete installation example is available in the [docker-compose.yml](https://github.com/smilebasti/npmGrafStats/blob/main/docker-compose.yml) file (including NPM, npmGrafStats, InfluxDB, Grafana and GeoIPupdate).

## Update
See the [Update Instructions](https://github.com/smilebasti/npmGrafStats/wiki/Update-Instructions) and the information text of each release in [Releases](https://github.com/smilebasti/npmGrafStats/releases).

See [changelog.md](https://github.com/smilebasti/npmGrafStats/blob/main/changelog.md) for changes made.
