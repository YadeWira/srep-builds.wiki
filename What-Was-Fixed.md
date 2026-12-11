# What Was Fixed

Each change is a patch in `build/patch_srep.py`, applied to a scratch copy at build time, and
each was measured. Full detail: `TOOL-FIXES.md`, `OMEGA-IMPROVEMENTS.md` and `CHANGELOG.md` in
the repository.

## 4.02

Windows: file names in any script. srep read its command line in the ANSI code page and opened
files with `fopen`, so a name in Japanese, Cyrillic or with an emoji could not be opened. The
program now rebuilds its arguments in UTF-8 from `GetCommandLineW`, and every name goes through the
Unicode API (`_wfopen`, `_wremove`, `_wstati64`, `CreateFileW`, `SetConsoleTitleW`). The library
takes UTF-8 and reads a name that is not valid UTF-8 in the ANSI code page, as 4.01 callers pass.

## 4.01

A block above 8 MB (`-b16mb`) decodes through a pipe. srep does not record `-b`; 3.98 read the
first block's size from a file, but through a pipe srep stopped with "decode with that -b", and
ytool decodes srep through a pipe. The decoder's buffers now grow to the block's size (up to 1 GB).

## 4.00

A review of the options (for ytool's `-srep:m#:...`). Same bytes as 3.99.

| Command | 3.99 | 4.00 |
|---|---|---|
| `-m9`, `-m6f` | method 3, and `-m9` read as "keep no match longer than 9 bytes"; exit 0 | error, exit 2 |
| `-hash=foo` | `Invalid option` | names the hashes |
| `--temp=F`, `--hash=`, `--mem...` | `Invalid option` | the same as `-temp=F` etc. |
| `-s1.5gb` | a 1.5 s progress interval, size left at 25 GB | error |

## 3.99

A closed stderr (FreeArc's `<stdin> <stdout>` mode) no longer corrupts the archive on Linux and
macOS: srep's messages went into its temporary copy of stdin.

## 3.98

Found by fuzzing the encoder (`build/encfuzz.py`) and calling the library many times
(`tests/lib_loop.c`). Archives made with options that worked before are byte-identical to 3.97's.

| Problem | Effect | Fix |
|---|---|---|
| `-m3` with `-c` smaller than `-l` (upstream) | archive written, "broken compressed data" on decode | rounded format only when L is a multiple of the stored minimum (patch 35) |
| `-l` not a power of 2 with `-m3`/`-m4` (upstream warned "may be corrupt") | same | L rounded down to a power of 2, as `-m5` did (35) |
| `-m1`/`-m2` with `-l` above 512 and `-c` (upstream) | same | lengths stored against the chunker's own minimum (37) |
| `-m3` with a block not a multiple of the chunk (upstream) | checksum error on decode | block rounded to whole chunks (43) |
| `-index=F` | never worked with index-LZ; broken for `f`/`o` since 3.96; a failed decode deleted the index | match list read from the index (31, 32, 33) |
| `-m5 -l<16`, `-l<16`, `-aX/Y` outside 1..64 or above L, `-b` without a unit past 4 GB | division by zero, overruns, garbage | values bounded (38, 39, 40, 42) |
| `-b` above 8 MB | archive did not decode without the same `-b` | read from the first block; a pipe's error names the `-b` (42) |
| UBSan: `lb(0)`, shift by 32 in the slice hash, unaligned VMAC/SipHash | undefined; real matches turned away | (29, 30, 34, 36) |
| libsrep, many calls | every call kept its buffers and a descriptor | each run frees what it allocated (41) |

## 3.96

| Problem | Effect | Fix |
|---|---|---|
| A 0-length match in damaged data | crash: it is the decoder's own "block on disk" mark (`fseek` on NULL, or an invalid chunk) | refused as bad data |
| Format v1 header with minimum match 0 | division by zero | refused |
| A damaged block header of two zero words | **exit 0** with a short or empty output: read as the end of the archive | the end must be where the index or the file ends |
| A damaged hash number or size | **exit 0, nothing checked**: one line on stderr | an error; `-hash-` decodes without checking |
| An error, Ctrl+C or SIGTERM | partial output, `-temp=` copy, index and spill left behind | all removed |
| Default temporary files | fixed names, shared by two runs in one folder | the process ID in the name |
| `srep a ./a`, a hard link, `A`/`a` on Windows | the input truncated before being read | refused |
| The input changes during compression | an archive mixing both versions, exit 0 | an error |
| A reader closes the pipe | killed by SIGPIPE, no message | exit 3 with a message |

The first four were found by `build/fuzz.py`: mutated archives of every method, decoded under
ASan/UBSan (20,000 cases on 3.95). After the fixes, 100,000 cases: no crash, hang or silent pass.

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
