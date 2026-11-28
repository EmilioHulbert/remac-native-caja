# REMAC Native Caja Controllers

Runtime management utilities for the REMAC Native Caja
and Fresco integration on MATE/X11.

## Components

| Controller | Purpose |
|---|---|
| wallpaper-switch | Static and animated wallpaper management |
| caja-switch | Versioned Caja runtime selection |
| caja-transparent | Native Caja runtime launcher |
| fresco-switch | Fresco binary version selection, if installed |

## Wallpaper Switch V1.1.0

Supported commands:

    wallpaper-switch static
    wallpaper-switch animated
    wallpaper-switch toggle
    wallpaper-switch status
    wallpaper-switch --version

Features:

- Native 24-bit opaque desktop mode.
- Native 32-bit RGBA transparent desktop mode.
- Fresco daemon lifecycle management.
- Persistent login autostart synchronization.
- Atomic TOML configuration updates.
- Configuration validation.
- Concurrent execution protection using flock.
- File descriptor inheritance isolation.
- Caja restart and desktop-depth verification.
- Partial automatic recovery on activation failure.

## Caja runtime management

    caja-switch status
    caja-switch v1
    caja-switch v2

The versioned runtime is deployed under:

    /opt/remac/caja/

## Requirements

- Linux with MATE and X11.
- Marco compositing for transparent desktop mode.
- REMAC Native Caja V2.
- REMAC Native Fresco V7.
- Bash.
- Python 3.11 or newer.
- wmctrl.
- xwininfo.
- procps.
- util-linux.
- systemd user session.

## Validation status

Runtime switching, persistent configuration synchronization,
autostart generation and lock availability have been verified
on the development machine.

Reboot acceptance tests for Wallpaper Switch V1.1.0 remain pending.

## Deployment notice

These controllers currently reflect the original development
environment. They are not yet a universal installation package.

Review runtime paths and dependencies before installing them
on another machine.

Concurrent configuration changes through the Fresco GUI
are not covered by the controller's execution lock.
