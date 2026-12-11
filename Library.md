# Library (libsrep)

Since 3.97, srep also comes as a library: `libsrep.so` (Linux), `srep.dll` (Windows),
`libsrep.dylib` (macOS), with the header `srep_lib.h`.

```c
int srep_run (int argc, char **argv, intptr_t in_handle, intptr_t out_handle, intptr_t err_handle);
const char *srep_version (void);   /* "SREP 3.98 (3.93a + ytool fixes)" */
```

`srep_run` runs srep's own command line (`argv[0]` ignored) inside the calling program, with the
program's options, archives and exit codes (0 done, 1 warnings, 2 command line, 3 I/O, 4 bad data,
5 memory). A file name `-` means the handles given: POSIX file descriptors, or Windows HANDLEs.
`err_handle` gets what the program writes on stderr; `-1` discards it, or opens the null device for
input/output. The library closes the three handles before it returns, as a child process does.

- A damaged archive or any other error returns its exit code; it never ends the caller. The output
  and temporary files are removed, as the program does.
- Windows (4.02): file names in UTF-8. A name that is not valid UTF-8 is read in the ANSI code
  page, as 4.01 took them; ASCII names are the same either way.
- Calls run one at a time: concurrent calls wait (srep keeps global state).
- The library leaves signals and the environment alone: `--seed=` works per call.
- It writes the program's bytes: with the same seed, the same archive.
- Many calls in one process (3.98): each call frees what it allocated and closes what it opened,
  also when it fails. 3.97 kept every call's buffers and a descriptor on the input (RSS grew
  2.4 GB in 20 rounds of 11 methods); 3.98 stays flat over 50 rounds, LSan clean.

**ytool** (0.9.9c and later) uses the library when it is next to ytool, before the program, even
when both are there.

Build: `bash build/build.sh lib` (also `lib32`, `libarm64`, `libmacos`, `libwin64`, `libwin32`).
Tests: `tests/lib_test.c` (against the program) and `tests/lib_loop.c` (many calls in one
process: round trips, damaged archives, bad command lines, descriptors and RSS), both run by
`tests/run.sh`.
