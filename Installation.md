This guides you through the installation of npmGrafStats.

A complete installation example is available with the [docker-compose.yml](https://github.com/smilebasti/npmGrafStats/blob/main/docker-compose.yml) file.

This instruction presumes that your working directory is `/home/docker`.

Using **NPMplus**? Follow this page and check the differences on the [NPMplus page](https://github.com/smilebasti/npmGrafStats/wiki/NPMplus).

## Pre setup
See the [requirements page](https://github.com/smilebasti/npmGrafStats/wiki/Requirements) for what you will need!
1. Create an InfluxDB organization called `npmgrafstats`
2. Create a bucket called `npmgrafstats` and an API token with write access to the bucket
3. Get your GeoLite2-City.mmdb from the [geoipupdate container](https://github.com/smilebasti/npmGrafStats/wiki/GeoIPupdate-installation) or download it from MaxMind manually to the `/home/docker/geolite` directory

Supported architectures: `amd64`, `arm/v7` and `arm64`. See Docker Hub [Tags](https://hub.docker.com/r/smilebasti/npmgrafstats/tags).

The image is also available on the GitHub registry: `ghcr.io/smilebasti/npmgrafstats:latest`.

## Docker container command
```
docker run --name npmgraf -d --restart unless-stopped \
  -v /home/docker/nginx-proxy-manager/data/logs:/logs \
  -v /home/docker/geolite:/geolite \
  -v /home/docker/npmgraf_data:/data \
  -e INFLUX_HOST=http://<replace>:8086 \
  -e INFLUX_BUCKET=npmgrafstats \
  -e INFLUX_ORG=npmgrafstats \
  -e INFLUX_TOKEN=<replace> \
  -e REDIRECTION_LOGS=FALSE \
  -e INTERNAL_LOGS=FALSE \
  -e MONITORING_LOGS=FALSE \
  smilebasti/npmgrafstats:latest
```
Optional: add `-e ABUSEIP_KEY=<key>` (and `-e ABUSEIP_CACHE_TTL_HOURS=<hours>`) for AbuseIPDB scores. Comments are not allowed between the lines of the command, see the table below for all variables.

## Docker Compose
A complete installation example is available with the [docker-compose.yml](https://github.com/smilebasti/npmGrafStats/blob/main/docker-compose.yml) file.

## Environment variables
| Variable | Default | Description |
|---|---|---|
| `INFLUX_HOST` | `http://influxdb:8086` | InfluxDB v2 URL (use the host IP if InfluxDB is not in the same compose network) |
| `INFLUX_BUCKET` | `npmgrafstats` | InfluxDB bucket |
| `INFLUX_ORG` | `npmgrafstats` | InfluxDB organization |
| `INFLUX_TOKEN` | – | **required**, or put it into `./npmgraf_data/influxdb-token.txt` |
| `REDIRECTION_LOGS` | `FALSE` | `TRUE` = reverse-proxy and redirection logs, `ONLY` = only redirection logs, `FALSE` = only reverse-proxy logs (not used for NPMplus) |
| `INTERNAL_LOGS` | `FALSE` | also save requests from internal IPs (RFC1918, loopback, link-local, your own external IP) |
| `MONITORING_LOGS` | `FALSE` | also save requests from IPs listed in `./npmgraf_data/monitoringips.txt` |
| `ABUSEIP_KEY` | – | optional AbuseIPDB API key, or put it into `./npmgraf_data/abuseipdb-key.txt` |
| `ABUSEIP_CACHE_TTL_HOURS` | `48` | how long an AbuseIPDB result is cached per IP, in hours (decimals allowed, e.g. `0.5`). Higher values save API requests |
| `LOG_LEVEL` | `INFO` | `DEBUG`, `INFO`, `WARNING` or `ERROR` |
| `VERBOSE_LOGGING` | `FALSE` | log every processed request |

## Set your credentials, variables and directories
4. Set `REDIRECTION_LOGS` to `TRUE` for reverse-proxy and redirection logs, to `ONLY` for only redirection logs and `FALSE` for only reverse-proxy logs
5. Optional: set `INTERNAL_LOGS` and `MONITORING_LOGS` to `TRUE` if wanted. Read below!
6. Optional but recommended if you monitor your domains with external services: create `monitoringips.txt` in the mounted `npmgraf_data` directory and fill it with the IPs of Uptimerobot, Hetrixtools or similar services (one IP or CIDR range like `1.2.3.0/24` per line, lines starting with `#` are ignored). These IPs are then excluded from the normal statistics.
7. Set your InfluxDB token or add it to `./npmgraf_data/influxdb-token.txt`
8. Optional: set `ABUSEIP_KEY` or add it to `./npmgraf_data/abuseipdb-key.txt`. This adds an abuse score for each IP from [abuseipdb.com](https://www.abuseipdb.com/). If the daily limit is reached, lookups pause until it resets and the score is written as 0 meanwhile.
9. Run the docker command or start the docker compose stack with the adjusted settings

New proxy hosts created in NPM are picked up automatically within 60 seconds, no restart needed.

### INTERNAL_LOGS and MONITORING_LOGS
This is optional. With `INTERNAL_LOGS` and `MONITORING_LOGS` enabled you gather many more data points, especially if your domains are monitored every minute. The old shell version (before v4) could not keep up with this on bigger setups (45 domains, all monitored). Since v4 (Python rewrite) logs are processed much faster, but your InfluxDB will still grow faster. Check in Grafana that new requests show up within about a minute.

## Grafana
See [Grafana Installation](https://github.com/smilebasti/npmGrafStats/wiki/Grafana-installation) on how to set up the data source and the dashboard to display the gathered logs.
