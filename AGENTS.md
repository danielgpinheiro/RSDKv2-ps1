# AGENTS.md — RSDKv2-ps1 (Sonic Nexus on PlayStation)

Operating manual for this repo. The workspace-level rules are in `../AGENTS.md`, the
knowledge base is `../docs/` (start at `../docs/README.md`).

## What this is
RSDKv2-Decompilation (Retro Engine v2, Sonic Nexus 2008) ported to the PS1 with
**psyqo** (C++20) on branch `ps1`. Remotes: `origin` = upstream (read-only for us),
`fork` = `github.com/danielgpinheiro/RSDKv2-ps1` (push here).

## First checks (every session)
- `git status` / `git log --oneline -10`: uncommitted work may belong to another agent.
- Build switches are make variables only (`BOOT=SSZ`, `MEMCARD_TEST=1`). Default build boots naturally (NIntro);
  `make BOOT=SSZ` (after `touch RSDKv2/main.cpp`) forces SSZ Act 1 for the harness.
  Pad 1 (psyqo `AdvancedPad`) drives the game; tests inject input with GDB
  (`g_ps1PadTestMask`) or through the real pad path (`tools/pad.lua`, see `../docs/21` §6b).
- `../nugget` is plain upstream (`4b125c1b` as of 2026-10-16; the allocator comes from `psyqo/alloc.h`, `daa4c66`);
  the port must not depend on nugget changes (CD streaming lives in `ps1/cdrom_stream.*`, the make-rule fix is in
  our `Makefile`).
- State: the port is done (emulator); PSone fixes `e25c71f` (`../docs/31`), never tested on a console. The disc
  boots `NEXUS.EXE` (`87aebc3`, `tools/disc/build_disc.py` `EXE_NAME`; `../docs/29` §14).
- Open items: the CD pending-action recovery (`../docs/40`) and the MDEC-in CHCR bit-24 wait (`../docs/41`) are not
  ported; the harness emulator scripts below need their own instance; a real console test.
- Current state + maps: `../docs/20-rsdkv2-ps1-port-state.md` (2026-09-24 snapshot + update block). Review history:
  `../docs/26-port-review-findings.md`. Phases: `../docs/12-rsdkv2-port-plan.md`.

## Build / run / debug (details: `../docs/21-build-and-asset-runbook.md`)
```bash
make -j8                                   # rsdkv2.ps-exe, rsdkv2.elf, rsdkv2.map (natural boot)
mipsel-none-elf-size rsdkv2.elf            # must fit retail 2 MB
make atlas audio                           # build-time assets (after data/script changes)
make disc                                  # mkpsxiso -> build/game.bin + build/game.cue (MODE2, XA)
                                           #   files in load order (tools/disc/load_order.txt), PC sources
                                           #   left off, then tools/disc/verify_disc.py (EDC/ECC, license, files)
make dist                                  # build/dist/SonicNexus-PS1.bin/.cue + SHA256SUMS (normal build only)
tools/load_profile.sh ssz|natural LOG      # per-load / per-file CD request profile (--order regenerates the layout)
timeout 60 /Applications/PCSX-Redux.app/Contents/MacOS/PCSX-Redux -2mb -run -fastboot -portable DIR \
  -iso build/game.cue -exe rsdkv2.ps-exe -stdout -logfile /tmp/rsdkv2.log & PID=$!   # ... kill $PID
# GDB: add -interpreter -debugger -gdb -gdb-port N (your instance's port), then
# tools/gdbw --batch -x verify.gdb   (the script's exact "target remote localhost:N" goes through tools/gdbrelay.py)
```
Emulator rules (2026-10-16): the stock PCSX-Redux app with the stock console (`-2mb`), on a portable settings dir and
GDB / web ports of this port's own, muted (`SPU.Mute` in its `pcsx.json`), launched from bash scripts; `pgrep` first,
kill only the PID you started. Nexus has no assigned instance yet: create one like `../RSDKv3-ps1/tools/redux_env.sh`
(Sonic CD 3338, Sonic 2 3342, Sonic 1 3343 and Mania 3333 are taken). DuckStation (SCPH-101) is allowed when no other
session runs it (never a second instance; `../docs/13`). Homebrew gdb 18.1 can't attach to PCSX-Redux directly
("invalid remote ptid: p1.t1"): always go through `tools/gdbw`; at `detach` "Remote doesn't know how to detach" is
expected and the rest of the `-x` script is skipped (`../docs/17`).

