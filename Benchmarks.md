# Benchmarks

All numbers on an 85 MB text corpus, on one machine, medians of three runs.

## Presets

| preset | ratio | compress T1 / T8 | decompress T1 / T8 |
|---|---|---|---|
| `fast` (default) | 17.35 % | 16.9 / 57.2 MB/s | 31.5 / 74.1 MB/s |
| `compact` | 17.10 % | 14.0 / 50.5 MB/s | 26.0 / 68.8 MB/s |
| `max` | 16.84 % | 9.9 / 37.3 MB/s | 10.4 / 30.7 MB/s |

## Against other compressors

| | ratio | compress | decompress |
|---|---|---|---|
| **tovyCT `fast`, 8 threads** | **17.35 %** | **57.2 MB/s** | **74.1 MB/s** |
| tovyCT `fast` | 17.35 % | 16.9 MB/s | 31.5 MB/s |
| tovyCT `max`, 8 threads | 16.84 % | 37.3 MB/s | 30.7 MB/s |
| tovyCT `max` | 16.84 % | 9.9 MB/s | 10.4 MB/s |
| libbsc 3.4.0 (reference CLI, 8 MB blocks) | 17.33 % | 20 MB/s | 29.5 MB/s |
| bzip3 | 16.90 % | 7 MB/s | 9 MB/s |
| xz -6 | 20.19 % | 6 MB/s | ~80 MB/s |
| bzip2 -9 | 20.78 % | 11 MB/s | 35 MB/s |
| zstd -19 | 20.18 % | 4 MB/s | 1087 MB/s |

## enwik8 (Large Text Compression Benchmark)

100,000,000 bytes of Wikipedia, same machine, one thread. The bsc row is its
3.4.0 CLI with the default LZP preprocessing:

| setting | ratio | compress | decompress |
|---|---|---|---|
| tovyCT `fast` (8 MiB blocks) | 23.76 % | 15.4 MB/s | 28.8 MB/s |
| bsc `-b8 -e1` | 23.77 % | 20.5 MB/s | — |
| tovyCT `compact` (16 MiB) | 22.91 % | 14.6 MB/s | 24.5 MB/s |
| bsc `-b16 -e1` | 22.92 % | — | — |
| tovyCT `max` (16 MiB) | 22.65 % | 9.5 MB/s | 9.1 MB/s |
| bsc `-b16 -e2` | 22.75 % | 12.1 MB/s | — |
| tovyCT `max -b 64` | 21.38 % | 8.7 MB/s | 7.1 MB/s |
| bsc `-b64 -e2` | 21.48 % | 10.4 MB/s | — |

For reference, the public table lists bsc-m03 at 20.29 %, bzip3 at 20.75 % and
bsc 3.25 at 20.79 % on the same file with much larger blocks (up to 1 GB) and on
other hardware.

## Against libbsc at the same block size

| setting | ratio |
|---|---|
| tovyCT `fast` (8 MB, static, transform) | 17.35 % |
| bsc `-b8` (static, LZP) | 17.33 % |
| bsc `-b8 -p` (no preprocessing) | 17.36 % |
| tovyCT `compact` (16 MB, static, transform) | 17.10 % |
| bsc `-b16` | 17.06 % |
| bsc `-b16 -p` | 17.11 % |
| tovyCT `max` (16 MB, adaptive, transform) | 16.84 % |
| bsc `-b16 -e2` (adaptive) | 16.90 % |
| bsc `-b16 -e2 -p` | 16.95 % |
| tovyCT `max -b 64` | 16.67 % |

tovyCT beats bsc's coder at every size; against the full CLI the difference is
its LZP stage, 0.03-0.05 points, which is not wired in on purpose: a
preprocessing layer and its decoder would cost more than they return. Block size
is the remaining lever (`max -b 64` reaches 16.67 % for about twice the time).

Against format v3, which had no text transform, every preset is 0.11 points
smaller at the same compression speed, and decoding is faster: the transformed
block is shorter, so the inverse BWT has less to walk.

Decoding runs in C kernels: the encoder stores the LF-chain row of every
4096-byte output chunk (taken from the inverse suffix array, about 0.1 % of the
block), so the decoder walks eight independent chains instead of one serial one.
That took decompression from 9.5 to 42 MB/s when it was introduced.

Small files pay little for the container: the headers are varints, so a 100-byte
file becomes 115 bytes and an empty one 8.

## Text transform

`-l fast`, `auto` against `-x off`:

| input | without | with | |
|---|---|---|---|
| dickens (English prose, 10 MB) | 2,335,846 | 2,299,795 | -1.5 % |
| samba (source code tar, 22 MB) | 4,051,328 | 4,036,805 | -0.4 % |
| 85 MB text corpus | 14,879,126 | 14,784,252 | -0.6 % |
| 111 text and document files, 24 MB | 7,168,568 | 7,166,509 | -0.03 %, no file larger |

UTF-8 books from Project Gutenberg: Spanish −0.94 %, French −0.98/−1.02 %,
German −0.43/−0.75 %, Italian −0.08 %, Portuguese −1.03 %, Russian −1.26/−1.44 %;
Chinese and Japanese blocks skip the transform. A UTF-8-aware dictionary was
measured and made results worse, so the transform stays ASCII-only.

## Segmented entropy payloads (`-S K`, format v5)

85 MiB corpus, `-T 8`:

| streams | ratio | decode |
|---|---|---|
| 1 (v4) | 17.35 % | 85.3 MB/s |
| 2 | 17.39 % | 110.7 MB/s |
| 4 | 17.41 % | 114.2 MB/s |

Single 16 MiB block, `-T 8`: 26.1 MB/s without segments, 34.0 with two, 38.6
with four.

## Fast coder (`-f`, format v6)

85 MiB corpus, 8 MiB blocks, text transform on. The fast coder is libbsc's third
QLFC variant, one predictor per bit instead of the static coder's three.

| | ratio | decode T1 | decode T8 |
|---|---|---|---|
| static (default) | 17.35 % | 27.5 MB/s | 91.6 MB/s |
| fast (`-f`) | 17.70 % | 37.0 MB/s | 105.3 MB/s |

Medians of eight interleaved runs on a machine shared with other jobs (load
17-19 on 64 cores); on an idle machine the same build measured 29.8 -> 47.4 MB/s
at one thread and 93 -> 119 at eight. The entropy stage alone goes from 49 to
87 MB/s, and compression is about 14 % faster.

## Decoder memory (1.2)

Peak resident memory while decoding the 85 MiB corpus:

| | before | 1.2 |
|---|---|---|
| `-T 1` | 107.5 MB | 58 MB |
| `-T 8` | 443 MB | 345 MB |
| `-T 1 -b 32` | 283 MB | 243 MB |
| `-T 8 -b 32` | 506 MB | 466 MB |
| `-T 8 -b 16` | 510 MB | 413 MB |
| `tvct t -T 1` | 230 MB | 58 MB |

The body is read straight into the guarded payload buffer, the inverse BWT
writes straight into the output block (over the BWT bytes when the LF table is
packed), and the LF table is a guarded buffer the caller hands to the kernel:
kept between blocks for a single worker, released with the block when there are
several. `tvct t` decodes into a sink instead of a memory stream. Decoding is
not slower (26.4 -> 27.1 MB/s at one thread, 89.2 -> 90.8 at eight, same runs).

## Decode sandbox cost

Guard pages on the decode path cost 2-4 % (46-49 MB/s against 48-49 on the
85 MB corpus, within run-to-run noise). The compressed bytes are unaffected.
