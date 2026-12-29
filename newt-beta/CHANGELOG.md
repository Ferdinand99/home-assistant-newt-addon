# Changelog

## 🔹 Version 2.6.0-beta1 - (29.12.2026)
- Bumped Pangolin CLI to 0.25.0

## 🔹 Version 2.5.0-beta1 - (11.12.2026)
- Bumped Pangolin CLI to 0.24.3

## 🔹 Version 2.4.0-beta1 - (10.12.2026)
- Bumped Pangolin CLI to 0.24.2

## 🔹 Version 2.3.0-beta1 - (09.12.2026)
- Bumped Pangolin CLI to 0.24.1

## 🔹 Version 2.2.0-beta1 - (08.12.2026)
- Bumped Pangolin CLI to 0.24.0

## 🔹 Version 2.1.0-beta1 - (20.11.2026)
- Bumped Pangolin CLI to 0.23.0

## 🔹 Version 2.0.0-beta3 - (19.11.2026)
- Bumped Pangolin CLI to 0.22.0

## 🔹 Version 2.0.0-beta2 - (12.11.2026)
- Added an optional Pangolin blueprint: put a `blueprint.yaml` in the add-on's own config folder (`/addon_configs/<id>_newt-beta/`) and it is applied every time the add-on connects (issue #42)
- The add-on now has its own config folder (`map: addon_config`); without a `blueprint.yaml` in it, nothing changes
- A `BLUEPRINT_FILE` set via `custom_env_vars` still takes precedence
- AppArmor profile now allows reading `/config`