## Layout
| Path | Role |
|---|---|
| `Makefile` | psyqo build (`TYPE=ps-exe`, `-msoft-float -lgcc`, `RAM_SIZE=2M`, includes `../nugget/psyqo/psyqo.mk`) |
| `RSDKv2/` | Engine; PS1 code behind `#if RETRO_PLATFORM == RETRO_PS1` (Drawing.cpp, Scene.*, RetroEngine.*, Sprite.cpp, main.cpp, …) |
| `RSDKv2/main.cpp` | `RSDKv2PS1App : psyqo::Application`, `PS1_BOOT_SSZ` / `PS1_MEMCARD_TEST` (set by make), `Engine.RunFrame()` per frame |
| `RSDKv2/Drawing.cpp` (PS1 block at the top, `DrawStageGfx`, `DrawSprite`, `DrawRotatedSprite`) | GPU renderer: CLUT, tile/sprite pages, chained prims |
| `ps1/cdrom_fs.cpp` | ISO9660 walker + `FILE*` shim over `psyqo::CDRomDevice` (directory-sector cache, resident small files, 3 × 64 KB read-ahead windows during loads; counters `g_ps1FsRequests/Sectors/ReadUs`) |
| `ps1/memcard.*` | Memory card save layer over psyqo `MemoryCardFileSystem` (payload header + CRC, Sony names, never formats). **Not used by Nexus**; compiled only for `make MEMCARD_TEST=1` (self-test `ps1/memcard_test.cpp`, run `tools/memcard/selftest.sh`: temp cards, restores `~/.config/pcsx-redux/pcsx.json`). Icons: `make mcicons` from `../Memcard icons/` |
| `ps1/spu.*`, `ps1/xa_music.*` | SPU driver (ps1-bare-metal model) + CD-XA music Action; engine side in `RSDKv2/Audio.cpp` (PS1 branch) |
| `ps1/mdec.cpp`, `ps1/video.cpp` | MDEC/VLC driver (psxpress port, `-O2`) + STR player: heap buffers only while open, budgeted decode-ahead for the game (`PS1VideoService/Decode`) |
| `RSDKv2/Video.cpp`, `Sprite.cpp` `LoadRSVFile` (PS1) | `LoadVideo`/`NextVideoFrame` → `Intro.str` as a 15-bit VRAM texture surface (`vramDirect15`) |
| `ps1/gpu_chain.*` | DMA-chained renderer helpers (arena per parity, ≤14-word fragments) |
| `ps1/cdrom_stream.*` | continuous CD streaming (`CDRomDevice::Action` subclass, ring buffer; bounded close, `e25c71f`) |
| `ps1/irq_guard.*` | re-raises CD / DMA IRQs lost by psyqo's I_STAT acknowledge (`e25c71f`, `../docs/31`) |
| `ps1/loading.*`, `ps1/loading_icon.h` | loading indicator (spinning Sonic during disc loads, `make icon`; tick re-entry guard) |
| `tools/` | test harness (`run_test.sh`, `frame_capture.sh`, baselines), `gdbw` + `gdbrelay.py` (gdb 18 relay, `4c054bb`), `rsdkscript` bytecode compiler, FMV tools, `build_assets.py` (`make assets`), `disc/` |
| `ps1/libc/` | Freestanding libc/C++ shims (EASTL-backed `std::`), must stay first on `-I` |
| `*.py` (root) | Build-time asset pipeline (`extract_loose`, `convert_tiles`, `convert_fmv`); `make bytecode` runs `tools/rsdkscript`, `make atlas` also `tools/atlas/build_atlas.py` |
| `ps1/sprite_atlas.*` | per-stage sprite atlas loader (tables + VRAM blocks from `Data/Sprites/Atlas/<Stage>.atl`) |
| `build/iso/` | Asset tree (`Data/**`): the disc minus the PC source files (`.gif .wav .ogg .raw .txt`), which the tools read and `build_disc.py` leaves off |
| `build/fmv-src/`, `build/Data.bin.*` | build inputs kept off the disc (`Intro.rsv`, reference `.mdec`, datapack backups) |
| `.hermes/plans/` | Previous agent's plans (gitignored, useful history) |

## Invariants — don't break these
- **2 MB RAM.** Check `mipsel-none-elf-size` after every change; ~624 KB heap never used in
  SSZ as of 2026-09 (sprites live in VRAM, `GraphicData` is a stub; re-measure with `g_ps1HeapHeadroom` over GDB);
  the intro FMV borrows 235 KB. No per-frame `new`/`malloc`. Grep for PC literals after shrinking any
  `#define` (`TILE_COUNT 0x400`, `TILELAYER_CHUNK_W 0x100`, `TILELAYER_CHUNK_H 0x10`,
  `CHUNKTILE_COUNT 0x200*64`, `LAYER_COUNT 4`, `GFXDATA_MAX 0x10` (stub), `SCRIPTDATA_COUNT 0x8000`).
