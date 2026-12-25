# PS5 Payloads Mirror

This repository contains an automated mirror of useful payloads for the PlayStation 5.

## Available Payloads

<!-- PAYLOADS_START -->
| Payload | Version | Description | Last Updated | Source | Download |
| --- | --- | --- | --- | --- | --- |
| **nexHEN** | `v1.50` | Homebrew enabler for PS4 and PS5 with toolbox, plugins and more | `2026-12-25` | [Source](https://github.com/ItsJokerZz/nexHEN/releases) | [Download](https://github.com/Shad0w80/ps5-payloads-mirror/releases/download/payloads-mirror/nexHEN_v1.50.elf) |
| **gt7patcher** | `0.41` | Patches and tweaks for Gran Turismo 7 on jailbroken PS5 | `2026-11-22` | [Source](https://github.com/jimnastic89/gt7patcher/releases) | [Download](https://github.com/Shad0w80/ps5-payloads-mirror/releases/download/payloads-mirror/gt7patcher_0.41.elf) |
<!-- PAYLOADS_END -->

## Support & Suggestions

If you have suggestions for a new payload to be added or if there's an important issue with some payload, please report them in the [Issues section](https://github.com/itsPLK/ps5-payloads-mirror/issues/new).

## Catalog schema & icons

`payloads.json` provides the legacy bare array format for compatibility with older tooling.
`payloads_v2.json` provides the newer catalog schema containing repository metadata (`name` and `icons_url: "icons.json"`).
Payloads reference an `icon_key`; `icons.json` maps those keys to base64 PNG,
JPEG or SVG data URIs under its `icons` object. Keys are content hashes, so
identical images share one entry. Images stay below 12,288 characters and remain
compatible with PS5 WebKit. `set_icon.py` and `add_payload.py` publish the image
data before saving the catalog reference. Updating payload releases preserves
these references. Payload Manager caches icon catalogs separately for seven days.
