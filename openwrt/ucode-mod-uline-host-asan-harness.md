---
name: ucode-mod-uline-host-asan-harness
type: tooling
description: ucode-mod-uline's editor core (uline.c+utf8.c+vt100.c) builds on the host under ASan with only libubox headers and is driven by piping bytes into uline_poll(); plus the linebuf invariants (extend gives only `tailroom >= size`, 64-byte chunks, typed ESC never enters the buffer) and the two paths still unguarded at 260d050b56
learned: openwrt/openwrt#26426, 2026-11-04
verified: grep -n -B1 'line->buf\[0\] = 0;\|while (\*next <= 63)' package/utils/ucode-mod-uline/src/uline.c
---

**Harness (~10 s).** Only `ucode.c` needs libucode; the line editor itself needs
just `<libubox/utils.h>`/`list.h`:

    mkdir -p $SP/inc && ln -sfn /home/hauke/openwrt/openwrt-harness/harness/repos/libubox $SP/inc/libubox
    gcc -O1 -g -fsanitize=address,undefined -std=gnu99 -D_GNU_SOURCE -DUSE_SYSTEM_WCHAR \
        -I<src> -I$SP/inc <src>/uline.c <src>/utf8.c <src>/vt100.c drv.c

Driver: zeroed `struct uline_state`, `uline_init(&s, &cb, pipe_rd, fopen("/dev/null","w"), utf8)`
(the `tcgetattr` on a pipe fails, so no termios; the winsize ioctl fails, so it uses 80x25).
Write the keystrokes into a pipe, close the write end, set `s.input` and call
`uline_poll()`. It returns on EOF. `cb` needs only `.event` and `.line`. To call
statics such as `__pos_add_string()`, `#include "uline.c"` in the test file.
Build base (`git archive upstream/main package/utils/ucode-mod-uline/src`) and
the PR the same way and A/B them. A random-keystroke loop (400 seeds × 300 rounds)
runs in a few minutes.

**Linebuf invariants worth knowing before judging a patch:**
- `linebuf_extend(l, n)` grows in 64-byte chunks. After growth it guarantees
  only `bufsize - len >= n`; the fast path wants `>`. A caller that writes a NUL
  must ask for `len + 1`. `__uline_set_line()` asked for `len` until 260d050b56,
  so 64·k-byte lines had no terminator, and `set_line("")` did `realloc(NULL, 0)`
  and left `bufsize == 0`.
- A typed ESC never lands in the buffer: `process_ctrl()` turns it into
  `esc_idx = 0`. Raw ESC in displayed text comes only from script-supplied
  prompt, hint or `set_state` line/line2.
- `move_word_right()` reads `buf[len]` before its bound check, so it relies on
  the NUL being allocated.

**Still unguarded at 260d050b56.** Re-run `verified:`. It is fixed once the line
before `buf[0] = 0` is an `if (line->buf)` and the bare `while (*next <= 63)` is gone.
- `linebuf_reset()` writes `buf[0]` with `buf == NULL`. Ctrl-U (0x15) is the
  first key, or follows a fresh `line2_prompt`. `cli` does not put 0x15 in
  `key_input_list`, and Ctrl-R creates `line2` via `calloc`.
- `__pos_add_string()`'s CSI scan ignores `len`. A trailing `ESC[` over-reads;
  a trailing ESC, or ESC right before `\n` (`pos_add_string()` splits on
  newlines), wraps `len` to SIZE_MAX.

As of 2026-11-04, `openwrt-25.12` carries a byte-identical
`package/utils/ucode-mod-uline/` and `openwrt-24.10` does not ship the package.

See also [[ucode-fs-flush-runtime-check]].
