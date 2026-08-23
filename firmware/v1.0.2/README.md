# 1.0.2 was a deliberately broken rollback-test image, and the binary is gone

The image is removed on purpose. It was signed with the production key, so it
would install on any device on this channel, and it can never complete a fetch.
A signed brick sitting on a public update channel is not worth the convenience
of not rebuilding it.

Rebuild it from `rollback-test-1.0.2` (1f9204e) in the private source repo if
the test needs repeating.

## What the test proved, 22 Aug 2026

1.0.2 installed over 1.0.1, booted from `ota_0`, and reported pending
verification. Every fetch then failed against TEST-NET-1, so
`ota_manager_confirm_firmware()` was never reached. At 23 minutes of uptime the
main loop logged `OTA validation timeout` and restarted, and the bootloader
brought `ota_1` back up running 1.0.1. No serial console, no button, no
intervention.
