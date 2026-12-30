# FloatOS

A light system for old computers and tablets.

## [Go to the download page](https://antonissoro-boop.github.io/get-floatos/)

**[Try it in your browser](https://antonissoro-boop.github.io/get-floatos/try/)** without downloading anything.

You download FloatOS once. New versions install from inside it: **Settings, Updates**.

| For | File |
| --- | --- |
| Computers and laptops, from a USB stick | [floatos-amd64.iso](https://github.com/antonissoro-boop/get-floatos/releases/latest/download/floatos-amd64.iso) |
| Android tablets, as an app | [FloatOS.apk](docs/FloatOS.apk) |
| Tablets without Android | [Find your model](https://antonissoro-boop.github.io/get-floatos/), then read the [guide](docs/tablets.txt) |

FloatOS has been tested in pretend computers only, not on real ones yet.

## Making a new version

1. Change the files and raise `VER` in `index.html`.
2. Upload `index.html` and `usb.tar.gz`.
3. Actions, **Check FloatOS**: installs an update in a pretend computer and takes pictures (branch `check`).
4. Actions, **Publish an update**: puts the small update online. Every installed copy finds it.

**Build FloatOS** and **Build FloatOS for tablets** make the big files again. That is only needed when something
under FloatOS changes (raise the number in `usb/system/level` too), or to give new people a newer start.
