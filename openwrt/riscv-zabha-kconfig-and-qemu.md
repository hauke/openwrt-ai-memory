---
name: riscv-zabha-kconfig-and-qemu
type: subsystem
description: Linux 6.18 Zabha kernel fast paths and compiler ISA flags use different Kconfig symbols. QEMU sifive_u defaults to a U54 without Zabha.
learned: openwrt/openwrt#26818, 2026-11-21
verified: git --git-dir=/home/hauke/openwrt/openwrt-harness/harness/linux.git grep -n -i zabha v6.18.64 -- arch/riscv
---

On Linux v6.18.64, `RISCV_ISA_ZABHA` defaults to y with
`TOOLCHAIN_HAS_ZABHA` and `RISCV_ALTERNATIVE`. The toolchain symbol probes
`-march=..._zabha` and depends on `AS_HAS_OPTION_ARCH`. The kernel's
`arch/riscv/Makefile` appends `_zabha` to its ISA string based on the toolchain
symbol. The ISA config symbol gates the kernel's subword atomic fast paths,
which also check the CPU at runtime and fall back to masked LR/SC.

OpenWrt commit ed3ca987d579 documents booting the sifiveu initramfs with
`-machine sifive_u`. QEMU v11.1.0 sets the machine default to `SIFIVE_U_CPU`
in `hw/riscv/sifive_u.c`. On RV64, `include/hw/riscv/sifive_cpu.h` maps this
to U54. That model inherits privileged ISA 1.10 in `target/riscv/cpu.c`,
where the Zabha entry requires 1.13. QEMU's TCG `max` model enables Zabha
via its standard extension initialization in `target/riscv/tcg/tcg-cpu.c`.
