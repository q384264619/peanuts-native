# Biped (`010067E01198A000`)

<!-- PEANUTS: a Peanuts Native profile and note (Banana Native has none for this title). -->

Update 4.0.0 (`v262144`) over the base game, SDK 17.5.4. NEXT Studio's Biped on Unity 2022.3.20f1,
IL2CPP, NVN. Modules `main`, `subsdk0` (NintendoSDK_movie) and `sdk`. `Data` holds 141 files
(2.28 GB): `resources.assets` and the UnityFS bundles the shaders are in. `Data/StreamingAssets`
holds 505 files (1.02 GB): `.wem` / `.bnk` audio, `.webm` movies, `.lua` / `.json` tables. The shaders
are Unity Shader objects in the bundles and `resources.assets` (62,597: pixel 31,281, vertex 31,277,
compute 38), plus 11 GLSLC outputs in `main`, which Unity's player takes whole.

**Status: starts on a Xiaomi 14 (Turnip "Gen8 V39-patched"), 2026-12-25.** Installed from the shared
test build, the library lists it as **Ready** and it starts; under a minute was played and nothing
was reported. Two players share one screen, one character each.

## Open

- A real run: the first level, two controllers, the frame rate.
- The memory values: the survey's guess, not measured by a heap run.
