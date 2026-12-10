# libnabu

A multi-object [z88dk](https://github.com/z88dk/z88dk) library for the NABU PC, generated from
the upstream single-header [NABU-LIB](https://github.com/DJSures/NABU-LIB).

Upstream NABU-LIB is one translation unit: `NABU-LIB.h` `#include`s `NABU-LIB.c`, so every program
compiles the whole library. libnabu splits it into many small objects packed into `.lib` files,
so the linker only includes what a program actually calls. A G1-mode program doesn't carry the
text printer, sprites, the RetroNET file store, or the three fonts it didn't pick.

The upstream author keeps the single-header pattern, so libnabu is not a fork. The library
sources are **generated** from upstream by a script and regenerated whenever upstream changes.

## Build

Requirements: z88dk 2.5 with SDCC (default location `../z88dk-2.5/z88dk`), Python 3 with
PyYAML, and an upstream checkout (default `../NABU-LIB/NABULIB`).

```sh
make -j$(nproc)   # generate gen/ and build all three libraries (slow without -j)
make smoke        # link-only smoke test against each library
make check        # verify every symbol upstream's headers declare exists in each library
make clean        # remove build/   (distclean also empties gen/)
```

Override locations in `Make.local` (see `Make.local.example`) or on the command line:

```sh
make -j$(nproc) Z88DIR=/path/to/z88dk UPSTREAM=/path/to/NABU-LIB/NABULIB
```

Outputs:

| File | Target | Flags |
|---|---|---|
| `build/nabu/nabu_hb.lib` | NABU homebrew (`000001.nabu`) | `+nabu -DBIN_TYPE=BIN_HOMEBREW` |
| `build/cpm/nabu_cpm.lib` | NABU CP/M (`.com`) | `+cpm -DBIN_TYPE=BIN_CPM -O3 --opt-code-speed` |
| `build/retro/nabu_retro.lib` | Z80-Retro SBC, CP/M (`.com`) | `+cpm -DBIN_TYPE=BIN_CPM -DTARGET_RETRO -O3 --opt-code-speed`, headers in `gen/retro/include` |
| `gen/include/*.h` | headers to compile against | |

## What's included

NABU-LIB itself (including F18A detection), NabuTracker (V1 and V2), `patterns.h`, `DirEntryReader`,
and the RetroNET modules: FileStore, IAControl, CPMDrive, Multiplayer, Plugin, Math, Speech and
AudioRecorder. The Z80-Retro library has no RetroNET.

## Using the library

Your source stays the same as with upstream, including `BIN_TYPE`, `DISABLE_*` and `FONT_*`.
Only the build line changes: add `gen/include` to the include path and link the library.

```c
#define FONT_STANDARD
#include "patterns.h"
#include "NABU-LIB.h"

void main() {
  initNABULib();
  vdp_initTextMode(0xF, 0x4, true);
  vdp_loadASCIIFont(ASCII);
  vdp_print("Hello libnabu");
}
```

```sh
# NABU homebrew
zcc +nabu -vn -compiler=sdcc -DBIN_TYPE=BIN_HOMEBREW -I libnabu/gen/include main.c \
    -Llibnabu/build/nabu -lnabu_hb -m -create-app -o 000001.nabu

# CP/M
zcc +cpm -compiler=sdcc -DBIN_TYPE=BIN_CPM -I libnabu/gen/include main.c \
    -Llibnabu/build/cpm -lnabu_cpm -m -create-app -o hello.com
```

See `examples/tetris` for a complete program (`make -C examples/tetris`).

### Z80-Retro

`nabu_retro.lib` is the CP/M build plus an overlay for the [Z80-Retro](https://github.com/Z80-Retro) (VDP on 0x80/0x81,
joystick on 0xA8/0xA9, polled VDP frame sync, no AY chip, no interrupts, no RetroNET). Compile with
`-I libnabu/gen/retro/include -DTARGET_RETRO` and link `-Llibnabu/build/retro -lnabu_retro`. HCCA, RetroNET and
`vdp_initTextMode80` are not available. The AY functions remain (ports 0xB0/0xB1, for an optional audio card).
Every difference, and why, is listed in [retro/DELTA.md](retro/DELTA.md); the procedure for keeping it in
step with upstream is in [AGENT.md](AGENT.md). Verified on hardware with the nabu-games snake, tetris and invaders (Z80-Retro and Nouveau).

### Differences from upstream you may notice

- **`DISABLE_*`** still works. Where upstream uses it inside a function (`initNABULib`,
  `getChar`), the library has one prebuilt variant per combination and the header picks the right
  one from your defines. Define them *before* including `NABU-LIB.h`, as before.
- **Configuration `#warning`s** in the headers can be silenced with `-DNABU_NO_CONFIG_WARNINGS`.
- **Fonts**: `#define FONT_STANDARD` and `ASCII` work as before, but only the chosen font is linked.
- **`inline`** helpers (`ayWrite`, `vdp_setRegister`, ...) are ordinary calls, not expanded at the
  call site, so they are a little slower than upstream.
- **`DirEntryReader`** needs your program to define `uint8_t copyBuf[N]` (N >= 128) and
  `void UpperStr(uint8_t *s)`, as it does upstream. If missing you get `undefined symbol
  _copyBuf` at link time, and only if you use it. `COPY_BUF_LEN` is fixed at 128 inside the
  library.

## How it works

```
manifest.yaml  --+
                 +--> tools/split.py --> gen/include/*.h, gen/src/<unit>.c --> zcc -c --> .o --> z80asm -x --> .lib
upstream NABULIB-+                                                          (tools/order_objs.py orders the objects)
```

- `manifest.yaml` says which upstream files to process and which unit (object) each symbol belongs
  in. With the hand-written Z80-Retro units in `retro/src/`, it is the only hand-maintained input.
- `tools/split.py` parses the upstream C, turns definitions into declarations for the headers,
  and writes one `.c` per unit.
- `tools/order_objs.py` orders objects so dependents come first (z80asm scans a library once) and
  fails the build if units depend on each other in a cycle.

`gen/` and `build/` are output and are not committed (`gen/.gitkeep` keeps the folder).

## Updating when upstream changes

Rebuild with `make -j$(nproc)`, then fix anything reported in `gen/report.txt` by editing `manifest.yaml`
(or `tools/split.py` for a genuinely new kind of construct). Never edit `gen/`.
The full procedure, a table of how each upstream construct is handled, known failure modes and
the report to produce are in [AGENT.md](AGENT.md), written so an agent can repeat the process.

## Layout

```
manifest.yaml        symbol -> unit mapping and per-file settings
tools/split.py       generator
tools/order_objs.py  object ordering / cycle check
tools/check_api.py   public API cross-check (make check)
Makefile             build
AGENT.md             regeneration procedure
retro/               Z80-Retro hand-written units and DELTA.md
tests/smoke/         link-only smoke test
examples/tetris/     example program (copy of nabu-games/tetris)
gen/                 generated headers and sources (not committed)
build/               objects and libraries (not committed)
```

## Status

All three libraries build with z88dk 2.5 (v26997-37960a1a59-20261111). The NABU libraries have been
run on real NABU hardware, and the Z80-Retro library on a Z80-Retro and a Nouveau (see above).
`make check` confirms each library exports the public API (less what the Z80-Retro cannot have).

## Licence and credits

NABU-LIB is by DJ Sures (<https://nabu.ca>, <https://github.com/DJSures/NABU-LIB>) and the generated
library contains his code; his licence is reproduced in [LICENSE.md](LICENSE.md). The tetris example comes from
nabu-games, which is under its own licence (`LICENSE.md` in that project).
