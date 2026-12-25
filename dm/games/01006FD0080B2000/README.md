# Overcooked! 2 (`01006FD0080B2000`)

<!-- PEANUTS: a Peanuts Native profile and note (Banana Native has none for this title). -->

Update 1.0.17 (`v1114112`), SDK 5.5.0. Unity 2017.4.8f1, IL2CPP, NVN. Modules `main`, `subsdk0` and
`sdk`. The add-on content `01006FD0080B3001` to `01006FD0080B3005` comes with the `.nup`. The shader
split read 14,507 shaders from the UnityFS bundles and `data.unity3d` under `Data/`.

**Status: plays on a Xiaomi 14 (Turnip "Gen8 V39-patched"), 2026-12-24.** Built and installed from the
shared test build, it starts into the game and plays; nothing was reported from the run.

## Memory

The first start asked for `SetHeapSize 0xc9400000` with `0x4600000` of modules, more than the app pool
holds (`0xcd500000`), and the game took the pool minus the 64 MB of used memory it was told about,
ignoring its own modules: the heap fell to 31 MB and it aborted on a `0x60000` request. The profile
sets `mem_used 0x5000000`, which leaves the modules room, as Luigi's Mansion 3 (the same `0x4600000`
of modules) does; the region is 1.5 GB more than the heap the game asks for.

## Open

- A longer run, four-player and online play, and the add-on content.
- The frame rate rows: none are in the profile yet.
