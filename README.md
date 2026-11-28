# Korie TV

Films and series from your own Jellyfin server, on Android TV, Google TV and the NVIDIA Shield —
the TV app that goes with [Korie Home](https://github.com/MightyX3N/Korie-Home).

Korie TV is built on [Jellyfin for Android TV](https://github.com/jellyfin/jellyfin-androidtv), the
official Jellyfin TV client, and keeps its player, remote navigation and server support. It
installs beside the official Jellyfin app (its own app ID, `io.github.mightyx3n.korietv`).

What you are watching and what is up next go to Android's own Continue Watching row and channels,
which Korie Home shows in its carousel.

## Install

Download `korie-tv.apk` from the [latest release](https://github.com/MightyX3N/Korie-TV/releases/latest),
or install it from Korie Home.

## Building

```
./gradlew assembleRelease
```

Releases are built by the workflow in `.github/workflows/release.yml` when `VERSION` changes, signed
with the repository secret `KORIE_KEYSTORE_B64`.

## Licence

Korie TV is licensed under the GNU General Public License, version 2 or later, as Jellyfin for Android
TV is: see [LICENSE](LICENSE). Jellyfin's copyright notices are kept in the source. Jellyfin is a
trademark of the Jellyfin project; Korie TV is not made or endorsed by the Jellyfin project.
