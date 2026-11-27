---
name: image-recipe-device-vars-verification
type: tooling
description: `DEVICE_VARS` are not reset between devices, so a device that skips a variable inherits the previous recipe's value; and a recipe refactor can be proven a no-op offline with a `DUMP=1 V=s` profile diff plus a ~50-line replica of image.mk that runs the real `Build/` define
learned: openwrt/openwrt#25506, 2026-10-05
verified: grep -n 'define Device/InitProfile' -A40 include/image.mk (resets a fixed list only); control run of the replica without the clears gave the WAX300H `[84 e1 81 e1 …]`
---

**Inheritance.**
- `Device/InitProfile` and `Device/Init` in `include/image.mk` reset only their own
  fixed variable lists. A target's `Device/Default` may clear more: mediatek clears
  `NETGEAR_ENC_*`, for example.
- Any other `DEVICE_VARS` entry keeps the last value assigned by an earlier device in
  file order. `Device/ExportVar` then bakes that value into the next device's
  target-specific variables.
- So a shared Build step that reads optional per-device variables needs them cleared
  in `Device/Default` or in the shared `Device/*-common` recipe. Without that, a model
  ID or a hardware list silently leaks into the next device's image (#25506 clears
  them in the common recipe).

**Metadata diff, under a second, without a `.config`:**

```sh
git archive <rev> | tar x -C $SCRATCHPAD/d/<rev>
make -s -C target/linux/<t> DUMP=1 SUBTARGET=<st> TOPDIR=$SCRATCHPAD/d/<rev> V=s 2>/dev/null > <rev>.txt
diff base.txt head.txt
```

- Without `V=s` you get only the target header.
- The header itself (arch, CPU type) is wrong without a `.config`. Only the
  `Target-Profile:` blocks are trustworthy: title, packages, `SupportedDevices`,
  `hasImageMetadata`.
- `IMAGE/*` recipes are not in the dump.

**Recipe expansion: build a replica, because CI never builds images.**
- Copy `split_args`, `build_cmd`, `concat_cmd` and `Device/ExportVar`/`Device/Export`
  verbatim from `include/image.mk`.
- `awk` the `Build/<x>` and `Device/<x>` defines out of the `.mk` file, stub the other
  build steps, and point `TOPDIR` at the checkout so the real `scripts/` run.
- The image rule must be emitted through `$$(eval $$(call Device/Build/image,…))`,
  as `Device/Build` does. A plain `$(call …)` expands `$(IMAGE/…)` before the device's
  assignments have been parsed, and the recipe comes out silently empty.
- Run it at base and head, then diff the artefacts (e.g. the generated `.its`).
- Always add a control run with the suspicious lines removed, to prove the replica can
  detect the difference.

See also [[artifact-rules-image-rootfs]], [[device-name-vs-board-name]],
[[ci-builds-one-subtarget-per-target]].
