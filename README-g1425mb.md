# G-1425-MB device support (6.18 development branch)

This branch carries the Nokia G-1425-MB source changes on top of OpenWrt main.
The 25.12 stable branch is in `openwrt-25.12` (kernel 6.12) and is a separate
porting target.

## Private files (deliberately not in this repository)

The following are per-unit/proprietary and must be supplied from the owner's
own stock rootfs or a private backup; they are ignored by `.gitignore`:

```text
package/g1425mb-dxs-firmware/files/airoha-voice/DXS_FW.bin
package/g1425mb-dxs-firmware/files/airoha-voice/DXS_BBD_IBB12.bin
package/utils/g1425mb-wifi/files/etc/wifi_cal/2g.bin
package/utils/g1425mb-wifi/files/etc/wifi_cal/5g.bin
```

Do not publish images built with the DXS firmware package. The
`g1425mb-dxs-firmware` package is local/private by design.

## Local build overrides

`local-source-overrides.md` and the package/tool Makefile changes used to
reach mirrors from this sandbox are local build convenience only and are not
committed here. They can be re-applied on a build host that cannot reach the
official OpenWrt download hosts.

## Current state

- This branch is the 6.18 development line; the `openwrt-25.12` worktree is
  the 6.12 stable port target.
- The G-1425-MB single-A DTS is
  `target/linux/econet/dts/en7528_nokia_g1425-mb-single-a.dts`.
- `target/linux/econet/base-files/etc/uci-defaults/94-g1425mb-single-a-wan`
  configures the single-A WAN/web defaults on first boot.
