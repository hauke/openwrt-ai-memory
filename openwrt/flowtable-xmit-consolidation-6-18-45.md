---
name: flowtable-xmit-consolidation-6-18-45
type: subsystem
description: 6.18.45 backported the netfilter flowtable "consolidate xmit path" rework as a Stable-dep-of, which makes XMIT_NEIGH depend on a stored out.ifindex; when forward-path discovery fails (wifi with 802.3 encap offload, DEV_PATH_MTK_WDMA) that ifindex is 0 and every offloaded packet is dropped with a flow teardown — 6.18-only, not in 6.12 stable
learned: openwrt/openwrt#24800, 2026-09-02; outcome corrected #25679, 2026-10-12
verified: git --git-dir=$HARNESS/linux.git log --oneline stable/linux-6.12.y --grep='consolidate xmit path'   # empty: 6.12 does not carry it
---

`25d40cf9dab1` in **v6.18.45** (mainline `b5964aac51e0`, pulled in only as
`Stable-dep-of: 8aecf0bbcc72`, the `skb_dst_set_noref()` CVE fix) rewrites the
`FLOW_OFFLOAD_XMIT_NEIGH` egress from

```c
skb->dev = rt->dst.dev; neigh_xmit(NEIGH_ARP_TABLE, outdev, &nexthop, skb);
```

to `dev_get_by_index_rcu(net, tuplehash->tuple.ifidx)` + `dev_hard_header()` +
`dev_queue_xmit()` (`nf_flow_table_ip.c:466` and `:771` at v6.18.49). The ifindex comes
from `route->tuple[dir].out.ifindex` (`nf_flow_table_core.c:135`), and **the only
assignment for a NEIGH flow is in `nft_dev_forward_path()`**
(`nf_flow_table_path.c:206`, added by the companion fix `99ec511f258e`), guarded by
`if (info.outdev)`. `nft_default_forward_path()` sets `in.ifindex`, `dst` and
`xmit_type` — never `out.ifindex`.

So when `dev_fill_forward_path()` fails or the parse gives up, `ifidx` stays 0,
`dev_get_by_index_rcu(net, 0)` is NULL and the hook does
`flow_offload_teardown(flow); return NF_DROP;`. `flow_offload_lookup()` skips
torn-down flows, so it is *one* lost packet per re-offload cycle, not a hard break:
UDP/DNS/WireGuard visibly suffer, TCP retransmits. Pre-.45 a failed discovery was
harmless because NEIGH just used `rt->dst.dev`.

**Why it is a wifi symptom on OpenWrt.** Two independent ways to get no `outdev`:

- mt76 with hardware encap offload (mt7915/mt7986/filogic) puts the AP netdev on
  `ieee80211_dataif_8023_ops`, whose `.ndo_fill_forward_path` returns **`-EOPNOTSUPP`
  when the driver has no `net_fill_forward_path`** (`net/mac80211/iface.c:1001` at v7.2 —
  read the *backports* version, the mac80211 package, not the kernel tree);
  `dev_fill_forward_path()` turns any negative return into `-1` and discards the stack.
- with WED the driver *does* implement it and the stack ends in `DEV_PATH_MTK_WDMA`,
  which `nft_dev_path_info()` handles in its `default:` arm — `info->indev = NULL`
  (`nf_flow_table_path.c:160`), hence `outdev` NULL too.

Wired clients resolve `br-lan → DSA user port`, the `DEV_PATH_BRIDGE` arm sets
`FLOW_OFFLOAD_XMIT_DIRECT` and a valid `out.ifindex`, so they are unaffected — which is
exactly the reported signature (`sfo=0` fine; `sfo=1` broken with `wed` and `hfo` in any
combination).

