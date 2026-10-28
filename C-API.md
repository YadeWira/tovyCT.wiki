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
int64_t tvct_decompress(const void *src, size_t src_size,
                        void *dst, size_t dst_cap, int threads);
int    tvct_set_guard(int enable);
const char *tvct_version(void);
```

- `threads <= 0` picks one worker per CPU up to 8; `block_log <= 0` uses 23
  (8 MiB blocks).
- Buffers are used in place: no copy of the payload is made.
- Every call returns -1 on a corrupt stream or a destination that is too small.
- `tvct_set_guard(1)` turns the decode sandbox on: guard pages plus recovery
  from a fault (see [Decoder safety](Decoder-safety)). It is off by default
  because it installs a `SIGSEGV`/`SIGBUS` handler for the process; the command
  line turns it on. It returns the previous state.

The ABI follows the same freeze as the format: functions are only added.
