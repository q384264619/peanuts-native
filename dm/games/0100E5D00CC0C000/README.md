# Unravel TWO (`0100E5D00CC0C000`)

<!-- PEANUTS: a Peanuts Native profile and note (Banana Native has none for this title). -->

Update 1.0.1 (`v65536`), SDK 6.4.0. EA's Frostbite on NVN, modules `main`, `subsdk0` and `sdk`. The
shader split reads 2 of the 620 control sections of `/NVNKits/Data.kit.0`: this Frostbite build's kit
layout is not read yet, so the PC-side tables are a stub and the game's shaders come from a device
capture (`DM_NVN_SHDUMP`) instead. The run below left 158 shader pairs, which made 160 rows against
the profile's 156-row table.

**Status: plays on a Xiaomi 14 (Turnip "Gen8 V39-patched"), 2026-12-24**, from a build whose shaders
came from the device dump. Several minutes of play with sound and control. Some objects beside the
character are not drawn: their shaders were not part of that dump.

## What the port needed

- **A dump beside the game's files, merged with the app's** (`android/.../PackService.java`). A run
  saves where its own `DM_NVN_SHDUMP` says, which may be a folder next to the game rather than the
  app's `nvn_shdump`; both are read and their `.ctl` / `.code` pairs copied into one folder the split
  is pointed at, and the log line says what each folder held. The game folder is the player's own
  (`j.dump()`), never a path written into the code.
- **A split with more shaders than the table is not a reason to stop.** With nothing missing, rows the
  dump contributed that the table does not list are extras, not another version's files: the split is
  kept and the log names them. Before, every run stopped and asked for **Try anyway**, which built the
  same game.
- **An NVN object that is not a buffer is answered, not dereferenced** (`dm/gfx/nvn/hle_nvn.c`). This
  game hands `nvnBufferGetAddress` an object that is not one of its initialized buffers: its pool word
  held `0x20`, so the host read `pool->mem` at `0x28` and the process died. A buffer is used only when
  its magic, its pool and the pool's magic and storage are all right; otherwise the address is 0 and
  the object, its words and the caller's module + offset are logged (three times).
- **The vi NULL out-pointer guards** (`dm/gfx/hle_vi.c`): an out pointer that is NULL returns an error
  instead of faulting.

## Open

- The kit layout of this Frostbite build (`/NVNKits/Data.kit.0`), so the PC-side split can make the
  tables without a device run.
- A dump that covers the objects missed above: the picture's missing pieces are the shaders the run
  had not drawn yet.
- The frame rate rows and the memory values: neither measured.