## 🔹 Version 2.0.0-beta1 - (07.11.2026)
- Switched from the standalone Newt binary to the official Pangolin CLI 0.21.0 (`pangolin-cli up site`), which embeds Newt (see issue #38)
- Option names are unchanged (`NEWT_ID`, `NEWT_SECRET`): the add-on passes them to the CLI as both `SITE_ID`/`SITE_SECRET` and `NEWT_ID`/`NEWT_SECRET`
- `SITE_ID` and `SITE_SECRET` are now protected and cannot be overridden via `custom_env_vars`
- AppArmor profile now allows `/usr/bin/pangolin-cli` instead of `/usr/bin/newt`
- The add-on version no longer follows the Newt version: it starts a new `2.x` line because the CLI's own version (0.21.0) is lower than 1.20.0 and Home Assistant would not offer the update. The pinned CLI version is in the Dockerfile and the changelog
- To roll back, install the stable **Newt Add-on** with the same options

## 🔹 Version 1.20.0-beta1 - (03.11.2026)
- Bumped newt to 1.20.0

## 🔹 Version 1.19.0-beta1 - (20.10.2026)
- Bumped newt to 1.19.0

## 🔹 Version 1.18.1-beta1 - (02.10.2026)
- Bumped newt to 1.18.1

## 🔹 Version 1.18.0-beta1 - (29.09.2026)
- Bumped newt to 1.18.0

## 🔹 Version 1.17.0-beta3 - (16.09.2026)
- Mask NEWT_SECRET in the configuration UI (schema type changed from `str` to `password`)

## 🔹 Version 1.17.0-beta2 - (16.09.2026)
- Update SHA256 checksums in Dockerfile

## 🔹 Version 1.17.0-beta1 - (16.09.2026)
- Bumped newt to 1.17.0

## 🔹 Version 1.16.0-beta2 - (28.08.2026)
- Fixed health reporting: removed the shell watchdog that kept overwriting Newt's own health file, so the add-on now reports unhealthy when the tunnel is actually down
- Fixed armhf builds to download the ARMv6 binary instead of the ARMv7 one
- SHA256 checksums are now pinned and verified; builds fail instead of silently skipping verification
- Blocked PATH, HOME, LD_*, HEALTH_FILE and the configured credentials from being overridden via custom_env_vars
- Shutdown is no longer delayed by up to 5 seconds during the reconnect pause
- AppArmor: allow /dev/net/tun for native WireGuard interface mode

## 🔹 Version 1.16.0-beta1 - (26.08.2026)
- Bumped newt to 1.16.0

## 🔹 Version 1.15.0-beta1 - (19.07.2026)
- Bumped newt to 1.15.0

## 🔹 Version 1.14.0-beta1 - (02.07.2026)
- Bumped newt to 1.14.0

## 🔹 Version 1.13.0-beta1 - (14.06.2026)
- Bumped newt to 1.13.0

## 🔹 Version 1.12.5-beta1 - (09.05.2026)
- Bumped newt to 1.12.5

## 🔹 Version 1.12.4-beta1 - (08.05.2026)
- Bumped newt to 1.12.4

## 🔹 Version 1.12.3-beta1 - (01.05.2026)
- Bumped newt version to 1.12.3

## 🔹 Version 1.12.2-beta2 - (29.04.2026)
- Fixed an issue where the add-on would download the wrong architecture binary during cross-compilation by implementing Home Assistant's native `BUILD_ARCH` variable
- Fixed build crashes caused by GitHub DNS resolution timeouts in Alpine Linux (`Could not resolve host: github.com`)
- Fixed `sha256sum` checksum validation failing due to strict spacing requirements

## 🔹 Version 1.12.2-beta1 - (29.04.2026)
- Updated newt version to 1.12.2 (https://github.com/fosrl/newt/releases/tag/1.12.2)

## 🔹 Version 1.12.0-beta1 - (28.04.2026)
- Updated newt version to 1.12.0 (https://github.com/fosrl/newt/releases/tag/1.12.0)

## 🔹 Version 1.11.0-beta1 - (04.04.2026)
- Updated newt version to 1.11.0 (https://github.com/fosrl/newt/releases/tag/1.11.0)

## 🔹 Version 1.10.4-beta1 - (29.03.2026)
- Updated newt version to 1.10.4 (https://github.com/fosrl/newt/releases/tag/1.10.4)

## 🔹 Version 1.10.3-beta9 - (17.03.2026)
- Reduced startup log noise by pre-creating HEALTH_FILE before launching Newt

## 🔹 Version 1.10.3-beta8 - (17.03.2026)
- Set HOME and XDG_CONFIG_HOME to /data paths so Newt no longer attempts to write under /root/.config
- Updated AppArmor profile to allow Newt config persistence under /data

## 🔹 Version 1.10.3-beta7 - (17.03.2026)
- Fixed AppArmor profile to allow /bin/busybox execution used by /bin/rm on Alpine-based images

## 🔹 Version 1.10.3-beta6 - (17.03.2026)
- Fixed AppArmor profile to allow /bin/rm execution required by health file cleanup in run.sh

## 🔹 Version 1.10.3-beta5 - (17.03.2026)
- Fixed AppArmor profile to allow /usr/bin/jq execution required by run.sh

## 🔹 Version 1.10.3-beta4 - (17.03.2026)
- Fixed AppArmor profile to allow /usr/bin/env and bash interpreter execution used by run.sh

## 🔹 Version 1.10.3-beta3 - (17.03.2026)
- Testing to see if AppArmor works

## 🔹 Version 1.10.3-beta2 - (17.03.2026)
- Removed full_access to reduce privileged host exposure and improve add-on security posture
- Disabled hassio_api access since it is not required by the runtime script
- Hardened custom environment variable validation in run.sh
- Redacted sensitive runtime values from logs to prevent secret leakage
- Hardened binary download flags in Dockerfile with enforced HTTPS/TLS and retries
- Added a hardened AppArmor profile file for opt-in use on AppArmor-capable hosts
- Reduced runtime package footprint by removing build-only curl after download
- Added optional per-architecture SHA256 verification build args for Newt binaries
- Added graceful signal handling in run.sh for cleaner Home Assistant stop/restart behavior