**Scope and the state of upstream.** `stable/linux-6.12.y` through .107 does **not**
carry the consolidation, so 6.12 targets and the 25.12 branch are untouched and "works on
6.12" proves nothing. Stable took the two fixes tagged for it (`99ec511f258e`,
`1eb0dc458b6e`); mainline has since added `c653d5a78f34`/`18d27bed0880` (inline
vlan/pppoe encap), `a177ae30f786`/`69c54f80f4a7` (fixing those), `871df5007eda` ("bail
out if forward path cannot be discovered" — upstream's answer to this hole),
`edd51a233438` and `5be6e044bea6`, and **none of those are in any 6.18.x tag**.

The minimal restoration of pre-.45 behaviour is an `else route->tuple[dir].out.ifindex =
dst->dev->ifindex;` beside the `if (info.outdev)`.

**Outcome (#24800, merged into the PR on 2026-09-07 as
`pending-6.18/699-netfilter-flowtable-set-out-ifindex-when-the-forward.patch` plus the
xt_FLOWOFFLOAD counterpart).** The fallback is **settled** on hardware: the original
reporter ran the fixed tree on the mt6000 for 3+ days with "sfo/hfo/wed all working
well" (2026-09-12), after @jglooije had run it for a day on the same platform. And the
alternative was measured too — @SkewedZeppelin
backported the whole mainline flowtable series *including* `871df5007eda`, which stopped
the packet loss but left "flow offload never actually used for wireless … apparent high
cpu load", i.e. upstream's bail-out silently gives up the offload for every path it
cannot resolve. The fallback is the right *stopgap* when the resolver still fails for
common paths.

**CORRECTED (#25679, 2026-10-12): what merged is the fallback, not the bail-out.** #24800's
branch carried a switch to `871df5007eda` + a WDMA patch on 2026-09-15 (`856b46cfd8`,
`2f2083c279`, reachable only from `refs/heads/pr/24800`), but the commit that landed on `main`
on 2026-09-16 is `aa9479b02e1f` ("kernel: netfilter: fix flow offload with an unknown
forward path") = `pending-6.18/699-…`, the `dst->dev` fallback. And upstream's bail-out is
*not* simply "the better end state" for OpenWrt: it also rejects flows whose discovered
device is not registered in the flowtable, which is every bridged host under fw4 soft
offload — see [[fw4-soft-offload-flowtable-lists-bridge-not-ports]]. Separately, 699 itself
causes a zero-MAC flood: towards an INCOMPLETE/FAILED neighbour the flow is offloaded as
NEIGH on `br-lan` and xmit takes `neigh->ha` (all zero) without a state check
(`nf_flow_table_ip.c:471-476` assembled 6.18.55; mainline has no state check either) —
reproduced, 200/200 datagrams flooded out of the bridge port.

**The xt_FLOWOFFLOAD copy needs a second fix that is easy to miss.**
`xt_flowoffload_route()` gates *both* `nf_dev_forward_path()` calls on both directions
being `FLOW_OFFLOAD_XMIT_NEIGH`, so with an xfrm dst in one direction neither runs and
the NEIGH direction keeps `out.ifindex == 0` even with the fallback in place. Upstream
split that condition in `2bdc536c9da7`; doing the same in the hack is safe, because the
only later user of the `devs[]` array the call overwrites
(`xt_flowoffload_check_device()`) returns early on `NULL`.

**No clean cherry-pick exists.** `stable/linux-6.18.y` is at exactly `v6.18.49` with
nothing queued behind it; `871df5007eda` fails 5 of its 9 hunks on a v6.18.49 tree
(it needs `ab427db17885`/`d30301ba4b07` IPIP accel, `f19fd12143db`, `95133a416809`,
`5592223f3d4e`), and its semantics are "do not offload" where 6.18.44 offloaded
successfully. An adapted patch is the only route.

**OpenWrt's `xt_FLOWOFFLOAD` hack has the same bug in its own fork of the code.**
`hack-6.18/650-netfilter-add-xt_FLOWOFFLOAD-target.patch` carries private copies of
`nf_default_forward_path()`/`nf_dev_forward_path()` that set
`route->tuple[dir].out.ifindex` **only inside the `XMIT_DIRECT` branch** — it never got
upstream's `99ec511f258e` — and the module calls `nf_flow_offload_ip_hook()` directly.
So every `-j FLOWOFFLOAD` flow that stays NEIGH is dropped on 6.18.45+;
`kmod-ipt-offload` still builds it and fw3 (`firewall3/defaults.c:260`) emits the target
for `option flow_offloading 1`. That one is OpenWrt's to fix. The other netfilter
patches are clean: on a non-airoha target nothing patches
`nf_flow_table_ip.c`/`nf_flow_table_path.c`, and `pending-6.18/700-…`/`701-…` only touch
`nf_flow_table_core.c` (a NETDEV_DOWN notifier), `nft_flow_offload.c` and
`nf_tables_api.c`.

## Upstream's own cure, posted 2026-09-14 (`[PATCH nf,v2]`)

Pablo's `net: update dev_fill_forward_path() to handle mac80211 special case`
(`Fixes: b5964aac51e0`, Message-ID `20260914123334.1964397-1-pablo@netfilter.org`,
fetched via patchwork — see [[linux-git-origin-master-not-local-master]]) confirms the
diagnosis in this note: the consolidation removed the fallback that mac80211 relied on.
`ieee80211_netdev_fill_forward_path()` returns **1** instead of `-EOPNOTSUPP` when the
driver has no `net_fill_forward_path`, and `dev_fill_forward_path()` treats `ret > 0` as
"this device terminates the path". Three things to know before carrying it:

- **It does not apply to 6.18.** It is against nf-next, where `5deda60c56ee` ("net: do
  not advance stack index from `dev_fwd_path()`") moved the `num_paths++` out of the
  helper. 6.18 still has `int k = stack->num_paths++;` inside `dev_fwd_path()`, so the
  `out:` label goes *after* the second `dev_fwd_path()` call instead of before it —
  otherwise the terminal entry consumes a second slot. Compile-tested in that form on
  v6.18.51.
- **The mac80211 half is a package patch, not a kernel patch.** No target sets
  `CONFIG_MAC80211`; the code that ships is `package/kernel/mac80211` (backports 7.2,
  `net/mac80211/iface.c:1001`, same `return -EOPNOTSUPP;`).
- **It does not retire the `dst->dev` fallback, and on filogic it does nothing at all.**
  mt76 registers `.net_fill_forward_path` inside `#ifdef CONFIG_NET_MEDIATEK_SOC_WED`
  (`mt7915/main.c`), and every mediatek subtarget sets that symbol — so
  `ieee80211_netdev_fill_forward_path()` never reaches the new `return 1` there. With WED
  active the driver fills `DEV_PATH_MTK_WDMA` and sets `ctx->dev = NULL`, which
  `nft_dev_path_info()` still handles in its `default:` arm (`indev = NULL`); with WED
  inactive it returns `-ENODEV`, a hard failure for the walk. Either way `out.ifindex`
  stays 0 without the fallback, as it does whenever `br_fill_forward_path()` fails
  (missing fdb entry, bridge-port ingress, vlan mode). Upstream's patch is what helps
  drivers that register no callback at all — ath9k/ath1xk, rtw88, mt76 without WED.
- **The mac80211 half needs the kernel half on *every* series, not just the one you are
  bumping.** `package/kernel/mac80211` is built for all targets, and 6.12.108's
  `dev_fill_forward_path()` is byte-identical to 6.18.51's, `WARN_ON_ONCE(last_dev ==
  ctx.dev)` included — a `return 1` on a kernel without the companion patch trips that
  WARN and fails the lookup. Carry the `dev.c` patch in `pending-6.12` *and*
  `pending-6.18`, and order the kernel commit before the package commit.

It also changes which device transmits wifi flows: the fallback uses `dst->dev` (the
bridge), the upstream fix makes it the wifi netdev.

## The rest of the mainline follow-ups, screened against 6.18.51 (2026-09-15)

Of the flowtable fixes merged to mainline after v6.18, only two are both *missing from
6.18.x* and *fix a commit 6.18 has* — screened by subject, see
[[kernel-bump-semantic-overlap-audit]]:

- `e052f920773b` "flowtable: avoid num_encaps underflow on bridge VLAN untag"
  (`Fixes: e990cef6516d`, v7.2-rc1): a `u8` post-decrement inside `WARN_ON_ONCE()` wraps
  `num_encaps` to 255, after which `nft_dev_forward_path()` walks a 2-entry array 255
  times. Applies to 6.18.51 with an offset only.
- `baa3c65435fb` "flowtable: use `skb_pull_rcsum()` to pop vlan/pppoe header"
  (`Fixes: 4cd91f7c290f`, `72efd585f714`, v7.1-rc3): 6.18.51's `nf_flow_encap_pop()`
  still uses `__skb_pull()`/`skb_pull()`, so `CHECKSUM_COMPLETE` skbs keep a stale
  checksum on offloaded PPPoE and double-tagged VLAN flows. Offset only.

`edd51a233438` ("tear down flow entries with stale dst from GC") is a behaviour
improvement worth considering for WED users. `53b3e60edb67` (the OpenWrt-reported
"WED WiFi drops after ~300 s": `cmpxchg()` compared a *relative* `nf_ct_expires()`
against the *absolute* `ct->timeout`) and `e409c23c2d06` are **already in 6.18.x**.
`5be6e044bea6` and `871df5007eda` need the forward-path rework and do not apply.

See [[kernel-bump-semantic-overlap-audit]] for the sweep that
surfaces this class, and [[mt76-mcu-skb-panic-not-kernel]] for the other kind of
"your bump broke my filogic board" report.
