# Building and Testing

```bash
bash build/build.sh            # dist/srep64        Linux x86-64
bash build/build.sh linux32    # dist/srep32        Linux x86 (g++ -m32 multilib)
bash build/build.sh arm64      # dist/srep-arm64    Linux arm64 (native or aarch64-linux-gnu-g++)
bash build/build.sh macos      # dist/srep-macos    macOS (on a Mac)
bash build/build.sh win64      # dist/srep.exe      Windows x64 (x86_64-w64-mingw32-g++)
bash build/build.sh win32      # dist/srep-x86.exe  Windows x86 (i686-w64-mingw32-g++-posix)
bash build/build.sh all        # all but macos
```

The tree is copied to `.work/` and patched there; the sources in `Compression/` stay as
upstream left them (except patches 1-3, carried in place).

## Tests

```bash
bash tests/run.sh               # everything: wine and qemu-aarch64 when installed
bash tests/run.sh quick         # without the race probe, wine and qemu
SREP=path/to/srep bash tests/run.sh
```

288 checks with every build present: round-trips of `-m0`..`-m5` × `""`/`f`/`o` on seven inputs
through files and pipes; every hash; small blocks and many threads; reproducibility with
`SREP_SEED_HEX`; damaged and truncated archives must fail with a non-zero exit; the option and
command-line fixes; the 32-bit, arm64 (qemu) and Windows (wine) builds against the 64-bit one,
both ways; the XP import table; golden archives from Linux x86-64; and a probe build
(`SREP_RACE_PROBE`) that holds 3.94's digest race open, where every archive must still decode;
3.96's checks (no files left after errors and signals, `--verify`, `--seed=`, same file, changed
input, closed pipe, damaged headers) and 600 cases of `build/fuzz.py` on the build under test;
3.98's checks (every option combination that wrote an archive srep could not decode, `-index=F`
with every method, `-b` above 8 MB, the library over many calls). 330 checks.

`build/encfuzz.py <srep> <workdir> <cases> [jobs]` fuzzes the encoder: odd inputs, random
options, every archive decoded by file, pipe and `--verify`. Run it on an ASan/UBSan build, and
keep the jobs well below the core count: each case can take hundreds of MB.
It ends with md5 fingerprints of seeded archives, to compare platforms.

## CI

GitHub Actions, on every push: Linux x86-64 (also builds Linux x86 and both Windows builds and
tests them under wine), Linux arm64 on a native arm64 runner, macOS on an Apple Silicon runner.
macOS runners are sometimes not available ("capacity constraints"); the job is then cancelled,
not failed.
