---
name: amdgpu-dml-frame-warning-config
type: tooling
description: AMDGPU DML frame warnings on 32-bit x86 vary with the kernel config; target affected objects through amdgpu/../display so Kbuild uses the actual per-object flags
learned: "openwrt/openwrt#26822, 2026-11-21"
---

With Linux 6.18.64, GCC 16.2.1, `ARCH=i386`, and `CONFIG_FRAME_WARN=1024`, DCN 3.0, 3.1 and 3.1.4 `display_rq_dlg_calc_*.o` exceeded the threshold in an allnoconfig-based setup with AMDGPU built in. All three compiled under the merged OpenWrt x86/generic config with AMDGPU modular. Both tests had `CONFIG_WERROR=y`. The minimal config selected M686; x86/generic selected MPENTIUM4 and X86_GENERIC. The test establishes config sensitivity without isolating which config symbol causes it.

From a prepared kernel config, `make O=<out> ARCH=i386 V=1 drivers/gpu/drm/amd/amdgpu/../display/dc/dml/dcn30/display_rq_dlg_calc_30.o` builds that one object through AMDGPU’s Makefile. Kbuild appends the per-object flags after the global flags, so when AMD's override applies both thresholds appear on the command line and the latter takes effect.
