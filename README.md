# bart-display-ota

Update channel for the BART display firmware. The source repository is private;
this repo exists only to serve two things over public HTTPS, which is what the
device's compiled-in certificate bundle can verify:

- `manifest.json` — the version the device should be running, and where to get it
- release assets — the signed firmware images themselves

## manifest.json

```json
{"version":"1.0.1","url":"https://github.com/filbot/bart-display-ota/releases/download/v1.0.1/bart-display.bin"}
```

`ota_manager_check_and_update()` reads exactly two keys, `version` and `url`, with
a substring search rather than a real JSON parser, so keep the file to those two
and nothing else. The whole response must fit in a 512-byte buffer, the URL in
256 bytes, and it must be `https://`. A `size` field is not read.

The device updates only when `version` is strictly greater than its own, compared
as semver.

## Images

Assets are `build/bart-display.bin`, the **signed** image, never
`bart-display-unsigned.bin`. Every image must be signed with the same
`secure_boot_signing_key.pem` as the one before it: the running app checks an
incoming image against its own embedded public-key digest, so a different key
means no device already in the field can be updated again without a serial flash.

These binaries are public. They contain no credentials. WiFi settings live in NVS
on the device, not in the image, and the only compiled-in URLs are BART's own
public endpoints.

## Why images are served from `raw`, not from a release asset

`github.com` presents a certificate chaining to **Sectigo Public Server
Authentication CA DV E36**, which is not in the device's `CONFIG_MBEDTLS_
CERTIFICATE_BUNDLE_DEFAULT_CMN` bundle, so the TLS handshake fails before the
release redirect is ever followed:

```
esp_https_ota: Failed to open HTTP connection: ESP_FAIL
```

`raw.githubusercontent.com` and `release-assets.githubusercontent.com` both
chain to Let's Encrypt, which the CMN bundle does contain. Release assets are
still published for archival, but their `github.com/.../releases/download/...`
URL is unusable from the device: the redirect target is a time-limited signed
URL that expires within the hour, so it cannot be put in a manifest either.

Keep manifest `url` values on `raw.githubusercontent.com`. The alternative is
switching the firmware to the FULL certificate bundle, which costs about 40 KB
of flash.
