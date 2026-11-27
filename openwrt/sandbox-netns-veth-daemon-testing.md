---
name: sandbox-netns-veth-daemon-testing
type: tooling
description: `unshare -rn` works in the review sandbox and gives a private netns with fake root, so veth pairs, raw pcap sockets, tcpdump, strace and gdb-attach all work — enough to run a network daemon and its client end to end on the host
learned: openwrt/openwrt#25492, 2026-10-04
verified: unshare -rn sh -c 'ip link add veth0 type veth peer name veth1 && echo ok'
---

The sandbox runs as uid 1000, but `unshare -rn ./script.sh` gives the script uid 0 in a
fresh network namespace. Inside it, `ip link add veth0 type veth peer name veth1`,
addresses, `tcpdump -ni veth1 -w f.pcap`, pcap/AF_PACKET sockets, `strace -f` and
`gdb -p <pid> -batch -ex bt` all work. Host `/usr/include/pcap.h` and `libpcap.so` are
present, and so are `tcpdump`, `tshark`, `gdb` and `strace`.

Practical points:
- Put the whole scenario in one script run under `unshare`. The namespace dies with it.
- Bring `lo` up yourself with `ip link set lo up`.
- Use `exec > file 2>&1` and read the file afterwards. A `pkill -f` pattern or `kill %1`
  inside the script took down the `unshare` and lost the output (exit 144) twice.
- A daemon that filters on Ethernet broadcast (ead) needs a veth pair. On `lo` the
  destination MAC is all zeroes.
- Kill daemons by `$!`, plus `ps -o pid= --ppid $PID` for their forked children.

Example: [[ead-host-test-and-daemon-defects]].
