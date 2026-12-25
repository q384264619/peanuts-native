# Snipperclips (`0100704000B3A000`)

<!-- PEANUTS: a Peanuts Native profile and note (Banana Native has none for this title). -->

Base game 1.0.0 (`v0`), SDK 0.12.13, the launch-era SDK. SFB Games on Unity, IL2CPP, with FMOD, NVN.
Modules `main`, `subsdk0` (NintendoSDK_movie), `subsdk1` (libcurl), `subsdk2` (NVN) and `subsdk3`.
The shaders are Shader objects in the UnityFS bundles and `data.unity3d` under `Data/`.

**Status: plays on a Xiaomi 14 (Turnip "Gen8 V39-patched"), 2026-12-23.** Built from the player's own
base game: it boots, both players can be cut and shaped, and the runs after the two fixes below
reported no crash.

## What the port needed

- **SDK 0 is a version, not "unknown"** (`dm/host/loader.c`, `dm/host/dm.h`, `dm/gfx/nvn/hle_nvn.c`).
  The version string of a launch-era SDK has no "Nintendo" in front of it (`…Sdk_nnSdk-0_12_13-Release`),
  so the lookup found nothing and the game took every newer-SDK path: NVN API 55.15, the 0x40-byte
  `nv::MemoryInfo` written 32 bytes past the caller's 0x20-byte record. `dm_sdk_major()` now returns
  -1 for "no string" and 0 for that SDK, and a game at 0 gets NVN device API 52.32, the version its own
  loader compares against (`main+0x78c1e8`); with 53 it stops creating the graphics device and faults
  in `nnMain`. `DM_SDK_OLD()` covers 0 as well, so `NVNsampler` is zeroed to the 0x60-byte layout.
- **A Pro Controller standing in for two Joy-Con** (`dm/host/hle_hid.c`, `DM_PAD_TYPE`). The game takes
  a left and a right Joy-Con and nothing else: a Pro reported as a full-key controller leaves it with
  no controller at all. The type a player is presented as now follows a per-player value — `pro`
  (default), `dual`, `left`, `right` — chosen per game in the Controllers page and passed to the host
  as `DM_PAD_TYPE=left,right`. A single Joy-Con's buttons, its SL / SR (the Pro's face buttons) and
  its stick, which doubles as the D-pad, are reported as the game reads them.

## Open

- Two-player with real Joy-Con pairs, and the co-op levels past the first.
- The profile's memory values and the frame-rate rows: neither measured.
