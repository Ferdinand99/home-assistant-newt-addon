# Changelog

## 🔹 Version 2.5.0-stable1 - (19.12.2026)
- Bumped Pangolin CLI to 0.24.3 after the beta observation (since 11.12.2026)

## 🔹 Version 2.1.0-stable1 - (27.11.2026)
- Bumped Pangolin CLI to 0.23.0 after the beta observation (since 20.11.2026)

## 🔹 Version 2.0.0-stable1 - (14.11.2026)
- Switched from the standalone Newt binary to the official Pangolin CLI 0.21.0 (pangolin-cli up site), which embeds Newt. It has been running on the beta channel for at least 7 days (since 07.11.2026)
- No configuration change is needed: the options (PANGOLIN_ENDPOINT, NEWT_ID, NEWT_SECRET) and custom_env_vars work as before. The add-on passes the credentials to the CLI as SITE_ID/SITE_SECRET and as NEWT_ID/NEWT_SECRET
- SITE_ID and SITE_SECRET are now protected and cannot be overridden via custom_env_vars
- The add-on version starts a new 2.x line, because the CLI's own version (0.x) is lower than Newt's 1.x and Home Assistant would not offer the update. The pinned CLI version is in the Dockerfile and in this changelog
- Stable still has AppArmor disabled and shows NEWT_SECRET as a plain text field
- Added an optional Pangolin blueprint: put a `blueprint.yaml` in the add-on's own config folder (`/addon_configs/<id>_newt/`) and it is applied every time the add-on connects (issue #42). The add-on now has its own config folder (`map: addon_config`); without a `blueprint.yaml` in it, nothing changes. A `BLUEPRINT_FILE` set via `custom_env_vars` still takes precedence

## 🔹 Version 1.19.0-stable1 - (25.10.2026)
- Bumped newt to v.1.19.0 after stable beta

## 🔹 Version 1.18.1-stable1 - (07.10.2026)
- Bumped newt to v.1.18.1 after stable beta

## 🔹 Version 1.17.0-stable1 - (21.09.2026)
- Bumped newt to v.1.17.0 after stable beta

## 🔹 Version 1.16.0-stable2 - (16.09.2026)
- Promoted hardening from the beta channel, observed there since 28.08.2026:
  - Fixed health reporting: removed the shell watchdog that kept overwriting Newt's own health file, so the add-on now reports unhealthy when the tunnel is actually down
  - Fixed armhf builds to download the ARMv6 binary instead of the ARMv7 one
  - SHA256 checksums are now pinned and verified; builds fail instead of silently skipping verification
  - Blocked PATH, HOME, LD_*, HEALTH_FILE and the configured credentials from being overridden via custom_env_vars
  - Shutdown is no longer delayed by up to 5 seconds during the reconnect pause
- Removed full_access, map: config:rw and hassio_api: true — none of these are needed to run Newt
- Added a url field linking to the repository on the add-on store card

## 🔹 Version 1.16.0-stable1 - (28.08.2026)
- Bumped newt to v.1.16.0 after stable beta

## 🔹 Version 1.15.0-stable1 - (23.07.2026)
- Bumped newt to v.1.15.0 after stable beta

## 🔹 Version 1.14.0-stable1 - (06.07.2026)
- Bumped newt to v.1.14.0 after stable beta

## 🔹 Version 1.13.0-stable1 - (27.06.2026)
- Bumped newt to v.1.13.0 after stable beta

## 🔹 Version 1.12.5-stable1 - (14.05.2026)
- Bumped newt to v.1.12.5 after stable beta

## 🔹 Version 1.12.3-stable1 - (08.05.2026)
- Bumped newt to v.1.12.3 after stable beta

## 🔹 Version 1.11.0-stable2 - (29.04.2026)
- Updated Dockerfile to use BUILD_ARCH for architecture detection and added SHA256 checks for downloaded binaries.

## 🔹 Version 1.11.0-stable1 - (10.04.2026)
- Bumped newt to v.1.11.0 after stable Beta

## 🔹 Version 1.10.4-stable1 - (04.04.2026)
- Bumped newt to v.1.10.4 after stable Beta

## 🔹 Version 1.10.3-stable1 - (17.03.2026)
- Change update version format to mach beta branch

## 🔹 Version 1.10.3.13 - (17.03.2026)
- Reverted Security Rating to address host system compatibility issues
- Added full_access: true to ensure proper network tunneling performance

## 🔹 Version 1.10.3.12 - (17.03.2026)
Fixed
- Installation and Visibility: Resolved an issue where the add-on would disappear from the Add-on Store or fail to install due to AppArmor validation errors.

Removed
- AppArmor Support: Temporarily removed apparmor: true from config.yaml.
- Custom Security Profile: Deleted apparmor.txt to prevent "exit status 1" errors during the loading and unloading of the security profile.

Technical Notes
- Environment Compatibility: The removal was necessary because the host system's Linux kernel does not have AppArmor enabled or lacks the required kernel parameters (apparmor=1 security=apparmor).
- Stability: This change reverts the Security Rating to 2 to ensure the add-on is compatible with a wider range of Home Assistant installations, specifically those running on unsupported or custom OS environments.

## 🔹 Version 1.10.3.2 - (17.03.2026)
- Small changes to make AppArmor work

## 🔹 Version 1.10.3.1 - (17.03.2026)
- Testing AppArmor profile for a more secure addon

