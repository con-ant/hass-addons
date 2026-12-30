# Changelog

All notable changes to this project will be documented in this file.

## [0.1.12-con.1] - 2026-12-30

### Security
- Redact RTSP userinfo, stream paths (`rtspAlias` tokens), and query strings from
  add-on logs in `discover_cameras.py` (H-4).
- Mask `monocle_token` in the HA UI (`password` schema) and write
  `/etc/monocle/monocle.token` and `/etc/monocle/monocle.json` atomically with
  mode `0600` in a `0700` directory (H-4).
- Drop unused `auth_api: true` and `hassio_api: true` permissions from
  `config.yaml`, and strip `SUPERVISOR_TOKEN`/`HASSIO_TOKEN` before launching
  `monocle-gateway` (M-12).
- Restrict UniFi Protect config-entry lookup to exact UniFi Protect domains and
  honor `verify_ssl` from the config entry (logging a warning when disabled)
  (M-13).
- Upgrade base image from EOL Alpine `3.20` to `3.13-alpine3.23` and verify
  `monocle-gateway` archive SHA-256 checksums at build time (M-14).

### Changed
- `camera_filters`: UniFi Protect cameras with no matching Home Assistant camera
  entity are now also filtered by `camera_filters` instead of bypassing it (M-13).
- Versioning: switched to `-con.N` fork suffix (`0.1.12-con.1`) to avoid colliding
  with upstream `0.1.13`. One-time note: because SemVer sorts `0.1.12-con.1`
  below `0.1.12`, Home Assistant's `update.auto_monocle_update` entity stays `off`
  on existing `0.1.12` installs (Supervisor's add-on page and `ha apps update`
  still detect the update via `!=`; subsequent `-con.2`+ bumps trigger the
  `update` entity normally).

## [0.1.12] - 2026-11-01

### Fixed
- Removed `startup: application`, `boot: auto` and `ingress: false` from `config.yaml`; all three restated the Supervisor's defaults
- `stream_quality` had no translation in any of the three languages, so the option rendered without a name or description in the Home Assistant UI. Found by the repository's new CI check, which now verifies every add-on's options against its schema and all of its translation files

## [0.1.11] - 2026-01-14

### Fixed
- UniFi Protect: Query NVR API directly to get correct `rtspAlias` stream tokens
- RTSP URLs now use proper format: `rtsps://NVR:7441/rtspAlias` (no auth in URL needed)
- Fallback to MAC-based URLs if API query fails

## [0.1.10] - 2026-01-14

### Fixed
- UniFi Protect: Include authentication in RTSP URLs (username:password from HA config)
- Credentials are URL-encoded to handle special characters

## [0.1.9] - 2026-01-14

### Added
- `stream_quality` option: choose between "high", "medium", or "low" resolution streams

### Fixed
- Read config entries and entity registry from HA storage files (API doesn't expose sensitive data)
- UniFi Protect: Extract camera MAC addresses from entity registry unique_ids
- UniFi Protect: Construct proper RTSP URLs with format `rtsps://NVR:7441/MAC?channel=N`
- Use device names from device registry (pretty names like "Gourmet", "Entrada central")
- Improved matching logic using entity_id instead of fuzzy name matching

## [0.1.7] - 2026-01-14

### Added
- Multi-method auto-discovery for RTSP URLs:
  1. go2rtc streams (HA built-in or standalone)
  2. UniFi Protect integration (query config entries + device registry)
  3. Camera entity attributes (stream_source, rtsp_url, etc.)
- Query HA config entries API for UniFi Protect NVR IP
- Query HA device registry for camera IDs
- Construct RTSP URLs from NVR IP + camera IDs

## [0.1.5] - 2026-01-14

### Fixed
- Write token to monocle.token file (required by gateway)
- Remove token from JSON config and logs (security)
- Don't print config file to logs

## [0.1.4] - 2026-01-14

### Fixed
- Use bashio for proper HA add-on integration (fixes SUPERVISOR_TOKEN issue)
- Auto-restart Monocle Gateway when camera config changes (hash-based detection)

## [0.1.3] - 2026-01-14

### Fixed
- Use pip to install requests (Alpine py3-requests is for Python 3.12, base image has 3.13)

## [0.1.2] - 2026-01-14

### Fixed
- Remove --strip-components=1 from tar (tarball has no subdirectory)

## [0.1.1] - 2026-01-14

### Fixed
- Fixed Monocle Gateway download URL (use alpine-x64/alpine-arm64 builds)

## [0.1.0] - 2026-01-14

### Added
- Initial release
- Auto-discover cameras from Home Assistant
- Support for UniFi Protect cameras
- Support for generic camera integration
- Periodic camera list refresh
- Camera name filters
- Monocle Gateway integration
