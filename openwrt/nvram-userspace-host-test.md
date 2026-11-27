---
name: nvram-userspace-host-test
type: tooling
description: package/utils/nvram builds on the host under ASan in seconds with a harness that sets `nvram_part_size` and calls `nvram_open(file, …)` directly; plus the facts that bound its parser — the kernel's bcm47xx_nvram also trusts only `header->len`, and bcm47xxpart on 4 KiB-erase SST flash yields a 0x7000 nvram partition (< NVRAM_MIN_SPACE)
learned: openwrt/openwrt#25240, 2026-09-26
verified: git --git-dir=$LINUX show v6.18:drivers/firmware/broadcom/bcm47xx_nvram.c | grep -n 'header->len'; rg -A3 'label = "nvram"' target/linux/ | grep -oE 'reg = <[^>]*>' | awk '{print $NF}' | sort | uniq -c
---

**Host test recipe.** `nvram_open()` normally needs `/proc/mtd` with an
`nvram` line, but only when the global `nvram_part_size` is 0 *or* `file` is
NULL. Set `nvram_part_size = 0x10000` in a tiny `main()`, then call
`nvram_open("img", NVRAM_RO|NVRAM_RW)`, `nvram_getall()` or `nvram_commit()`,
and compile with `gcc -fsanitize=address -I<src> t.c <src>/nvram.c <src>/crc.c`
(no cli.c). Build the base with the same harness from `git show upstream/main:package/utils/nvram/src/*`
as a control. Craft images with python: magic `0x48534C46` and `len` as two
little-endian u32 at offset 0, variables at offset 20. Two traps: ASan reports a
SIGBUS on a short-file mmap, but it does *not* flag over-reads inside an mmap. Use
`ASAN_OPTIONS=detect_leaks=0`, because otherwise LSan's exit report swallows
buffered stdout. Also, never name a test image like the running binary (ETXTBSY
turns into a NULL `fopen`).

**Facts for judging parser changes.**
- The kernel's `bcm47xx_nvram.c` copies only `header->len` bytes (clamped to
  `NVRAM_SPACE - 1`). A userspace parser that stops at `header->len` therefore
  matches the kernel and does not regress real devices.
- The DTS `label = "nvram"` partitions are all at least 0x8000 (=
  `NVRAM_MIN_SPACE`), **but bcm47xx/bcm53xx partitions come from
  `bcm47xxpart`, not DTS**. That parser's block size is the erase size (minimum
  0x1000), and `bcm47xxsflash` gives SST serial flashes 0x1000. There, a 0x8000
  NVRAM at the flash end becomes a 0x7000 `nvram` partition plus a 0x1000 one
  for the last block, and `nvram_find_mtd()` picks the first. So a
  `< NVRAM_MIN_SPACE` rejection *does* lock such boards out. Check with
  `bcm47xxpart.c` (block scan plus the `possible_nvram_sizes` loop) and the
  `bcma_sflash_sst_tbl` in `drivers/bcma/driver_chipcommon_sflash.c`.
  SPI-NOR is unaffected because `MTD_SPI_NOR_USE_4K_SECTORS` is off in the
  generic configs.
- `nvram_to_staging()` always writes exactly `nvram_part_size` bytes. A
  short or odd-sized `/tmp/.nvram` therefore only comes from crafted input.
- `nvram_commit()` pads the terminator to 4 bytes relative to the absolute
  pointer. A mapping length that is not a multiple of 4 lets `header->len` exceed
  `h->length - h->offset`, and `nvram_open(…, NVRAM_RW)` then refuses the file.
- Not a regression to report: `nvram_open()`'s writable gate is a strict
  `header->len < h->length - h->offset` (added by 3931288caa "nvram: refuse to open NVRAM for writing if it's too big to be handled"), so a
  commit that fills the area exactly yields an nvram that only reopens
  read-only. This happens on full-size partitions too. Check with
  `git show upstream/main:package/utils/nvram/src/nvram.c | grep -n 'rdonly ||'`.
- `$SCRATCHPAD` does not survive into a re-review round. One combined harness
  (≈40 lines: `mk(name,size,magic_off,len,data,fill)` plus RO/RW
  open/commit/reopen calls) rebuilds the whole case table in a minute. Diff
  `gcc -Wall` warnings against `git show <base>:…/nvram.c` to show the
  pre-existing `(int)ptr` casts are the only ones.