- **VRAM map**: FB at (0,0) and (0,256) 320×240; master CLUT at (0,240); 4-bit atlas CLUTs in
  rows 240–255 / 496–503 under the FBs; rows 504–511 = runtime blend/tint-mask CLUTs; sprite
  atlas columns pageX 5–8 and 13–15 (per-stage `.atl`, the FMV page reserved in NIntro), BG
  line strips (`BGStrips.bin`) in what the atlas leaves free; tile pages pageX 9/11 × pageY 0/1.
- **CLUT index 0 = transparent (0x0000); visible black = 0x8000.** Sprites use modulation
  colour 0x80 (not raw mode).
- **Golden rule**: no runtime GIF/LZW/script parsing. Add a build step instead.
- **Tile layers follow PC `DrawHLineScrollLayer`** (planes, flips, per-line scroll; the scroll
  state update `SetupHLineScrollLayer` is shared with PC — it is game state). BG lines come
  from build-time strips (`make atlas` runs `tools/bgstrips`); check changes with
  `tools/layer_capture.sh` + `tools/layer_ref.py` (pixel-exact).
- **Sprites = per-stage atlas** (`make atlas`, `ps1/sprite_atlas.*`): sheets are registered by
  name and bound at each atlas load; a new/changed script, sheet or `.ani` needs `make atlas`
  (the builder fails if a stage doesn't fit or a frame doesn't decode back exactly). Anything
  that sizes a copy by a PC literal (`0x200000`…) corrupts RAM.
- **Palette**: CLUT uploads + clear are filled in `FlipScreen` (`PS1FinalizePalette`), like
  PC's end-of-frame palette; don't upload CLUT data elsewhere in the frame.
- **Script VM guards** (`Div`/`Rand` by 0, opcode bounds) stay in place.
- Hardware access belongs in `Application::start()`/`frame()`, not `prepare()`.
- **Per-frame drawing is DMA-chained** (`ps1/gpu_chain.hh`): no `sendPrimitive`/`clear`/
  `uploadToVRAM` in the frame path; chained fragments ≤ 14 words; immediate uploads call
  `PS1GpuImmediate()` first. `uploadToVRAM` widths must be even (psyqo aborts).
- **Pads = `psyqo::AdvancedPad`**, never `SimplePad` (the BIOS pad driver breaks psyqo's
  blocking CD reads, `../docs/26` F14). Stage-change state (tile set, atlas, sprite surfaces)
  must be reset per stage: test the menu flow, not only `BOOT=SSZ`.
- **One CD action at a time**: stop the FMV (`PS1StopVideo`) before any file read; stage
  loads already do. CD-XA music streams continuously too: `fopen` stops it (counted); files the
  scripts read during play must be resident in RAM (`PS1FsPreloadDir`, `Data/Palettes` today).
- **Audio**: SPU RAM 0x1000.. = SFX (global, then stage), dummy 0x7FFE0, capture buffers below
  0x1000; SFX/music/intro assets come from `make audio`; the disc from `make disc` (license
  `../LICENSE.DAT`, never committed). Listen at full speed after audio changes.
- `ps1/libc` maths is ours (soft-float): `sinf` once filled the trig tables with garbage.
  Compare shim results with PC values when touching it.
- Verify with `tools/run_test.sh` (60 fps = `PERF last=1`, `CHAIN overflow=0`) and
  `tools/frame_capture.sh 41` against `tools/baseline/ssz_f41_vram.bin` (both on a `BOOT=SSZ` build).
  **Warning (2026-10-16):** both scripts still launch the stock app on the shared GDB 3333 (Mania's port) and run
  `pkill -f PCSX-Redux`, which kills other sessions' emulators: move them to an instance of this port's own with
  own-PID kills before running them.
  Intro/FMV checks: natural build, checkpoints listed in `../docs/20` (verification tools).

## Public ISO builder
`../Sonic-Nexus-PS1-ISO-Builder` = the public repo github.com/danielgpinheiro/Sonic-Nexus-PS1-ISO-Builder
(prebuilt `bin/SonicNexus-PS1.exe` + copies of the pipeline tools; users bring their own `Data.bin`).
After changing the EXE or any pipeline tool: copy the files over, rerun its acceptance test
(`../docs/20` "Public ISO builder"), update `bin/README.md` and the README's SHA-256, and add a `CHANGELOG.md`
entry (newest first; `../docs/29` §14). Never put game data in it; push (to its `origin main`) only when the user
asks. Head `0d5e2f4`: image `dcfc7db6…`, EXE `42c43854…` from port `daa4c66` (built on nugget `05b9bc30`).

## Definition of done for a step
Builds cleanly · fits 2 MB · boots in PCSX-Redux · the feature is verified with evidence
(GDB/VRAM/numbers, and a visual check against the PC reference when relevant) · docs
`../docs/20` (state) and `../docs/12` (phase table) updated · commit only if the user asks.
