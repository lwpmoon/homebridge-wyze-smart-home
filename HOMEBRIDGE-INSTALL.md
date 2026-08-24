# Install this fork on Homebridge

`v2-security` is upstream `2.0.0` (camera HomeKit line) plus the unpublished
security follow-up. It is **not** a release and **not** submitted upstream.

TLS pinning is **not** in this branch — it stays in
[jfarmer08/wyze-api#52](https://github.com/jfarmer08/wyze-api/pull/52).
If Homebridge is on Node 24 you may still see
`UNABLE_TO_GET_ISSUER_CERT_LOCALLY` talking to `api.wyzecam.com`.

The plugin pulls the library from `github:lwpmoon/wyze-api#v2-security`
because `wyze-api@2.0.0-beta.3` is not on npm. Git must be available on
the Homebridge host.

## Homebridge UI

1. Plugins → **⋯** (three dots) → **Install from GitHub** / **Install from URL**
2. Paste: `lwpmoon/homebridge-wyze-smart-home#v2-security`
3. Restart Homebridge

If a stable `homebridge-wyze-smart-home` is already installed, remove it
first (or overwrite it with this GitHub install) so you are not running
two copies.

## CLI

```bash
sudo hb-service add github:lwpmoon/homebridge-wyze-smart-home#v2-security
```

Or inside the Homebridge config-ui terminal / Docker exec:

```bash
npm install --save github:lwpmoon/homebridge-wyze-smart-home#v2-security
```

Requires Node `^18.20.4 || ^20.15.1 || ^22 || ^24` and Homebridge `^1.6 || ^2`.

## After install

Existing `config.json` / `secretsFile` should keep working. First launch
after 2.0 may migrate cameras from bridged to external accessories — you
re-pair those in the Home app.

Token files under Homebridge persist (`wyze-<uuid>.json`) are rewritten
mode `0600` on the next successful persist.

## Rollback

Uninstall this GitHub build and reinstall `homebridge-wyze-smart-home`
from npm (`latest` or `@beta`).
