---
name: ead-host-test-and-daemon-defects
type: subsystem
description: ead builds and runs on the host (ASan client against a Python fake server, and a real daemon↔client SRP login over veth); the shipped daemon needs three scratch fixes first (htons double-swap to pcap, const `password` in .rodata, a salt loop that can spin); wire sizes the client bounds must accept
learned: openwrt/openwrt#25492, 2026-10-04; client-fix matrix + branch state on #25610, 2026-10-06
verified: git show upstream/main:package/network/services/ead/src/ead.c | grep -n 'htons(ETH_P_IP)\|^static const char password\|while (memcmp(saltbuf'
---

**Packaging.** `Package/ead/install` ships only `/sbin/ead`. `ead-client` is still
compiled in CI, because the default `Build/Compile` runs the src Makefile's
`all: ead ead-client`. No target puts ead in `DEFAULT_PACKAGES`.

**Host build (~20 s per tree).** Extract the tree with
`git archive <rev> package/network/services/ead/src | tar x --strip-components=4`, then
`cd src && make CFLAGS="-O1 -g -fsanitize=address -Wno-implicit-function-declaration -Wno-implicit-int -std=gnu17 -I. -Itinysrp" LDFLAGS=-fsanitize=address`.
This builds both binaries; the daemon links the host `-lpcap`.

**Client test.** Bind a Python UDP server to `127.0.0.1:56026` and run
`ead-client -b 127.0.0.1 0001 user:pw`. Header is `>IIIHHI`: magic `3671771902`, len,
type, nid, sid, ip. Reply type = request type + 1. Ending in "Client auth verify failed"
is the normal finish against a fake server.

**What the real daemon sends.** The client's bounds must accept these:
- PRIME: `msg->len` is exactly 66 (`sizeof(struct ead_msg_salt)`), with a 0-based prime
  index (`t_getprecount()` is 5).
- SEND_B: B is a full 256 bytes (`MAXPARAMLEN`), so `msg->len` is 257. A `>= MAXPARAMLEN`
  bound breaks every login.

The 66-byte reply and `ext_salt` both date from the 2008 import, so no older daemon
sends less.

**Daemon end-to-end** needs a netns (see [[sandbox-netns-veth-daemon-testing]]).
1. Run `ead -d veth1 -p <passwd> -D name`. The passwd line is
   `user:$(openssl passwd -1 -salt abcdefgh pw):0:0:...`.
2. Run the client with `-s 10.9.0.2 -b 10.9.0.255`. The daemon ignores anything that is
   not an Ethernet broadcast, so `lo` never works.

Before it answers, a *scratch copy* of `ead.c` needs these changes, all pre-existing on
`main` as of 2026-10-04:
1. `pcap_set_protocol_linux(p, htons(ETH_P_IP))`: libpcap expects host order and does its
   own `htons` (`pcap_protocol()` in pcap-linux.c). On little-endian, strace shows the
   bind to proto 0x0008 and nothing is captured. Introduced by 7dfd72dfff (2018).
2. `static const char password[MAXPARAMLEN]` is written by `strncpy((char *)password…)`.
   OpenWrt's aarch64 gcc-14.4 `-Os` places it in `.rodata`, so the first matching login
   SEGVs.
3. `prepare_password()` has `do { t_random(tpe.password.data…) } while (memcmp(saltbuf, dig, 32) == 0)`.
   The body changes neither operand, and `dig` is uninitialised and only 20 bytes. It
   spun forever on the host `-O1` build.
4. Host only: add `pcap_set_immediate_mode(p, 1)`, or the GET_PRIME after
   SET_USERNAME is never delivered. This was not checked on a target.

With all four, both old and new clients log in and run commands, and a wrong password
fails.

**Keep `-Wno-implicit-int` in the host CFLAGS.** The make-level `CFLAGS` reaches
tinysrp's 1990s `configure`. Its conftest is `main(){return(0);}`, so GCC ≥ 14 without
that flag stops with "C compiler cannot create executables".

**Spoofed-reply matrix for the client bounds fix `b2cca02d4707`** (openwrt/openwrt#25610,
2026-10-06, run against both the unfixed and the fixed tree). The fake server sends each
reply below; on the unfixed tree each one trips ASan:
- PONG with `msg->len` 1480: `name[1478]` is `msgbuf[1500]`.
- PRIME with index 5 (= `t_getprecount()`) or 255, or with salt len 255.
- SEND_B with a 257-byte B, `msg->len` 1480, or `msg->len` 0 (negative-size memcpy).

The fixed client rejects all of them. A legitimate PONG, a 66-byte PRIME with index 0 or
4, and a 256-byte B still reach the auth step. The struct sizes behind those numbers:
`ead_msg` is 20, `ead_msg_pong` 2, `ead_msg_number` 1, `ead_msg_salt` 66.

**Branch state** (2026-10-06). `ead-client.c` before the fix is blob `35b67e3568` on
main, 25.12 *and* 24.10. `b2cca02d4707` picks cleanly onto 24.10, which already has the
daemon-side fix `3944c026aa`. 25.12 lacks the GCC 15/C23 fix `0161349c1b`; see
[[release-branch-toolchain-gates-backports]].
`git rev-parse upstream/openwrt-24.10:package/network/services/ead/src/ead-client.c`
