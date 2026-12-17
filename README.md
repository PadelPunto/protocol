# Padel Punto – protocol

How Padel Punto devices talk to each other over Bluetooth LE. Every Padel Punto app and device
speaks this protocol, so a new watch, a clicker or another app only has to follow
[`PROTOCOL.md`](PROTOCOL.md) to work with the rest.

| Repository | Role |
| --- | --- |
| [watch-zepp](https://github.com/PadelPunto/watch-zepp) | Padel Punto for Zepp OS (Amazfit): counts and **sends** the score |
| [app-android](https://github.com/PadelPunto/app-android) | Padel Punto Panel for Android: **shows** the score big on a tablet |

## Rules

- **The watch counts, everything else shows.** The score is only kept on the watch; if another device is
  gone, the watch carries on as normal.
- **One version number** (`v`, see `PROTOCOL.md`). Adding a field that older devices
  can ignore keeps the version; anything that older devices would misread raises it.
- A change to the protocol comes here first, then into the apps.

Using Padel Punto rather than building for it? Guides and downloads are on the website: **[padelpunto.github.io](https://padelpunto.github.io)**.

The history of `PROTOCOL.md` before it moved here (November 2026) comes from the app-android repository.

## License

GPL-3.0-or-later, see [LICENSE](LICENSE).