## 🔹 Version 1.10.3 - (17.03.2026)
- Bumped Newt to version 1.10.3

## 🔹 Version 1.10.2 - (16.03.2026)
- Small changes in run.sh file
- Updated newt version to 1.10.2

## 🔹 Version 1.10.1.1 - (16.03.2026)
- Added healtcheck variable

## 🔹 Version 1.10.1 - (09.03.2026)
- Reverted Newt to 1.10.1 since fosrl removed the 1.10.2 release, causing a issue updating this add-on to 1.10.2

## 🔹 Version 1.10.2 - (07.03.2026)
- Updated newt to 1.10.2

## 🔹 Version 1.10.1 - (28.02.2026)
- Updated newt to 1.10.1

## 🔹 Version 1.10.0 - (23.02.2026)
- Updated newt to 1.10.0

## 🔹 Version 1.9.1.1 - (19.02.2026)
- Reverted to newt 1.9.0 as 1.9.1 wasn't released yet and therefore giving an error

## 🔹 Version 1.9.1 - (19.02.2026)
- Updated newt to 1.9.1

## 🔹 Version 1.9.0 - (23.01.2026)
- Updated newt to 1.9.0

## 🔹 Version 1.8.1 - (24.12.2025)
- Updated newt version to 1.8.1
- chore(nix): add nix hash update automation by @water-sucks in #217
- Fix health check leaking socket binds

## 🔹 Version 1.8.0 - (23.12.2025)
- Updated newt version to 1.8.0 to support the new Pangolin update
- Port firewalling for Private Resources by @oschwartz10612 in #203
- Support ICMP test requests for clients by @oschwartz10612 in #208
- fix(nix): use correct hash for vendored deps by @water-sucks in #199
- feat(build): parallelize go-build-release and github actions with matrix by @water-sucks in #200

## 🔹 Version 1.7.0 - (12.12.2025)
- Updated newt version to 1.7.0 to support the new Pangolin update

## 🔹 Version 1.6.0.1 - (31.10.2025)
- Added a possible fix to the Newt version bug in the Pangolin Dashboard

## 🔹 Version 1.6.0 - (30.10.2025)
- Bumped addon version to match newt version
- Updated timestamp in chanelog to match local format

## 🔹 Version 1.4.9 - (2025-10-28)
- Updated NEWT to version 1.6.0

## 🔹 Version 1.4.8 - (2025-10-09)
- Updated NEWT to version 1.5.2

## 🔹 Version 1.4.7 - (2025-09-30)
- Added support for custom environment variables (PR Contribution by @r3nor)

## 🔹 Version 1.4.6 - (2025-09-29)
- Updated NEWT to version 1.5.1

## 🔹 Version 1.4.5 - (2025-09-18)
- Updated NEWT to version 1.5.0

## 🔹 Version 1.4.4 - (2025-09-02)
- Updated NEWT to version 1.4.4

## 🔹 Version 1.4.3 - (2025-09-02)
- Updated NEWT to version 1.4.3

## 🔹 Version 1.4.2 - (2025-08-23)
- Updated NEWT to version 1.4.2

## 🔹 Version 1.4.1 - (2025-08-17)
- Updated NEWT to version 1.4.1

## 🔹 Version 1.4.0 - (2025-07-30)
- Updated NEWT to version 1.4.0

## 🔹 Version 1.3.9 - (2025-07-19)
- Small changes to fix ping issue. Added - NET_RAW in config.json

## 🔹 Version 1.3.8 - (2025-07-19)
- Updated newt version to 1.3.4

## 🔹 Version 1.3.7 - (2025-07-14)
- Updated newt version to 1.3.2

## 🔹 Version 1.3.6 - (2025-07-12)
- Updated newt version to 1.3.1

## 🔹 Version 1.3.5 - (2025-07-11)
- Updated newt version to 1.3.0

## 🔹 Version 1.3.4 - (2025-06-08)
- Updated newt version to 1.2.1

## 🔹 Version 1.3.4 - (2025-06-08)
- Updated newt version to 1.2.1

## 🔹 Version 1.3.3 - (2025-05-21)
- First automated changelog post to Discord!
- Version Bump

## 🔹 Version 1.3.2 - (2025-05-18)
- Added add-on icon

## 🔹 Version 1.3.1 - (2025-04-07)
- Updated newt to release 1.1.3

## 🔹 Version 1.3.0 - (2025-04-06)
- Made changes to run.sh. Should allow the addon to reconnect after loosing connection to Pangolin

## 🔹 Version 1.2.9 - (2025-03-22)
- Updated newt to release 1.1.2

## 🔹 Version 1.2.6 - (2025-03-15)
- Updated newt to release 1.1.1

## 🔹 Version 1.2.5 - (2025-03-08)
- Added built in Home Assistant Changelog support

## 🔹 Version 1.2.4 - (2025-03-08)
- Fixed architecture detection for downloading the correct Newt binary
- Improved logging for missing dependencies
- Added automatic retries if the download fails

## 🔹 Version 1.2.3 - (2025-03-07)
- Switched to GitHub API for downloading the latest Newt version
- Removed hardcoded version numbers from the Dockerfile

## 🔹 Version 1.2.4 - (2025-03-06)
- Fixed issue where configuration was not loading from UI
- Added support for environment variables
