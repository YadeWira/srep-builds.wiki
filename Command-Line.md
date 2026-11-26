# Command Line

Every option of SREP 3.93a works as before. 3.95 adds `-h`/`--help`/`-?`, `--version`/`-V`,
`--decompress` (= `-d`), `--info` (= `-i`) and `--recompress`, a hint after an invalid option, and
refuses to compress a file that already is a srep archive (3.93a compressed it again, with exit 0,
when `-d` was forgotten).

```
SREP 3.95 (3.93a + ytool fixes) (November 26, 2026)
Huge-dictionary LZ77 preprocessor by Bulat Ziganshin. Builds: https://github.com/YadeWira/srep-builds

Usage:
  srep [options] infile [outfile]      compress (outfile: infile.srep)
  srep -d [options] infile [outfile]   decompress (infile.srep -> infile)
  srep -i infile.srep                  show what an archive holds
  "-" is stdin/stdout. With both redirected and no file names, srep reads
  stdin and writes stdout.

Examples:
  srep -m3f big.tar big.tar.srep
  srep -d big.tar.srep big.tar
  tar c dir | srep -m5f - - > dir.tar.srep

Method:
  -m0           in memory only (REP)
  -m1, -m2      content-defined chunks checked by VMAC (-m2: ZPAQ chunking)
  -m3           chunks checked by digest, memory ~8% of the input [default]
  -m4           chunks checked by rereading, memory ~4%
  -m5, -mx      rereading, byte-accurate matches, memory ~8%
  suffix        none: index-LZ (decode seeks: no pipes)
                f: future-LZ (decodes through pipes)
                o: I/O-LZ (decode rereads its own output)

Matching:
  -l<N>         minimum match length [512]
  -c<N>         hash chunk size [as small as -l needs]
  -a<X>[/<Y>]   accelerator: X bytes, Y bits per chunk (-a0: least memory)
  -ia-          no I/O acceleration (-m5, less memory)
  -t<N>         threads
  -b<N>         block size [8mb]
  -s<N>         input size when reading stdin [25gb]
  -d<N>         dictionary for in-memory matching [0mb]; -dh, -dc, -dl: its
                hash size, chunk size and minimum match

Decompression memory:
  -mem<N>       RAM for future-LZ/index-LZ decode [75%]: -mem600mb, -mem75%-600mb
  -m<BYTES>     keep no match longer than BYTES in memory (reread it)
  -vmfile=F     spill file [srep-virtual-memory.tmp]; -vmblock=<N> its block size [8mb]

Files:
  -temp=[F]     copy of the input when compressing stdin [srep-data.tmp]
  -index=F      keep the match index in a separate file
  -delete       delete the input after success
  --recompress  compress a file that already is a srep archive

Checksums:
  -hash=NAME    one per block, NAME: vmac(default)/siphash/md5/sha1/sha512 [vmac]
  -hash-        none

Other:
  -d, --decompress   -i, --info   -h, --help   -V, --version
  -mmap, -slp[+|-]   memory-mapped matching, large pages
  -s, -s+, -s-, -s<X.Y>  progress: a new line each time / every 0.2 s /
                never / every X.Y s
  -v[0..2]      verbosity     -pc[N]  performance counters     -rem...  remark

Exit codes: 0 done, 1 warnings, 2 command line, 3 I/O, 4 bad data, 5 memory.
```

## Things worth knowing

- **Decode needs `-d`** (or `--decompress`), unless the input name ends in `.srep` and no output
  name is given.
- **Index-LZ (no suffix) cannot decode from a pipe**: its index is at the end of the file and
  the decoder seeks to it. Use `f` (future-LZ) for pipes; `o` (I/O-LZ) rereads its own output.
- **Options are matched by prefix** in one long chain, which is how `-v` used to swallow
  `-vmfile=` (fixed in 3.94). New options in 3.95 are matched exactly and before that chain.
- **`SREP_SEED_HEX`** (64 hex digits) fixes the hash seed, so the same input gives the same
  archive. It is stored in the archive anyway, so it exposes nothing.
