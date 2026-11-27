---
name: valgrind-mips-sigreturn-symbol-binding
type: tooling
description: An extracted Valgrind MIPS64 sigreturn trampoline and a separate address-reference object test ELF binding with host Clang and LLD, without a target sysroot
learned: openwrt/openwrt#26841, 2026-11-21
---

Valgrind 3.26.0's MIPS64 `_MY_SIGRETURN` macro emits a file-scope assembly label. Before adding `.globl my_sigreturn`, the label is ELF LOCAL, and a reference in another object fails to link. After adding it, the symbol is ELF GLOBAL and the trampoline instruction bytes match the original.

To isolate the binding, extract the MIPS64 macro from `coregrind/m_signals.c` and instantiate it as file-scope `asm(_MY_SIGRETURN(5211));` for N64. Compile that source and a second source with `extern void my_sigreturn(void); void (*restorer)(void) = my_sigreturn;` using `clang --target=mips64-linux-musl -march=mips64r2 -c`. Inspect both variants with `readelf -Ws` and `readelf -x .text`, then link with `ld.lld -e 0 -o test.elf trampoline.o reference.o`. This also worked with `mips64el-linux-musl`. The test isolates object-level symbol lookup and does not exercise GCC LTO partitioning.
