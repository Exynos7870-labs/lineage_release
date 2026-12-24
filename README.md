# Exynos7870-labs releases

Unofficial LineageOS builds for Samsung Galaxy devices with the Exynos 7870
SoC. The flashable zips are published under
[Releases](https://github.com/Exynos7870-labs/lineage_release/releases).

## Devices

| Device | Model | Current release line |
| :--- | :--- | :--- |
| `a3y17lte` | Galaxy A3 (2017) | LineageOS 24.0 |
| `j5y17lte` | Galaxy J5 (2017) | LineageOS 22.2 |

LineageOS 24.0 is based on Android 17 and is currently published for
`a3y17lte` only. Older LineageOS 22.2 / 20 / 18.1 builds are still available
in the release list.

## OTA updates

The builds use the LineageOS Updater. The OTA metadata is served from the
`24.0` branch for LineageOS 24.0 devices and from the `22.2` branch for
LineageOS 22.2 devices:

- a3y17lte (24.0): <https://raw.githubusercontent.com/Exynos7870-labs/lineage_release/24.0/a3y17lte.json>
- j5y17lte (22.2): <https://raw.githubusercontent.com/Exynos7870-labs/lineage_release/22.2/j5y17lte.json>

The `24.0` metadata is in the Updater v2 (`api/v2`) JSON format used by the
LineageOS 24.0 Updater; the `22.2` metadata uses the legacy v1 format.

Open **Settings → System → Updater** on the device. OTA updates only work
between builds signed with the same keys. Builds made with the public AOSP test
keys (including the early R1/R2 releases) require a one-time clean flash before
they can receive updates from the signed releases. Upgrading between major
LineageOS versions (for example 22.2 → 24.0) also requires a clean flash.

## Branch layout

| Branch | Purpose |
| :--- | :--- |
| `24.0` | Updater v2 JSON files served to LineageOS 24.0 devices. Do not edit these by hand. |
| `lineage-24.0` | Target branch for LineageOS 24.0 GitHub releases. |
| `22.2` | Updater v1 JSON files served to LineageOS 22.2 devices. Do not edit these by hand. |
| `lineage-22.2` | Target branch for LineageOS 22.2 GitHub releases. |
| `lineage-20` | Previous LineageOS 20 release line (default branch). |
| `lineage-18.1` | Previous LineageOS 18.1 release line. |

## Building from source

A complete guide is maintained in the build manifest repository:

**<https://github.com/samsungexynos7870/android_manifest_samsung_a3y17lte/blob/lineage-24.0/README.md>**

It covers the host packages and toolchain setup, `repo` initialization,
signing key generation with the FlominatorGD key template, the build command and
the output zip.

The published zips are signed with private Exynos7870-labs keys that are not
in any public repository. A self-built zip signed with your own keys requires a
clean flash and will not receive OTA updates from these releases.

## Reporting issues

Please use the [issue tracker](https://github.com/Exynos7870-labs/lineage_release/issues)
and include the device, build tag, kernel version and steps to reproduce.
