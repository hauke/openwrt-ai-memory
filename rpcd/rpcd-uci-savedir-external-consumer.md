---
name: rpcd-uci-savedir-external-consumer
type: subsystem
description: openwrt/packages strongswan writes into /tmp/run/rpcd/uci-<LuCI session id>, so changing how rpcd names delta dirs affects luci-app-strongswan-swanctl
learned: openwrt/rpcd#43, 2026-10-03
verified: gh api -X GET search/code -f q='"rpcd/uci-" org:openwrt' -q '.items[] | .repository.full_name + " " + .path'
---

`net/strongswan/files/usr/libexec/strongswan/migrate-ipsec-to-swanctl` in
openwrt/packages (added 2026-09-30) runs `mkdir -p /tmp/run/rpcd/uci-${session}`
and `mv /tmp/.uci/ipsec` into it. This stages the migrated config as pending
changes of the caller's LuCI session. The session id comes from
luci-app-strongswan-swanctl's `swanctl.js`:
`fs.exec('/etc/init.d/swanctl', ['migrate', L.env.sessionid])`.
The writes into rpcd's directory came in with packages `d5f33e6410cf`
("strongswan: support optional UCI session staging in
migrate-ipsec-to-swanctl").

The route that does not depend on rpcd's layout is its uci ubus API with
`ubus_rpc_session`. I tested this against old and new rpcd:
- `revert`, then `get` + `delete` of every section, then `add` with `name`,
  `type` and `values` (JSON arrays become uci lists via `uci_add_list()`).
- A root script started through LuCI's `file.exec` can make these calls,
  because rpcd defers the exec reply (`ubus_defer_request`) and keeps serving
  ubus in the meantime.
- `revert` needs uci *write* ACL.
- `uci export` names anonymous sections unless `-N` is passed (the CLI
  default is `-n`, and `config_load` uses `-n` too).

On 2026-10-03 this was the only consumer outside rpcd of the `uci-<x>` layout.
A GitHub code search of the openwrt org for `rpcd/uci-`, `run/rpcd/uci`,
`/tmp/run/rpcd`, `/var/run/rpcd` and `rpcd/sessions`, plus `rg` over the
sibling checkouts, found nothing else. Re-run the `verified:` search before
relying on that.

A PR that renames or relocates the per-session delta dir has to account for
this script.

See also [[rpcd-reload-keeps-sessions-and-uci-deltas]].
