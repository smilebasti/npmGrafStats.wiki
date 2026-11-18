The following is sectioned into the version changes.

Breaking changes are also listed in the [release notes](https://github.com/smilebasti/npmGrafStats/releases). All changes are in the [changelog.md](https://github.com/smilebasti/npmGrafStats/blob/main/changelog.md) ([NPMplus changelog](https://github.com/smilebasti/npmGrafStats/blob/npmPlus-main/changelog.md)).

## General Update
### docker compose
Run in the directory of your `docker-compose.yml` (`npmgraf` is the service name used in the example):
```
docker compose pull npmgraf
docker compose up -d npmgraf
```
### docker run
Pull the new image (`docker pull smilebasti/npmgrafstats:latest`), then remove and recreate the container with the same command as before.

### Image tags
* `latest` / `plus-latest`: newest release
* `v4` / `plus-v4`: newest release of a major version (no breaking changes inside a major version)
* `v4.1.0` / `plus-v4.1.0`: a fixed version
* `-rc` tags (e.g. `v4.2.0-rc1`) are release candidates for testing, `latest` is not moved by them

### Grafana dashboard update
See the [release notes](https://github.com/smilebasti/npmGrafStats/releases) if the dashboard got updated.

If yes, delete the old one and import the new one from the repository or use the Grafana ID `18826` (with filter) or `24693` (no filter) and use the same data source as before.

## Version notes
### v4.1.0 / plus-v4.1.0
* No breaking changes.
* New optional variable `ABUSEIP_CACHE_TTL_HOURS` (default 48, same as before).
* New proxy hosts are picked up within 60 seconds without a restart.
* NPM (not NPMplus): requests from `127.0.0.1` are now classified as internal, so they only show up with `INTERNAL_LOGS=TRUE`.
### v4.0.0
* Complete rewrite in Python. No changes to environment variables, volumes, measurements or the Grafana dashboards.
* The AbuseIPDB cache moves from `abuseip_cache.json` to SQLite (`abuseip_cache.db`) automatically on the first start; the old file is renamed to `abuseip_cache.json.migrated`.
### plus-v4.1.0 (first final NPMplus v4 release)
Changes compared to plus-v3:
* The container runs as root, because NPMplus keeps its logs in a root-only directory.
* `REDIRECTION_LOGS` is ignored: NPMplus writes all requests into one log.
* The `Target` tag/field is written as `-` (NPMplus does not log the upstream IP).
* See the [NPMplus page](https://github.com/smilebasti/npmGrafStats/wiki/NPMplus) for the log volume.

## Breaking changes
### v2.3.0+
* InfluxDB now saves Latitude and Longitude as latitude and longitude. This will ease future dashboard development. You won't be able to see old data points on the map in the new Dashboard and the other way round. (if you want to see the old data in the world map duplicate the query in the map panel in Grafana and set one of them to Latitude and Longitude)
* The Data source InfluxDB in Grafana now needs a default bucket (set to npmgrafstats to continue) This adds more possibilities in the future in InfluxDB #14
### v2.1.1+
* added environment variable to enable redirection logs (TRUE for Redirection and Proxy Logs, ONLY for Redirection Logs only and FALSE for only Proxy Logs.
* moved GeoLite2-City.mmdb location into the ./geolite/ directory
* Grafana Dashboard ID has changed to `18826`
