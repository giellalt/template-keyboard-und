# Keyboards for __UNDEFINED__

[![GitHub issues](https://img.shields.io/github/issues-raw/giellalt/keyboard-__UND__)](https://github.com/giellalt/keyboard-__UND__/issues)
[![Build Status](https://github.com/giellalt/keyboard-__UND__/workflows/Build%20Keyboards/badge.svg)](https://github.com/giellalt/keyboard-__UND__/actions)
[![Doc Status](https://github.com/giellalt/keyboard-__UND__/workflows/Build%20Docs/badge.svg)](https://github.com/giellalt/keyboard-__UND__/actions)
[![License](https://img.shields.io/github/license/giellalt/keyboard-__UND__)](https://github.com/giellalt/keyboard-__UND__/blob/main/LICENSE)

This repository contains source files for
keyboards for the __UNDEFINED__ language. The code
is licensed under the __LICENSE__ license, and the license is
also detailed in the [LICENSE](LICENSE) file. The authors named
in the AUTHORS file are available for other licensing options.

Documentation:

- [Language specific documentation](https://giellalt.github.io/keyboard-__UND__)
- [Keyboard development](https://giellalt.github.io/keyboards/Overview.html)

The plan is to submit the layout definitions to [CLDR](https://cldr.unicode.org)
where they will become available for OS developers.

## Requirements

- Bash, Autoconf, Automake 1.11 or newer, and `make`
- [kbdgen](https://github.com/divvun/kbdgen)
- ImageMagick with `convert` on `PATH`

## Building desktop keyboards

In a fresh Git checkout, `./autogen.sh` generates `configure`.

```sh
./autogen.sh
./configure
make
```

The [Makefile](Makefile.am) runs the macOS, Windows and ChromeOS targets
by default. It does not currently generate X11 layouts for Linux.

### Building mobile keyboards

iOS, Android and ChromeOS keyboards have additional requirements, and are best
handled by the preconfigured CI/CD system in the GiellaLT infrastructure. If
you want to play on your own, please have a look at the
[`kbdgen` documentation](https://github.com/divvun/kbdgen).

##  Installation

Installation depends on the operating system. Here are brief instructions:

- __Windows:__ run the installer package created in `build/win/`, or use the [Divvun Manager](https://divvun.org)
- __macOS:__ run the installer package created in `build/mac/`, or use the [Divvun Manager](https://divvun.org)
- __iOS:__ some keyboards are in [our app](https://apps.apple.com/th/app/divvun-keyboards/id948386025).
- __Android:__ some keyboards are in [our app](https://play.google.com/store/apps/details?id=no.uit.giella.keyboards.Sami).
- __ChromeOS:__  some keyboards are in [our extension](https://chrome.google.com/webstore/detail/sami-keyboards/dnihbfekindancgddjehgonciaopmkbe)

## Contribution

🛠👍🎉 Help us get more keyboards in the hands of users by fork and PR on Github! 🎉👍🛠

Unless you explicitly state otherwise, any contribution intentionally submitted
for inclusion in the work by you shall be licensed as above, without any
additional terms or conditions.
