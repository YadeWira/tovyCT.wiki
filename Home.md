# tovyCT

A fast text compressor with a good ratio: **BWT followed by QLFC** (libbsc's
entropy coder), with a text transform in front of the BWT that folds capitals
and replaces frequent words with short codes. Written in Free Pascal and C, with
vectorised C kernels for the hot paths. MIT licence.

**Status: 1.2, format v4 frozen, v5 and v6 optional.** Streams written by any
1.0 build decode with any other, and the compressed bytes are identical on every
supported platform. Version 5 only says that a block split its entropy payload
into several independently coded streams (`-S K`); version 6 only says that a
block uses the fast QLFC coder (`-f`). Readers that predate v6 refuse a v6
stream.

## Platforms

| OS | Architectures | State |
|---|---|---|
| Linux | x86-64 | built and tested on the host |
| Linux | AArch64 | built and tested in CI; output byte-identical to x86-64 |
| Linux | x86 (32-bit) | built and tested in CI; output byte-identical to x86-64 |
| Windows (7 and later) | x86-64 | built and tested in CI on a Windows runner; also validated in a Windows 10 VM |
| Windows (XP and later) | x86 | built and tested in CI on a Windows runner; also validated on Windows XP SP3 and in a Windows 7 VM |
| macOS | AArch64 | built and tested in GitHub Actions |

macOS x86-64 is not built (discarded by decision); ARMv7 was dropped.

## Presets

| preset | block | coder | samples | ratio (85 MB text corpus) |
|---|---|---|---|---|
| `fast` (default) | 8 MiB | static QLFC | yes | 17.35 % |
| `compact` | 16 MiB | static QLFC | yes | 17.10 % |
| `max` | 16 MiB (32 MiB single block) | adaptive QLFC | no | 16.84 % |

`-b MB` sets the block size directly; `-T N` the thread count. `-f` selects the
fast QLFC coder (format v6): 17.70 % and a decode 1.35-1.6x faster at one
thread.

## Quick start

```sh
scripts/build.sh --libsais     # build everything into build/
./build/tvct c book.txt         # -> book.txt.tvct
./build/tvct d book.txt.tvct    # -> book.txt
./build/tvct t book.txt.tvct    # verify without writing
./build/tvct i book.txt.tvct    # show the header
./build/tvct --version
```

The decoder runs behind guard pages by default: a hostile stream is a decode
error, not a crash. `--no-guard` turns that off and `--guard-check` proves the
mechanism works on the machine.

## Where the rest lives

- **Format specification** (frozen v4): [`docs/FORMAT.md`](https://github.com/YadeWira/tovyCT/blob/master/docs/FORMAT.md)
- **Design log, measurements and rejected ideas**: [`docs/DESIGN.md`](https://github.com/YadeWira/tovyCT/blob/master/docs/DESIGN.md)
- **Changelog**: [`CHANGELOG.md`](https://github.com/YadeWira/tovyCT/blob/master/CHANGELOG.md)
- **Source, issues and releases**: <https://github.com/YadeWira/tovyCT>

Pages: [Building](Building) · [CLI](CLI) · [C API](C-API) ·
[Text transform](Text-transform) · [Benchmarks](Benchmarks) ·
[Decoder safety](Decoder-safety)
