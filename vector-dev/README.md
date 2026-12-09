# Vector

[Vector](https://vector.dev) is a high-performance observability data pipeline. This app runs Vector as a Home Assistant OS service, collecting logs from the systemd journal and forwarding them to [VictoriaLogs](https://docs.victoriametrics.com/victorialogs/) or [Loki](https://grafana.com/oss/loki/) (including Grafana Cloud).

Optional transforms lowercase field names and rename the host field. For anything else, supply your own Vector configuration.

See the Documentation tab for all options.
