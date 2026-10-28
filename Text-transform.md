# Text transform

Before the BWT, a block can be rewritten (`src/c/tvct_text.c`, layout in
[`docs/FORMAT.md`](https://github.com/YadeWira/tovyCT/blob/master/docs/FORMAT.md)):
`The` becomes a CAP flag and `the`, `THE` an UPPER flag and `the`, and the words
that pay for their entry are replaced by one- or two-byte codes taken from bytes
the block does not use (or, when too few are free, from the rarest ones,
escaped). The dictionary travels inside the BWT input, so it is compressed with
the rest.

The transform is ASCII-only: it folds `A-Z` and builds its dictionary from ASCII
words. A UTF-8-aware dictionary was built and measured, and it made results
worse (Russian 0.55 points, most Latin books slightly), because the BWT already
models those words; it was reverted.

Measured on Project Gutenberg UTF-8 texts with `-l fast`, `auto` against `off`:
Spanish −0.94 %, French −0.98/−1.02 %, German −0.43/−0.75 %, Italian −0.08 %,
Portuguese −1.03 %, Russian −1.26/−1.44 %. Chinese and Japanese blocks skip it
(0 %); it never made a measured file larger.

| input (`-l fast`) | without | with | |
|---|---|---|---|
| dickens (English prose, 10 MB) | 2,335,846 | 2,299,795 | -1.5 % |
| samba (source code tar, 22 MB) | 4,051,328 | 4,036,805 | -0.4 % |
| 85 MB text corpus | 14,879,126 | 14,784,252 | -0.6 % |
| 111 text and document files, 24 MB | 7,168,568 | 7,166,509 | -0.03 %, no file larger |

The rule that decides when it applies was measured, not guessed: on 35 large
files from a format-samples corpus the transform lost up to 0.5 % on every block
where it removed less than 6 % of the bytes, and won on every block where it
removed more than 13 %; the threshold sits at 10 %.

It encodes at about 95 MB/s and decodes at about 390 MB/s. The encoder computes
the exact output size before writing it, so a block that will not qualify costs
only the counting pass.
