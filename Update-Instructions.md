The following is sectioned into the version changes.

Breaking changes are also listed in the [release notes](https://github.com/smilebasti/npmGrafStats/releases). All changes in the [changelog.md](https://github.com/smilebasti/npmGrafStats/blob/main/changelog.md)

## General Update
### docker-compose
```
docker pull smilebasti/npmgrafstats
docker-compose up -d
```

## Breaking changes
### v2.1.1+
* added environment variable to enable redirection logs (TRUE for Redirection and Proxy Logs, ONLY for Redirection Logs only and FALSE for only Proxy Logs.
* moved GeoLite2-City.mmdb location into the ./geolite/ directory
* Grafana Dashboard ID has changed to `18826`
