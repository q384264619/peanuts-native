# Brothers: A Tale of Two Sons (`01000D500D08A000`)

<!-- PEANUTS: a Peanuts Native profile and note (Banana Native has none for this title). -->

Update 2.0.0 (`v131072`) over the base game, SDK 6.4.0. Starbreeze's Unreal Engine 3 (package
version 864) on NVN. Modules `main`, `subsdk0` (GLSLC, NVN's runtime shader compiler), `subsdk1`
(NintendoSDK_movie) and `sdk`. The RomFS is `P13/CookedSwitch`: 174 `.xxx` UE3 packages, 3.4 GB, and
`Textures.tfc` beside them; the shaders are the packages' cooked shader maps (982: pixel 564,
vertex 418), loose and inside the packages. Three GLSL sources in `main` are compiled by the game
itself through `glslcCompile` and are not captured yet.

**Status: plays on a Xiaomi 14 (Turnip "Gen8 V39-patched", Vulkan 1.4.367), 2026-12-24.** Built from
the player's own base game and update with the profile below, it starts into the game and plays; the
run had sound, both brothers moved from one controller and no crash was reported. One player drives
both brothers, as on the console: the game is single player.

## What the port needed

`dm/tools/patch_nso.py`: the rewriter's copy recognizer, `check_before_copy()`, took the `cmp` that
sets the copy's length only when it sits directly before the `b.hi`. This game's `main+0x50733c`
holds a store between them (`cmp w3, #4; str w6, [x18]; b.hi`), a store keeping the flags, so the
recognizer stopped and the pack could not be made. Up to four `st*` instructions are now read
through, and only there: every other form still has to fail before the relaxed one is tried.

## Open

- The three run-time GLSLC shaders (`DM_GLSLC_CAPTURE`): a build without them has no program for the
  draws that use them.
- A longer run than the first minutes, and the second half of the game.
