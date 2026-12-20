# Decoder safety

The decoder is built for streams that may be hostile: every layer checks the
sizes it was given, and the entropy stage runs behind guard pages.

## Container

Each compressed block carries a CRC-32C of its whole body, checked before
anything is decoded, and a CRC-32C of its original bytes seeded with the block's
index, checked after: a corrupt, swapped or duplicated block fails. The decoder
validates the stream header, every varint, the method byte, the BWT size, the
primary index and every sample row against the sizes it was given. That sample
row check read one row per block until 1.2: a stream built with a bad row then
indexed the LF table out of bounds, a crash through the C API with the sandbox
off. Every row is checked now, and the kernel clamps a row that is out of range
as a second line of defence. A declared
total size is also checked for plausibility before any buffer is allocated:
real data does not compress better than about 1000:1 (16 MiB of zeros is 997:1),
so anything above 4096:1 plus 1 MiB is treated as corruption. A fabricated
header cannot ask for a gigabyte.

The text transform's decoder checks every count, code and word against the
dictionary it read and the exact output size it was given, and fails on anything
the format does not allow.

## Entropy coder

Fuzzing the QLFC decoder with coverage found seven problems, all fixed in the
vendored source and marked with comments:

1. a run write past the output buffer;
2. an input read past the compressed block;
3. a decoded MTF rank of 691 indexing the 256-entry stack table;
4. a block table read past a 15-byte payload;
5. an unbounded run width indexing the 32-entry run model (it showed up as a
   use-after-free when the index landed in a freed chunk);
6. an `i + runSize` check that overflows for a hostile run length and lets a
   2 GB write pass;
7. a block table declaring zero output, which switched the coder's bound off
   because zero meant "no limit".

It also removes the undefined behaviours UBSan and Valgrind flagged:
`__builtin_clz(0)` when a one-character alphabet is ranked, 16-bit loads through
a misaligned `unsigned short *` (the input is now read as bytes with `memcpy`),
and uninitialised MTF-table entries that a hostile rank could pull into the
alphabet (the table is cleared before decoding, so even garbage output is
deterministic). The coder takes an explicit output limit and input end, checks
every run and every rank, and has a bounded entry point
(`bsc_coder_decompress_bounded`) that validates its own block table. The output
limit and the end of the input are parameters of the decode call, so parallel
blocks share no state.

## Guard pages

On top of the checks, the decode path runs in a sandbox. Every buffer it writes
to — the QLFC output, the final block, the LF table of the inverse BWT, and the
transformed block when it is not inverted in place — and the buffer it reads the
compressed payload from end exactly at a page mapped `PROT_NONE`,
so a read or write one byte past either buffer faults at that byte instead of
touching the next allocation. `tvct_guard_run()` catches the fault and returns a
decode error, so a hostile stream costs a failed block, not the process.

It is per thread (parallel blocks are sandboxed independently), it restores the
previous handler when a fault is not ours, and it costs 2-4 % of decode speed
(46-49 MB/s against 48-49 on the 85 MB corpus, within run-to-run noise). The
command line enables it because it owns the process; a library leaves the choice
to its host and `tvct_set_guard(1)` is the opt-in. Windows has no implementation
— the allocations stay plain there — and `tvct --guard-check` reports that.
`--guard-check` writes one byte past a guarded buffer and succeeds only when the
fault is caught, which is how CI tests the mechanism on every run.

## Evidence

The evidence is measurement, not proof:

- `tests/fuzz_qlfc.c` fuzzes the static, the adaptive and the fast coder (one
  binary per coder), and
  `tests/fuzz_text.c` the text transform (hostile transformed blocks, and
  encode-decode round trips of arbitrary data), all with coverage,
  AddressSanitizer and UBSan. These are the targets where libFuzzer sees the
  code it mutates, because the Pascal side cannot be instrumented. The seeds are
  regenerated from real streams on every run, plus the inputs that found the
  bugs above.
- `tests/test_text.c` round-trips real files through the transform and mutates
  the transformed blocks; run under the sanitizers it found nothing.
- `tests/test_payload.c` keeps the container valid, flips bits in a real block
  body, recomputes its CRC and checks that the API returns an error or exactly
  the original file (1,500 mutations per run, in CI, on a source sample and on a
  prose sample that goes through the text transform).
- `tests/test_truncate.c` walks every prefix, appends bytes and flips bits.
- `tests/test_hostile.c` feeds fabricated streams: absurd totals, blocks larger
  than the stream, undefined method bytes, out-of-range BWT sizes and primary
  indexes, sample rows out of range in a real block, swapped blocks, and a
  tampered or truncated digest.
- `tests/test_kernels.c` runs the inverse BWT kernel on real BWTs, with and
  without sample rows, at sizes around the chunk size and around the 16 MiB
  packed-table limit, with the LF table fenced by canaries while rows and
  primary indexes out of range go through it.

An earlier round of "80 million executions" turned out to be worthless: the seed
corpus was from an older format, which the decoder rejects at the version byte,
and the shared library was not instrumented, so the coverage counter only saw
the harness. Both are fixed; the corpus is regenerated on every run.
