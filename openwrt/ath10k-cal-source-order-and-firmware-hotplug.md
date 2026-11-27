---
name: ath10k-cal-source-order-and-firmware-hotplug
type: subsystem
description: ath10k-ct tries calibration sources in the order pre-cal → nvmem `calibration` → `cal-<bus>-<dev>.bin` file → DT → EEPROM → OTP; an nvmem cell is checked for length only (an erased 0xff cell "succeeds" and never falls through), whereas a hotplug script that deletes its extracted file is exactly equivalent to no script, so `caldata_valid … || rm -f` is the conditional-fallback idiom
learned: openwrt/openwrt#25671 (backport of #25606), 2026-10-07; 24.10 facts from #25672, 2026-10-22
verified: tar --zstd -xf $DL/ath10k-ct-2025.12.01~bb84e159.tar.zst --wildcards '*/ath10k-6.18/core.c'; awk '/^static int ath10k_download_cal_data\(/,/^}/' core.c; awk '/^static void handle_firmware/,/^}/' repos/procd/plug/hotplug.c; 24.10: same with ath10k-ct-2024.07.30~ac71b14d.tar.zst '*/ath10k-6.10/core.c', and git --git-dir=$LINUX_GIT show v6.6:drivers/base/firmware_loader/fallback.c | awk '/^static int fw_load_sysfs_fallback/,/^}/'
---

**Order** (ath10k-ct `bb84e1597474`, `ath10k-6.18/core.c`, `ath10k_download_cal_data()`; this is
the 25.12 pin and also the one in v25.12.5):
pre-cal (file / nvmem `pre-calibration`) → nvmem `calibration` → file
`ath10k/cal-<bus>-<devname>.bin` (ath79 PCIe: `cal-pci-0000:00:00.0.bin`) → DT
`qcom,calibration-data` / `qcom,ath10k-calibration-data` → EEPROM → OTP. The first source that
succeeds sets `cal_mode`, which the boot log prints (`cal file`, `cal eeprom`, …).

**Why an nvmem cell cannot be conditional.** `ath10k_download_cal_nvmem()` rejects only a length
mismatch with `hw_params.cal_data_len`. It does not look at the content. A cell over erased flash on a
board whose radio has EEPROM calibration therefore "succeeds", and the EEPROM is never consulted. On the
GL-E750 V1 this broke the firmware boot with `wmi unified ready event not received`. That is the
answer to the recurring reviewer question "why not nvmem?" when one DTS covers hardware revisions with
different calibration sources.

**Why a hotplug script can be conditional.** In `package/base-files/files/sbin/hotplug-call` each
`/etc/hotplug.d/firmware/*` script is *sourced* in a subshell. That is why every in-tree script is
mode `100644`, and why `exit` only leaves that script. procd's `load-firmware` (`hotplug.json`) then
`stat()`s `/lib/firmware/$FIRMWARE`. If the file is missing, procd completes the sysfs request with no
data. So `caldata_extract …; caldata_valid "<magic>" || rm -f /lib/firmware/$FIRMWARE` sends the
driver down the same path as if no script existed, and it falls through to EEPROM. A board missing
from a script's inner `case` likewise gets no file.

`caldata_valid` compares `hexdump -n 2 -e '1/1 "%02x"'`, i.e. bytes in file order and not a host-endian
u16. A QCA9887 cal blob begins with its little-endian length 0x0844 (2116), so the magic is `"4408"`
on big-endian ath79 too. As of 25.12 and `main` the only other user is ath79/generic's DIR-842 pre-cal (`"202f"`). On 24.10,
ipq40xx `meraki,mr33|meraki,mr74` also use `caldata_valid "4408"` on a 0x844-byte QCA9887 blob, which
confirms the magic independently.

**openwrt-24.10 (checked 2026-10-22, #25672).** 24.10 pins ath10k-ct `ac71b14dc93a` (`CT_KVER=-6.10`),
not 25.12's `bb84e1597474`/`-6.18`, and `ath10k_download_cal_data()` there has the same order. The
cal file comes through `firmware_request_nowarn()`, and `generic/config-6.6` sets
`FW_LOADER_USER_HELPER(_FALLBACK)=y`. When the file is missing, procd (24.10 pin `c59f2d80`) writes
`loading` 1 then 0 with no data. In v6.6, `fw_map_paged_buf()` then returns 0 with `data == NULL`, and
`fw_load_sysfs_fallback()` turns that into `-ENOMEM`, so ath10k carries on to DT and then EEPROM.
That kernel step is what makes "missing file == no script" true.

The GL-E750 is set up differently on 24.10. Its DTS has no `wifi@0,0` node under `&pcie0` at all,
so no nvmem cell can pre-empt the file. Its 5 GHz MAC comes from `nand/base-files/etc/hotplug.d/ieee80211/10-fix-wifi-mac`
(`art` 0x0 + 2), a script `main` deleted in favour of nvmem `<&macaddr_art_0 2>`, which gives the same
address. The cal-file script ports to 24.10 unchanged.

Related: [[ath10k-calibration-variant-bdf-check]] covers the board-data (BDF) side, which is a separate
lookup from calibration.
