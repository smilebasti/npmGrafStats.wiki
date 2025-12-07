## Installation Requirements
Supported architectures: amd64

Following Software is needed to use npmGrafStats:
* [Nginx Proxy Manager](https://github.com/smilebasti/npmGrafStats/wiki/NginxProxyManager-installation) 
* Docker (for better management docker compose)
* [InfluxDBv2](https://github.com/smilebasti/npmGrafStats/wiki/InfluxDBv2-installation) (if you are using v1 check Branch [Influx-v1](https://github.com/smilebasti/npmGrafStats/tree/influx-v1). NOT maintained! only basics!)
* [Grafana](https://github.com/smilebasti/npmGrafStats/wiki/Grafana-installation)
* [GeoLite2-City.mmdb](https://github.com/smilebasti/npmGrafStats/wiki/GeoIPupdate-installation) from MaxMind

Optional add-on:
* GeoLite2-ASN.mmdb from MaxMind: see [wiki/GeoIPupdate-installation](https://github.com/smilebasti/npmGrafStats/wiki/GeoIPupdate-installation)
* AbuseIpDB Api key from [abuseipdb.com](https://www.abuseipdb.com/)

### Next Step: start [npmGrafStats installation](https://github.com/smilebasti/npmGrafStats/wiki/Installation)

For a complete installation example see [docker-compose.yml](https://github.com/smilebasti/npmGrafStats/blob/main/docker-compose.yml) file.