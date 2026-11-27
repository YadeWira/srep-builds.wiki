# Platforms and Downloads

From [Releases](https://github.com/YadeWira/srep-builds/releases/latest):

| File | Platform | Checked |
|---|---|---|
| `srep64` | Linux x86-64, static | CI and locally |
| `srep32` | Linux x86, static | CI and locally |
| `srep-arm64` | Linux arm64, static | CI on a native arm64 runner; qemu locally |
| `srep.exe` | Windows x64, 7 or later | wine (CI, locally); real Windows 7 (3.94) |
| `srep-x86.exe` | Windows x86, **XP** or later | wine; real Windows XP (3.95, 3.96) and 7 (3.94) |
| `srep-macos` | macOS arm64 (Apple Silicon) | CI on an Apple Silicon runner |
| `libsrep.so`, `libsrep32.so`, `libsrep-arm64.so`, `srep.dll`, `srep-x86.dll`, `libsrep.dylib` | the library, per platform (3.97+) | tested against the program; ytool on real Windows 10 |

`SHA256SUMS.txt` lists the hashes. On Linux and macOS, `chmod +x` after downloading. The macOS
binary is not signed: `xattr -d com.apple.quarantine srep-macos`.

## Same archives everywhere?

The format is the same on every platform, and every build decodes every other build's
archives. With the same input and seed (`SREP_SEED_HEX`):

- Linux x86-64, Linux arm64 and Windows x64 write **the same bytes** (measured on 48 MB,
  `-m1f`..`-m5f`; CI prints fingerprints per runner).
- The x86 builds also do, except `-m3`/`-m4` above roughly 16 MB: the match finder hashes
  through `size_t`, so they pick other, equally valid matches.
- macOS orders matches that share a source differently (libc++'s `std::sort` breaks ties
  unlike libstdc++'s), so its `f` and index-LZ archives differ; `o` archives are the same.
  Its archives were decoded by the five other builds, and CI has macOS decode archives made
  on Linux x86-64 (`tests/golden/`).

## 32-bit and stdin

Reading stdin, srep does not know the input size and assumes 25 GB (`-s`). On a 32-bit build
that asks for more memory than the process can have (`ERROR! Can't allocate memory: 1729 mb
required`, exit 5). Give the size: `srep -m3f -s4gb - - < in > out`. Files are measured, so
this only concerns stdin.
