npmGrafStats also works with the NPM fork [NPMplus](https://github.com/ZoeyVid/NPMplus). The files for it are in the [npmPlus-main Branch](https://github.com/smilebasti/npmGrafStats/tree/npmPlus-main), a complete example is in its [docker-compose.yml](https://github.com/smilebasti/npmGrafStats/blob/npmPlus-main/docker-compose.yml).

Follow the normal [Installation](https://github.com/smilebasti/npmGrafStats/wiki/Installation) with these differences:

| | Nginx Proxy Manager | NPMplus |
|---|---|---|
| Image tag | `smilebasti/npmgrafstats:latest` | `smilebasti/npmgrafstats:plus-latest` |
| Log volume | NPM `data/logs` → `/logs` | NPMplus `data/nginx` → `/nginx` (with NPMplus data in `/opt/npmplus`: `/opt/npmplus/nginx:/nginx`) |
| Log files | one file per host: `proxy-host-*_access.log`, `redirection-host-*_access.log` | one combined `access.log` for all hosts (`data/nginx/access.log` is a link to `data/nginx/logs/access.log`) |
| `REDIRECTION_LOGS` | `TRUE` / `FALSE` / `ONLY` | ignored: NPMplus writes proxy and redirection requests into one log |
| `Target` (upstream IP) | IP from the NPM log | always `-` (NPMplus does not log it) |
| Container user | non-root `appuser` | root (NPMplus keeps its logs in a root-only directory) |

Required NPMplus setting: `LOGROTATE=true` (see the compose example). Without it NPMplus writes **no** access log at all (`access_log off`). With it, the log is rotated daily (copytruncate, `LOGROTATIONS` old files are kept), which npmGrafStats handles automatically.

NPMplus' own healthcheck requests (user agent `NPMplus/healthcheck`) are skipped.

All other [environment variables](https://github.com/smilebasti/npmGrafStats/wiki/Installation#environment-variables), InfluxDB, GeoIP and Grafana setup are the same.
