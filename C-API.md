# C API

`scripts/build.sh` produces `build/libtvct.so` (`.dylib` on macOS, `tvct.dll` on
Windows) and `build/tvct.h`:

```c
size_t  tvct_compress_bound(size_t src_size);
int64_t tvct_get_size(const void *src, size_t src_size);
int64_t tvct_compress(const void *src, size_t src_size,
                      void *dst, size_t dst_cap, int threads, int block_log);
int64_t tvct_compress_ex(const void *src, size_t src_size, void *dst,
                         size_t dst_cap, int threads, int block_log,
                         int coder, int no_samples);
int64_t tvct_compress2(const void *src, size_t src_size, void *dst,
                       size_t dst_cap, int threads, int block_log,
                       int coder, int no_samples, int text, int digest);
int64_t tvct_compress3(const void *src, size_t src_size, void *dst,
                       size_t dst_cap, int threads, int block_log,
                       int coder, int no_samples, int text, int digest,
                       int segments);
int64_t tvct_decompress(const void *src, size_t src_size,
                        void *dst, size_t dst_cap, int threads);
int    tvct_set_guard(int enable);
const char *tvct_version(void);
```

- `threads <= 0` picks one worker per CPU up to 8; `block_log <= 0` uses 23
  (8 MiB blocks).
- `coder`: 1 = static (default), 2 = adaptive (about 1-2 % smaller, slower),
  3 = fast (about 0.35 points larger than static, decodes and compresses
  faster; writes a format v6 stream, which readers older than 1.2 reject at the
  version byte).
- Buffers are used in place: no copy of the payload is made.
- Every call returns -1 on a corrupt stream or a destination that is too small.
- `tvct_compress3` adds `segments` (2..8) to `tvct_compress2`: each block's
  BWT output goes into that many independently coded QLFC streams, so decoding
  can use several threads inside a block (format v5). Costs about 0.03 points
  of ratio with two streams and 0.10 with eight; 1 keeps the v4 layout. A
  stream is v6 when `coder` is 3, v5 when it is segmented, v4 otherwise.
- `tvct_set_guard(1)` turns the decode sandbox on: guard pages plus recovery
  from a fault (see [Decoder safety](Decoder-safety)). It is off by default
  because it installs a `SIGSEGV`/`SIGBUS` handler for the process; the command
  line turns it on. It returns the previous state.

The ABI follows the same freeze as the format: functions are only added.
