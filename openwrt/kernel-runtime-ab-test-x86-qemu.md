---
name: kernel-runtime-ab-test-x86-qemu
type: tooling
description: a generic-patch behaviour change (netfilter, bridge, net core) is runtime-testable A/B in ~5 min — base and PR generic series on the pinned tag, x86_64 allnoconfig+fragment bzImage in ~70 s each with host gcc, booted under qemu-system-x86_64 (TCG, no /dev/kvm) with an initramfs of host bash/ip/nft plus their ldd libs and a netns topology in /init
learned: openwrt/openwrt#25679, 2026-10-12
verified: command -v qemu-system-x86_64 nft ip gcc; ls /dev/kvm busybox   # kvm and busybox absent
---

The recipe below answered "does the PR still offload this flow" for #25679 with a table, not
an argument. Each step is in the form that worked.

1. **Trees.** Extract the tag and make hard-linked copies:
   `git --git-dir=$LINUX_GIT archive v6.18.55 | tar x -C k`, then `cp -al k gen_base` and
   `cp -al k gen_pr`.
   - Replay generic backport → pending → hack (`LC_ALL=C`, `patch -F0`, no `-s`). Take the base
     series from `git archive upstream/main target/linux/generic` and the PR series from the
     worktree. See [[kernel-patch-apply-check-without-buildroot]].
   - Copy `generic/files` and `files-<X.Y>` in first.
   - `cp -a` onto a file that already exists *writes through the hard link* into every tree.
     So first check that no overlay path exists in the tag: `comm -12` against
     `git ls-tree -r --name-only <tag>`. It was empty for 6.18.55.
2. **Build** out of tree, ~67 s each on 16 cores:
   `make O=kb allnoconfig; scripts/kconfig/merge_config.sh -m -O kb kb/.config frag; make O=kb olddefconfig; make O=kb -j16 bzImage`.
   - Fragment for flowtable work: `64BIT PRINTK TTY SERIAL_8250 SERIAL_8250_CONSOLE BLK_DEV_INITRD DEVTMPFS DEVTMPFS_MOUNT PROC_FS SYSFS TMPFS SHMEM BINFMT_ELF BINFMT_SCRIPT MULTIUSER FUTEX EPOLL SIGNALFD TIMERFD EVENTFD RSEQ NET UNIX INET PACKET NETDEVICES VETH NAMESPACES NET_NS BRIDGE NET_INGRESS NETFILTER NETFILTER_ADVANCED NETFILTER_INGRESS NF_CONNTRACK NF_CONNTRACK_PROCFS NF_TABLES NF_TABLES_INET NF_TABLES_NETDEV NFT_CT NF_FLOW_TABLE NF_FLOW_TABLE_INET NF_FLOW_TABLE_PROCFS NFT_FLOW_OFFLOAD`.
   - `NETFILTER_XTABLES IP_NF_IPTABLES NETFILTER_XT_TARGET_FLOWOFFLOAD` also compiles OpenWrt's
     `hack-6.18/650`.
   - Afterwards, grep that every fragment symbol landed `=y`.
3. **Initramfs.** There is no busybox and nothing static on the host. Copy `/usr/bin/{bash,ip,nft,ping,cat,grep,sleep,seq,…}` and every path `ldd` prints. Host glibc runs fine on that kernel.
   - `/init` is a bash script.
   - `ip netns add` works once tmpfs is mounted on `/run`.
   - Pack with `find . | cpio -o -H newc`.
4. **Boot** (~20 s under TCG):
   `qemu-system-x86_64 -nographic -no-reboot -m 1024 -smp 2 -kernel bzImage -initrd x.cpio -append "console=ttyS0 rdinit=/init panic=-1 quiet"`.
   - End `/init` with `exit 0`. `poweroff -f` only halts, because there is no ACPI, and the run
     sits until `timeout`. Exiting init panics, `panic=-1` reboots, and `-no-reboot` turns that
     into qemu exiting.
5. **Traffic without nc or iperf.**
   - Send one-way UDP with bash: `exec 3>/dev/udp/<ip>/<port>; echo x >&3`. One fd is one
     5-tuple, and the second datagram of a confirmed ct triggers `flow add`.
   - Offload state is the `[OFFLOAD]` flag in `/proc/net/nf_conntrack`.
   - Count frames on the wire with `/sys/class/net/<veth>/statistics/tx_packets`.
6. **nft 1.1.7 gotcha.** A one-line nested `table ip f { chain o { type filter hook output priority 0; … drop; } }` fails to parse (`unexpected '}'`). Write rulesets multi-line.

Related: [[kernel-driver-compile-check-on-host]] (single `.o` compile) and
[[aarch64-userspace-qemu-system-test-harness]] (aarch64 userspace on the clone's prebuilt
kernel).
