# Redox ARMv7 OrbUtils porting notes

This document tracks the work required to validate OrbUtils on Redox ARMv7-A /
AArch32, initially targeting the Allwinner H3 / Cortex-A7 Orange Pi One.

## Project scope

OrbUtils contains desktop applications that use OrbClient and other UI
backends. The launcher, login, and background applications interact more
directly with Orbital than cross-platform applications such as the SDL-backed
tools. These paths must be checked independently.

## Porting and validation checklist

- Compile the workspace and each relevant binary for the Redox ARMv7 target.
- Verify `libredox`, `redox_event`, `redox_syscall`, OrbClient, and any Slint
  OrbClient backend dependencies on AArch32.
- Test the direct Orbital applications: `launcher`, `orblogin`, and
  `background`.
- Test cross-platform applications separately; an SDL2 or host `winit`
  backend does not validate the Redox Orbital backend.
- Verify input, window creation, image/icon paths, display scaling, and startup
  ordering in the ARMv7 desktop session.
- Load the launcher start-button artwork from
  `/usr/share/icons/places/start-here.svg`, provided by `danimesq/orbdata`.
- Reuse the existing `load_icon_svg()` / `resvg` path so the source remains
  vector-based and is rasterized in memory for OrbClient.

## Status

**Not yet validated for Redox ARMv7.** The existence of cross-platform
backends does not establish that the Redox-specific desktop applications work
on AArch32.
