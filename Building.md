# Building

Requirements: **Free Pascal 3.2.2** and a C/C++ compiler. The C side is the text
transform, the decode kernels and the libbsc coder; no other library is needed.

## Host build

```sh
scripts/build.sh --libsais     # recommended: libsais for the suffix array
scripts/build.sh --portable    # generic code, no -march=native
scripts/build.sh               # without libsais, the Pascal suffix array is used
```

Output lands in `build/`: `tvct`, `libtvct.so` (`.dylib` on macOS, `tvct.dll` on
Windows), `tvct.h`, the unit tests and the C test binaries.

Every backend produces the same compressed bytes: the suffix array is the same
and the stream is specified in [`docs/FORMAT.md`](https://github.com/YadeWira/tovyCT/blob/master/docs/FORMAT.md).

## Checked build

```sh
scripts/build.sh --libsais --portable --checked
```

Compiles the Pascal side with `{$R+}{$Q+}` and `-Cr -Co` (range and overflow
checks). CI runs the whole suite against it.

## Linux x86 (32-bit)

The 32-bit Free Pascal is not shipped as a usable cross compiler, so
`scripts/fpc-i386.sh` extracts it from Debian's i386 packages:

```sh
scripts/fpc-i386.sh /tmp/fpc-i386
FPC_I386=/tmp/fpc-i386/fpc scripts/build.sh --libsais --target linux-x86
TVCT_BUILD=build/linux-x86 sh .github/test.sh
```

## Cross and native targets

| target | toolchain |
|---|---|
| `win64`, `win32` | `x86_64-w64-mingw32` / `i686-w64-mingw32` plus the FPC cross compiler |
| `win-native`, `win-native32` | MSYS2 mingw64/mingw32 and the official Free Pascal installer |
| `linux-arm64` | `aarch64-linux-gnu` and `fpc-aarch64` |
| `linux-x86` | `gcc -m32` and the wrapper from `scripts/fpc-i386.sh` |

```sh
scripts/build.sh --libsais --portable --target win64
scripts/build.sh --libsais --target linux-arm64
```

## CI

`.github/workflows/ci.yml` builds and tests Linux x86-64, Linux AArch64, Linux
x86, macOS AArch64, Windows x86-64 and Windows x86, then compares the SHA-256 of
a compressed sample across the six jobs: the compressed output is byte-identical
on every architecture. The unit tests, the C API tests, the text transform test,
the BLAKE3 known-answer test and full stream round-trips run in each job; a
generated prose sample makes sure the text transform is on the tested path.
Separate jobs run the fuzzers and a build with Pascal range and overflow checks.

## Tests

```sh
sh .github/test.sh             # the CI suite on build/
sh .github/fuzz.sh 120 8       # each fuzzer for 120 s on 8 workers
```

`.github/test.sh` takes `TVCT_BUILD` (default `build`) so the same suite runs
against any target directory. `.github/test-windows.sh` is the Git Bash variant
for Windows runners.
