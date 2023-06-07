# Welcome to the npmGrafStats wiki!

This project analyzes the logs of the Nginx Proxy Manager and exports it to InfluxDB to be used in a Grafana Dashboard.

### Installation
1. [Requirements](https://github.com/smilebasti/npmGrafStats/wiki/Requirements)
2. npmGrafStats

Installation of 
* InfluxDBv2
* Grafana
* [GeoLite2-City.mmdb](https://github.com/smilebasti/npmGrafStats/wiki/GeoLite-update-installation) from Maxmind.com

version: '3'
services:
  geoipupdate:
    image: maxmindinc/geoipupdate
    environment:
      - GEOIPUPDATE_ACCOUNT_ID=<replace>
      - GEOIPUPDATE_LICENSE_KEY=<replace>
      - GEOIPUPDATE_EDITION_IDS=GeoLite2-City
      - GEOIPUPDATE_FREQUENCY=24
    volumes:
      - /home/docker/geolite:/usr/share/GeoIP
* Nginx Proxy Manager

A complete installation is available in the [docker-compose.yml](https://github.com/smilebasti/npmGrafStats/blob/main/docker-compose.yml) file (inclusive Portainer)