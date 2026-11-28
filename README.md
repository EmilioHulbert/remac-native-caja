# REMAC Native Caja

Native RGBA desktop transparency and legacy background isolation
for the MATE Caja file manager.

![Upstream](https://img.shields.io/badge/Upstream-Caja%201.26.1-blue)
![Release](https://img.shields.io/badge/Release-REMAC%20V2-green)
![Platform](https://img.shields.io/badge/Platform-Linux-lightgrey)
![Display Server](https://img.shields.io/badge/Display-X11-orange)
![Language](https://img.shields.io/badge/Language-C-blue)

## Overview

REMAC Native Caja is an independently maintained derivative of
MATE Caja 1.26.1 that introduces optional native RGBA desktop
transparency.

The project was developed to enable external animated wallpaper
providers to render behind native Caja desktop icons without
requiring expensive desktop mirroring and pixel readback.

It preserves Caja's native desktop management, file management,
context menus and extension architecture.

## Features

- Optional native 32-bit RGBA desktop rendering.
- Compositor-aware transparency activation.
- Isolation of legacy desktop background rendering.
- Avoidance of conflicting root pixmap updates in transparent mode.
- Compatibility with external wallpaper providers.
- Native desktop icon management.
- Preservation of the conventional opaque desktop mode.
- Support for versioned, independent runtime deployment.
- Compatibility with eight tested Caja extension modules.

## Architecture

The modified Caja desktop uses an RGBA visual when native
transparency is explicitly enabled and a compositor is available.

Legacy background allocation, root surface updates and background
crossfade operations are bypassed in native transparent mode.

An external wallpaper provider can therefore render beneath the
Caja desktop window while Caja continues to manage desktop icons
and file interactions.

The reference integration uses a separately modified Fresco
wallpaper daemon with embedded mpv and VAAPI hardware decoding.

## Source modifications

The core implementation is concentrated in two source files:

| File | Responsibility |
| --- | --- |
| src/caja-desktop-window.c | Native RGBA visual selection and transparent desktop drawing |
| eel/eel-background.c | Legacy background isolation in native transparent mode |

## Performance

The following measurements were obtained on the reference
development system using REMAC Native Caja V2 together with
the modified Fresco V7 wallpaper daemon.

| Configuration | Average X11 response latency |
| --- | ---: |
| Legacy Fresco desktop mirror | 89.84 ms |
| Native MATE static wallpaper | 7.62 ms |
| Native Caja V2, final deployment | 8.52 ms |

Additional final deployment results:

- Average measured latency reduction: 90.52%.
- Correct window stacking: 436 of 436 observations.
- Maximum measured X11 response latency: 39.86 ms.
- Samples exceeding 50 ms: 0 of 277.
- Unexpected process restarts during stacking test: 0.
- Relocated runtime regression tests: 4 of 4 passed.
- Caja extension modules loaded: 8 of 8.

These are measurements from one reference system, not universal
performance guarantees.

The latency benchmark measures X11 query responsiveness rather
than video frame timing.

## Reference environment

- Linux: Parrot OS, MATE desktop.
- Display server: Xorg.
- Window manager: Marco with compositing enabled.
- Graphics: Intel HD Graphics 620.
- Display resolution: 1920x1080.
- Wallpaper decoding: VAAPI hardware acceleration.
- Upstream Caja version: 1.26.1.

## Building from source

Install the required compiler, Autotools and development
dependencies for your distribution.

Clone the repository:

```sh
git clone --recurse-submodules \
    https://github.com/EmilioHulbert/remac-native-caja.git

cd remac-native-caja

git submodule update --init --recursive
```

Generate the build configuration and compile:

```sh
NOCONFIGURE=1 ./autogen.sh

./configure --prefix=/usr --disable-static

make -j2
```

Distribution-specific dependency requirements may vary.

Do not overwrite a working system Caja installation without
first preparing an appropriate recovery procedure.

## Enabling native transparency

Native transparency is opt-in.

```sh
export CAJA_TRANSPARENT_DESKTOP=1
```

On Debian-based AMD64 systems, packaged extension modules may
require an explicit multiarch extension search path:

```sh
export CAJA_EXTENSION_DIRS=/usr/lib/x86_64-linux-gnu/caja/extensions-2.0
```

The custom Caja executable must be launched within an appropriate
composited X11 session.

An external wallpaper provider must be configured to render
beneath the Caja desktop window.

Simply enabling transparency does not independently provide
animated wallpaper playback.

## Release history

### REMAC V2

Legacy background isolation.

- Isolates legacy background allocation and root surface updates.
- Preserves the optional native RGBA desktop implementation.
- Resolves observed background-related failures in isolated testing.
- Verified with eight installed extension modules.
- Verified with a relocated production runtime.

Tag: remac-v2-rgba-background-isolation

### REMAC V1

Initial native RGBA desktop implementation.

- Optional native transparent desktop rendering.
- Compositor-aware RGBA visual selection.
- Transparent desktop background drawing.

Tag: remac-v1-native-rgba

## Project status

The V2 implementation has passed isolated regression testing,
production reboot verification and short-duration performance
and stacking benchmarks on the reference system.

Long-term stability, other desktop environments, additional
hardware configurations and individual extension operations
require further validation.

This is an independent experimental derivative, not an official
MATE Desktop release.

## Upstream and attribution

This project is based on MATE Caja 1.26.1.

Original upstream project:

https://github.com/mate-desktop/caja

All original copyright notices, contributor attribution and
applicable upstream licensing files are retained.

See AUTHORS, COPYING, COPYING.LIB and COPYING.EXTENSIONS
for the applicable attribution and licensing information.

## Maintainer

REMAC

https://github.com/EmilioHulbert

## Contributing

Bug reports, reproducible benchmarks, compatibility reports
and source-level improvements are welcome.

Please include the operating system, Caja version, compositor,
graphics hardware and relevant diagnostic information when
reporting a problem.
