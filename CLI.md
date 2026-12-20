# CLI

```
tvct c <input> [output] [-l fast|compact|max] [-b MB|auto] [-T N] [-a] [-f] [-s]
                        [-S K] [-x off|auto|best] [-H]
tvct d <input> [output] [-T N]           decompress
tvct t <input>                           verify the CRCs without writing output
tvct i <input>                           show the header and the original size
tvct -h, --help                          show the help
tvct --version                           print the version (also tvct_version())
tvct --guard-check                       prove the decode sandbox works here
```

Output defaults to `<input>.tvct` when compressing and the name without that
suffix when decompressing. `-T 1` forces the sequential path; by default it uses
one worker per CPU, capped at 8. The compressed bytes do not depend on `-T`.

Decoding runs under a guard-page sandbox by default (see
[Decoder safety](Decoder-safety)); `--no-guard` turns it off.

A decode that fails exits 1 and says why on standard error: `not a tovyCT
stream` when the file does not start with the magic, `corrupt stream` otherwise.
Asking for the help exits 0.

## Presets

`-l` picks a preset: `fast` (default; static, 8 MiB blocks, sample rows),
`compact` (static, 16 MiB) or `max` (adaptive, no sample rows, 16 MiB, or 32 MiB
when the input fits in one block). The individual flags override it.

| preset | ratio | compress T1 / T8 | decompress T1 / T8 |
|---|---|---|---|
| `fast` (default) | 17.35 % | 16.9 / 57.2 MB/s | 31.5 / 74.1 MB/s |
| `compact` | 17.10 % | 14.0 / 50.5 MB/s | 26.0 / 68.8 MB/s |
| `max` | 16.84 % | 9.9 / 37.3 MB/s | 10.4 / 30.7 MB/s |

Medians of three runs on the 85 MB text corpus, with the host otherwise idle.

There is no free middle between `compact` and `max`: `-a` with samples costs
about a third of the speed for 0.15-0.25 points. The default stays at 8 MiB: it
is the fastest and scales better on medium files, where 16 MiB leaves only two
blocks.

## Flags

- `-a` selects the adaptive QLFC coder (about 1-2 % smaller, slower).
- `-f` selects libbsc's fast QLFC coder (format v6): one predictor per bit
  instead of the static coder's three. It costs 0.35 points of ratio (17.35 ->
  17.70 % on the 85 MB corpus) and decodes 1.35-1.6x faster at one thread,
  1.15-1.3x at eight; it compresses about 14 % faster too. The stream says v6,
  which readers older than 1.2 refuse; it can be combined with `-S`.
- `-s` omits the sample rows (another ~0.1 % smaller and faster to compress, but
  the inverse BWT is serial, so decoding is slower).
- `-b MB` sets the block size: 1, 2, 4, 8, 16, 32 or 64 (MiB). Any other value
  is an error; `-T N` sets the worker threads.
- `-b auto` sizes the blocks from the input and the thread count
  (`min(preset, input / threads)`, 1 MiB floor) so every worker gets one. On a
  16 MiB input at `-T 8` that is 2.8x faster to compress and 1.8x faster to
  decompress for 1.1 points of ratio; inputs large enough to fill the workers
  are unaffected.
- `-x` controls the text transform. `auto`, the default, uses it on a block when
  it removes at least a tenth of the block, and below 1 MiB only when the
  compressed block also comes out smaller. `off` never uses it; `best`
  compresses every block both ways and keeps the smaller (twice the time, and
  on the corpora measured it found nothing `auto` missed).
- `-H` ends the stream with a BLAKE3-128 digest of the whole input, checked when
  decompressing. Without it each block is still covered by a CRC-32C seeded with
  its index, so a corrupt, reordered or missing block is caught either way; the
  digest adds cryptographic strength for archiving at about 350 MB/s.
- `-S K` splits every block's entropy payload into K independently coded
  streams (2..8, format v5), so the decoder can run them on several threads
  when a block has cores to spare. Costs 0.04 points of ratio with two streams
  and 0.06 with four. On the 85 MiB corpus at `-T 8` decode goes from 85.3 to
  110.7 MB/s with two and 114.2 with four; on a single 16 MiB block, 26.1 to
  34.0 and 38.6. Streams without it stay v4 and the reader takes both.
- `--no-guard` disables the decode sandbox; `--guard-check` exits non-zero when
  the sandbox fails to catch a deliberate out-of-bounds write.
