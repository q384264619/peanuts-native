# Moving Out 2 (`010065D018172000`)

<!-- PEANUTS: a Peanuts Native profile and note (Banana Native has none for this title). -->

Update 5.0.0 (`v327680`), SDK 14.3.1. Unity 2021.3.16f1, IL2CPP, NVN. Modules `main`, `subsdk0`
and `sdk`. The add-on content `010065D018173001` comes with the `.nup`, which then holds the update
and the add-on only, since the update replaces the base game's content. The shader split read 6,986
shaders from the update's RomFS (UnityFS bundles and `data.unity3d`) and 11 from `main`.

**Status: builds; no device run reported yet.** The tables are the split's, from the version above.

## What the port needed

`dm/tools/patch_nso.py`: an indirect branch at the end of a function is read as a tail call, and this
game's `main+0xd29e68` is an interface dispatch whose `br x18` is followed by `udf #0`, the padding a
dispatch block carries: `ldr x18, [x0]; ldrh w17, [x17, #0x50]; add x17, x18, x17, lsl #4; ldp x18,
x17, [x17, #0x138]; br x18; udf #0`. A block ending in traps is now accepted like a function's last
word (`tail_call_at_end()`, `tail_call()`), and the last write of `x18` may be the `ldp` that brings
it with another register. No table base is formed, so nothing is relocated: the entry's values are
method pointers, which the rewriter leaves alone.

## Open

- A device run: boot, the first level, split-screen two-player.
- The frame rate rows and the memory values, neither measured yet.
