## 0.12.0

- Bump vector to 0.64.0 ([release notes](https://vector.dev/releases/0.64.0/))
- Options are documented on the app's Documentation tab
- Build the image without the deprecated `build.yaml` and label it as an app

Generated configs need no changes. If you use a config override, check these:

- `healthcheck: false` and `acknowledgements: true` no longer load. Write `healthcheck: { enabled: false }` and `acknowledgements: { enabled: true }`.
- `acknowledgements` on a source (e.g. `journald`) is no longer accepted. Set it on the sinks instead.
- The `opentelemetry` sink's nested `protocol: { type: http, ... }` block is deprecated. Use `protocol: http` with `uri` at the sink level.

## 0.11.0

- Bump vector to 0.63.0 ([release notes](https://vector.dev/releases/0.63.0/))
- Update hassio-addons base image to v9.6.0
- Use map type `app_config` instead of `addon_config`, which Supervisor 2026.07.1 and later flag as legacy ([#8](https://github.com/twiebe/hassos-addons/issues/8)). Needs Supervisor 2026.07.1 or later.

Generated configs need no changes. If you use a config override, check these:

- VRL on metric events: `.gauge`, `.counter` and so on now return an object with the value instead of null. This changes `exists()`, `encode_json(.)`, `keys(.)` and `unnest`.
- `syslog` source in UDP mode now drops datagrams over `max_length`.
- `native_json` codec writes a new format that older Vector versions cannot read. Upgrade consumers first.
- Sink `acknowledgements` now override the global setting.

## 0.10.0

- Bump vector to 0.62.0 ([release notes](https://vector.dev/releases/0.62.0/))

## 0.9.0

- Bump vector to 0.61.0 ([release notes](https://vector.dev/releases/0.61.0/))
- Update hassio-addons base image to v9.5.2

Generated configs need no changes. If you use a config override, check these:

- `vector` sink: endpoints without a scheme now use `https`. Set `http://` explicitly for plaintext.
- VRL: `to_unix_timestamp` with `unit: "nanoseconds"` now needs error handling, or Vector won't start.
- Ignored config fields now log a deprecation warning. A future Vector release will reject them.

## 0.8.0

- Bump vector to 0.60.0
- Update hassio-addons base image to v9.5.1

## 0.7.0

- Bump vector to 0.59.0

## 0.6.0

- Bump vector to 0.58.0
- Removed `dangerously_allow_unconfined_template_resolution` again, as 0.58.0 no longer requires it for dynamic labels. No config or behaviour change
  for users.
- **Breaking:** Sink endpoint URLs now require an explicit `http://` or `https://` scheme - the addon fails to start with an error in the log if the scheme is missing. A scheme-less endpoint was previously accepted (though the documentation already called for a full URL); Vector 0.58 changed the assumed default from `http://` to `https://`, so the addon now rejects the ambiguous form instead of silently picking a scheme.

## 0.5.0

- Bump vector to 0.57.0
- Enable `dangerously_allow_unconfined_template_resolution` to preserve loki labeling

## 0.4.0

- Bump vector to 0.56.0
- Accept both relative and absolute paths as `override_config_path`
- Be clearer on where to put `vector.yaml` for advanced configuration. The previous default value of `/config/vector.yaml` was misleading. ([#12](https://github.com/twiebe/hassos-addons-vector/issues/12))

## 0.3.0

- Bump vector to 0.55.0

## 0.2.0

- Bump vector to 0.54.0

## 0.1.0

- Initial release supporting VictoriaLogs and Loki
