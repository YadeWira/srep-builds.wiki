# Using srep with ytool

ytool's `-dd1`..`-dd5` run srep as an external program (`-dd<N>` = `srep -m<N>f`, future-LZ,
because ytool decodes through a pipe). Put the binary next to ytool:

- Linux: `srep64` (or `srep`)
- Windows: `srep.exe` (for the x86 package, rename `srep-x86.exe` to `srep.exe`)

Without it, ytool says so and uses its in-memory `-dd`.

**From ytool 0.9.9j**, one option chooses srep and carries its parameters: `-srep` (method 3),
`-srep:m5`, `-srep:m5:l64:a1`. `-dd1`..`-dd5` with `-sp<a:b>` still work and give the same
`.ytp`; next to `-srep` they are ignored with a warning. In decode, `-srep:mem600mb` passes
decode options. A block above 8 MB (`-srep:m3:b16mb`) needs srep 4.01 or later, which decodes it
through ytool's pipe; with an older srep, ytool 0.9.9j refuses it at precomp.

Since ytool 0.9.9b (development after 0.9.9a):

- **srep's exit code is read**: if srep fails, precomp and decode fail with srep's own message
  (`srep failed while compressing (exit 4): ERROR! ...`). Before, a failed srep left a broken
  `.ytp` with exit 0.
- **srep runs in its own temporary directory**, one per ytool run, removed at exit: its
  scratch files (`srep-data.tmp`, `srep-virtual-memory.tmp`) no longer land in your directory.
- **srep older than 3.94 gets a warning**: 3.93a can write `-dd3`..`-dd5` archives that do not
  decompress.
- `-seed<64 hex digits>` makes `-dd<N>` reproducible (it sets `SREP_SEED_HEX`).
