# What Was Fixed

Each change is a patch in `build/patch_srep.py`, applied to a scratch copy at build time, and
each was measured. Full detail: `TOOL-FIXES.md`, `OMEGA-IMPROVEMENTS.md` and `CHANGELOG.md` in
the repository.

## 3.95

| Problem | Effect | Fix |
|---|---|---|
| VMAC took arm64 for big-endian (`__AARCH64EL__` missing from its list) | default `-hash=vmac` archives did not cross between arm64 and x86 | patch 17 |
| x86 `crc32b` asm on any GCC target | no arm64 build | patch 16: `__crc32cb`, same CRC32-C step, so `-m1` chunks alike |
| GCC 14 mingw libgcc imports Vista condition variables and `GetThreadId` | Windows x86 did not start on XP (`0xC0000139`) | posix (winpthreads) build; tests check imports |
| `<malloc.h>`, `RUSAGE_THREAD` | no macOS build | patch 19 |
| old command line | no `--help`/`--version`; a `.srep` re-compressed silently | patch 18 |

## 3.94

| Problem | Effect | Fix |
|---|---|---|
| Block header copied after `bg_thread.write` signalled the background thread | **archives that do not decompress, exit 0** (`-m3f`..`-m5f`, index-LZ). 0 of 600 normal runs; 140 of 140 with the window held open by a probe build; 0 of 140 fixed | patch 8 (from omega-srep) |
| patch 7 only printed a note | `-hash=sha1` archives from Linux x86 failed their own checksum | `"memory"` clobber really applied |
| patch 4 left a stray `:` in an asm | Linux x86 did not compile | fixed |
| `-v` matched before `-vmfile=`/`-vmblock=` | both options rejected | patch 9 |
| `-hash=` with no name | checksums silently off | patch 12 |
| `-s1e6` | read as a progress interval | patch 13 |
| spill with no progress | could loop forever (not reproduced; backstop) | patch 10 |

Before 3.94 (still applied): CRC32 asm constraint on i386, VHash unaligned store, VMAC
strict-aliasing on i386, `nh_16` register clobbers, `SREP_SEED_HEX`, the `-m5` heap overflow.

## Format

None of this changes the format. With the same seed, the 64-bit builds of 3.93a and 3.95 write
the same bytes (`-m0f`..`-m5f`, `-m3`, `-m3o`), and each decodes the other's archives.
