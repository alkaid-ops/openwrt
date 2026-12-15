# Nokia G-1425-MB 25.12 (kernel 6.12) port notes

Branch: `g1425mb/openwrt-25.12-port2` (WIP, pushed; ff-only merged into `g1425mb/openwrt-25.12`)
Base: OpenWrt `openwrt-25.12` `ca1f530f` (2026-12-14)
Target: `econet/en7528`, device `nokia_g1425-mb-single-a`
Kernel: 6.12.121
Tag: `g1425mb-openwrt-25.12-prehw-20261216` (pre-hardware-verification)

This tree was produced by porting the source-only device support from
`openwrt-build` (`g1425mb/openwrt-main`, commit `9a676c77`) to 25.12.
No image was flashed, no running device was touched, and this WIP branch is pushed separately from the clean integration branch.

## 1. Files copied from the 6.18 tree

Public/source-safe only:

- `target/linux/econet/en7528/` (`target.mk`, `profiles/00-default.mk`,
  `config-6.18` copied as `config-6.12` after adapting symbols)
- `target/linux/econet/dts/en7528*.dts` and `en7528*.dtsi` (all public
  EN7528 DTS files, including the three Nokia G-1425-MB variants)
- `target/linux/econet/image/`:
  `Makefile`, `tclinux-trx.sh`, `en7528.mk`, `tclinux-hdr2.py`,
  `tclinux-hdr3.py`, `econet-wdt-jump.py`
- `target/linux/econet/base-files/` board files used by the G-1425-MB:
  `etc/board.d/01_leds`, `etc/board.d/02_network`,
  `etc/init.d/openwrt_data`, `etc/rc.button/*`,
  `etc/uci-defaults/9[234]-g1425mb-*`, `lib/functions/econet.sh`,
  `lib/preinit/20_econet_eth`, `lib/preinit/21_g1425mb_diag`,
  `lib/upgrade/platform.sh`, `www/index.html`
- `target/linux/econet/files/drivers/mtd/nand/en75_bmt.c`
- `package/en75xx-voip/` (source + patches; added a 6.12 hrtimer patch)
- `package/g1425mb-fxs/`, `g1425mb-gpon/`, `g1425mb-gpon-onu/`,
  `g1425mb-omci/`, `g1425mb-dxs-firmware/` (Makefile only),
  `package/utils/g1425mb-boot/`, `package/utils/g1425mb-wifi/`
- `package/kernel/econet-eth/{Makefile,patches}` (updated to the
  3ba0abe3 source the 6.18 patches expect)
- `package/system/procd/patches/001-watchdog-15s-default.patch`

Deliberately **not** copied / not committed:

- `package/g1425mb-dxs-firmware/files/airoha-voice/*.bin`
- `package/utils/g1425mb-wifi/files/etc/wifi_cal/*.bin`
- `local-source-overrides.md`, `dl.sha256`, package/tool/toolchain local
  source overrides from `openwrt-build`.

`.gitignore` now ignores the four private blob paths, matching the 6.18
tree.

## 2. Target and image changes

- `target/linux/econet/Makefile`: `SUBTARGETS:=en751221 en7528`,
  `KERNEL_PATCHVER:=6.12` unchanged.
- `target/linux/econet/en7528/config-6.12`: adapted from
  `config-6.18`; enables `CONFIG_PINCTRL_AIROHA`,
  `CONFIG_PINCTRL_AIROHA_EN7528` and `CONFIG_AIROHA_WATCHDOG`.
- `target/linux/econet/image/Makefile`: 6.18 version, adding
  HDR3/HDR2/watchdog image builders and `BLOCKSIZE/PAGESIZE`.
- `target/linux/econet/image/en751221.mk`: added `TRX_ENDIAN := be`
  because the newer `image/Makefile` requires it.
- `en7528.mk` is unchanged from 6.18 and still defines all EN7528
  devices; `nokia_g1425-mb-single-a` produces
  `slot_a_install.bin`, `ubi.bin`, `sysupgrade.bin` and a raw
  `kernel.bin`.

## 3. Kernel 6.12 patches

The 16 upstream 25.12 patches under `target/linux/econet/patches-6.12`
were kept unmodified.

New/applicable patches added:

| Patch | Note |
|---|---|
| `017-clk-en7523-add-en7523-reset-map.patch` | Adapted from 6.18 017. 6.12 already had `en7523_reset_register()`, so this only adds `en7523_rst_map` and wires it into `en7523_data.reset`. |
| `018-v6.19rc1-dt-bindings-clock-airoha-Add-reset-support-to-EN7523.patch` | Added from 6.18. |
| `020-v6.19rc1-dt-bindings-clock-airoha-Add-reset-support-to-EN7523.patch` | Adds `dt-bindings/reset/airoha,en7523-reset.h`. |
| `029-05 .. 029-13` | Airoha SNFI/SPI fixes for NAND, applied cleanly. |
| `032-v7.1-PCI-Prevent-assignment-to-unsupported-bridge-windows.patch` | PCI bridge window fix, applied. |
| `033-01-v7.2-dt-bindings-phy-Document-PCIe-PHY...` | Binding doc. |
| `033-02-phy-econet-add-pcie-phy.patch` | Adapted 6.18 driver addition; MAINTAINERS hunk dropped. |
| `041-pci-mediatek-add-en7528.patch` | Adapted from 6.18 041. Retrain/Gen2 quirk dropped because 6.12 lacks the needed helper/macro; EN7528 host startup, AHB window setup, MSI/INTx and OF match remain. |
| `046-net-phy-mediatek-add-en7528-phy.patch` | EN7528 GPHY ID/LED/PHY driver support. |
| `101-econet-timer-add-en7528-support.patch` | Driver replaced with the 6.18 multi-IRQ timer implementation; adds `econet,en7528-timer`. |
| `303-spi-airoha-snfi-enable-for-econet.patch` | Kconfig dependency. |
| `311-econet-add-en7528-soc.patch` | Adapted/renamed from 6.18 `100` (must run after `310-usb-enable-econet-usb`, which adds `DMA_NONCOHERENT` to `arch/mips/Kconfig`). Adds `SOC_ECONET_EN7528`, little-endian, CPS SMP and LE UART base. |
| `320-gpio-en7523-enable-for-econet-mips.patch` | GPIO Kconfig. |
| `886-uart-add-en7523-support.patch` | Adapted 6.18 Airoha 8250 UART driver addition (6.12 file/context changes). |
| `887-uart-airoha-add-econet-support.patch` | UART Kconfig dependency. |
| `914-phy-add-en7528-usb-phy-driver.patch` | USB PHY driver. |
| `915-usb-xhci-mtk-add-en7528-ltssm-quirk.patch` | xHCI timing quirk. |
| `921-en75-bmt-reserve-percent.patch` | BMT reserve percent DT property. |
| `922-phy-mediatek-ge-soc-allow-missing-gbe-led-pinctrl.patch` | Missing GBE LED pinctrl is not an error. |
| `103-pinctrl-core-add-pinfunction-api.patch` | Backports the small 6.18 `pinmux_generic_add_pinfunction()` core helper. 6.12 already has `struct pinfunction`, `PINCTRL_PINFUNCTION` and the generic group/function radix trees; this adds the pinfunction registration variant and turns `pinmux_generic_add_function()` into a wrapper around it. The helper copies the static `struct pinfunction` into 6.12's existing embedded `struct function_desc`, so the rest of the 6.12 pinmux core is unchanged. |
| `104-pinctrl-airoha-add-en7528-support.patch` | Adds the full upstream Airoha pinctrl driver state from the 6.18 tree: `drivers/pinctrl/airoha/{Kconfig,Makefile,airoha-common.h,pinctrl-airoha.c,pinctrl-en7528.c}`, plus the `drivers/pinctrl/{Kconfig,Makefile}` hooks. Only the shared core and EN7528 variant are included (no AN7563/AN7581/AN7583/EN7523). Three 6.12 API adaptations: embedded `desc->func` access, int-returning `gpio_chip.set` (void adapter), and `PIN_CONFIG_OUTPUT` instead of `PIN_CONFIG_LEVEL`. Matches `econet,en7528-pinctrl`. |
| `920-watchdog-airoha-add-driver.patch` | Adds `drivers/watchdog/airoha_wdt.c` and Kconfig/Makefile entries, with the `ECONET` dependency extension. The imported driver already contains the initial-timeout clamp to `max_timeout` for the 500/540 MHz EN7528 SCU bus clock. Matches `airoha,en7581-wdt`, which the G-1425-MB DTS already uses. |
| `041-pci-mediatek-add-en7528.patch` | EN7528 PCIe host support, now including the Gen2 retrain quirk. 6.12 already exports `pcie_retrain_link()` and the `rwsem_read` guard, so the 6.18 `MTK_PCIE_RETRAIN` path is backported instead of omitted. |

Unapplied 6.18-only reference patches remain under
`target/linux/econet/patches-6.12/WIP/`:

- `030` (EN751221 PCIe DTS), `031-02` (EN751221 clk/reset),
  `034`/`035`/`036` (mediatek PCIe/AN7583 quirks). They are not needed
  for the EN7528 build.
- There is no `923` rdinit patch: 6.12 `rest_init()` does not print the
  `check access for rdinit=...` warning at all (the 6.18 text was added
  later), so the 6.18 patch has no 6.12 equivalent/need.
- The old incremental pinctrl patches (`042-05`, `043-01`, `043-02`,
  `044-*`, `045-*`, `102`) and the old watchdog patches (`920`,
  `921-watchdog-...`) were the 6.18 reference series; the final driver
  state is now applied by `104` and `920`. They are kept under
  `WIP/6.18-reference/` only as provenance and are not applied.

## 4. Package-side 6.12 fixes

- `package/en75xx-voip/patches/009-linux-6.12-hrtimer-init.patch`:
  vendor `drv_tapi_dxs` used `hrtimer_setup()` (6.15+); 6.12 uses
  `hrtimer_init()` plus assigning `.function`.
- `package/g1425mb-gpon/src/i2c-en7528-sif.c`: replaced
  `i2c_10bit_addr_{hi,lo}_from_msg()` (not in 6.12) with the
  equivalent byte construction.
- `g1425mb-dxs-firmware` and `g1425mb-wifi`: install rules now
  build an empty package when the private blobs are absent, with a
  warning, so a public image can be built. Runtime voice/WiFi
  calibration requires the user-provided blobs.

## 5. Build configuration and commands

Reference `.config` (not committed; `.config` is gitignored):

```text
CONFIG_TARGET_econet=y
CONFIG_TARGET_econet_en7528=y
CONFIG_TARGET_PROFILE="DEVICE_nokia_g1425-mb-single-a"
CONFIG_TARGET_DEVICE_econet_en7528_DEVICE_nokia_g1425-mb-single-a=y
CONFIG_TOOLCHAINOPTS=y
CONFIG_GCC_USE_VERSION_15=y
CONFIG_GCC_VERSION="15.3.0"
```

Feeds used for the build (local `feeds.conf`, GitHub mirrors because
`git.openwrt.org` TLS fails in this sandbox):

```text
src-git packages https://github.com/openwrt/packages.git;openwrt-25.12
src-git luci https://github.com/openwrt/luci.git;openwrt-25.12
```

```sh
./scripts/feeds update -a
./scripts/feeds install -a -p packages -p luci

umask 022
make world -j28
```

Kernel-only iteration used:

```sh
make target/linux/compile -j28
# or, for a single package:
make package/g1425mb-gpon/compile V=s -j1
```

Output:

```text
bin/targets/econet/en7528/openwrt-econet-en7528-nokia_g1425-mb-single-a-kernel.bin
bin/targets/econet/en7528/openwrt-econet-en7528-nokia_g1425-mb-single-a-squashfs-slot_a_install.bin
bin/targets/econet/en7528/openwrt-econet-en7528-nokia_g1425-mb-single-a-squashfs-ubi.bin
bin/targets/econet/en7528/openwrt-econet-en7528-nokia_g1425-mb-single-a-squashfs-sysupgrade.bin
```

## 6. Results

- Kernel 6.12.121 compiled successfully; `vmlinux` and
  `arch/mips/boot/vmlinuz.bin` were produced.
- `CONFIG_PINCTRL_AIROHA=y`, `CONFIG_PINCTRL_AIROHA_EN7528=y` and
  `CONFIG_AIROHA_WATCHDOG=y` are present in the final kernel
  `.config`. The linked `System.map` contains:
  `pinmux_generic_add_pinfunction`, `airoha_pinctrl_probe`,
  `airoha_pinmux_set_mux` and `airoha_wdt_probe`; the `vmlinux`
  string table contains `pinctrl-airoha-en7528`,
  `econet,en7528-pinctrl` and `airoha,en7581-wdt`.
- All selected user-space and custom packages compiled, including
  `g1425mb-*`, `en75xx-voip`, `g1425mb-gpon`, `g1425mb-gpon-onu`,
  `g1425mb-omci`, `mac80211` (backports 6.18.67), `mt76`
  (2026.03.19), `hostapd/wpad`, `nftables`, and LuCI.
- `make world -j24` completed with `rc=0` on 2026-12-16; log:
  `/tmp/opencode/openwrt-25.12-world.log`.
- The PCIe host controller is now actually built:
  `CONFIG_PCIE_MEDIATEK=y`. The 6.18 Kconfig dependency is backported
  to include `ECONET`, otherwise 6.12 `oldconfig` silently drops the
  driver. `pcie-mediatek.o` contains the `mtk_pcie_retrain` path, the
  strings `failed to retrain port` / `link retrained, speed %s`, and a
  call relocation from `mtk_pcie_probe` to `pcie_retrain_link`;
  `vmlinux`/`System.map` contain `pcie_retrain_link` (the static
  `mtk_pcie_retrain` itself is inlined).
- Pinctrl and watchdog remain built: `pinmux_generic_add_pinfunction`,
  `airoha_pinctrl_probe`, `airoha_pinmux_set_mux` and
  `airoha_wdt_probe` are in `System.map`; `CONFIG_PINCTRL_AIROHA`,
  `CONFIG_PINCTRL_AIROHA_EN7528` and `CONFIG_AIROHA_WATCHDOG` are `y`.
- The single-A image starts with `HDR3`, board string
  `3FE49218KJJJ02`; the UBI image is valid (`UBI#` magic).
- **This local build contains private per-unit blobs** (section 8):
  `root-econet/lib/firmware/airoha-voice/` has `DXS_FW.bin` (20168
  bytes) and `DXS_BBD_IBB12.bin` (498 bytes);
  `root-econet/etc/wifi_cal/` has `2g.bin` (512 bytes) and `5g.bin`
  (1536 bytes). The same paths/files are present in the squashfs
  inside `squashfs-ubi.bin` and `squashfs-sysupgrade.bin`, and
  `slot_a_install.bin` is the HDR3 kernel plus that same `ubi.bin`.
  The manifest lists packages only. **Do not redistribute this image.**

Final single-A artifacts (2026-12-16, local private build):

```text
kernel.bin (3452145)
  aa012c2350024d783bac53fdedd1793cdb38d318efdd81e0257e3e22f75b470d
squashfs-slot_a_install.bin (10354688)
  5f673577be52e6081806addb5b0f15dde2925251c4ad765da0c4075cee77bd4d
squashfs-sysupgrade.bin (8376604)
  190b98fd3a8f2ce53037f18db6ad8763d919129882553bbde392a7f00e669658
squashfs-ubi.bin (6029312)
  682b7136dd9b3a371e527e9463f29ee258fb56932e22f3070c5b81d89a07dc8a
manifest (5106)
  4687e1cecbcb5515599571389f8a414a0da706586cdc6102cfe058f5b615abeb
```

This image is marked **pre-hardware-verification**. No hardware testing
was performed, and the image was not flashed.

## 7. Sandbox-only build overrides (not committed)

The sandbox cannot reach the official OpenWrt source/download hosts.
The following local overrides were used for this build only; the
committed branch does not contain them (they were reverted before
commit). A normal build host with access to the official mirrors
does not need them:

- Kernel source: 6.12.121 was repacked from the GitHub
  `gregkh/linux` `v6.12.121` archive into
  `dl/linux-6.12.121.tar.xz`; its hash was used locally.
  Linux-firmware/nftables/hostapd/ubox/mt76 exact 25.12 sources were
  fetched from GitHub mirrors or the 6.18 `dl/` cache.
- Toolchain: reused the 6.18 tree's GCC 15.3.0 / musl 1.2.6
  toolchain and configured GCC 15 via local
  `toolchain/gcc/Config.version`/`Config.in` changes.
- 6.18 source versions and hashes for
  `tools/{lzma,gnulib,elfutils,fakeroot,erofs-utils,mkimage,firmware-utils,make-ext4fs}`,
  `package/{libs/*,system/*,network/*}` git sources,
  `package/kernel/{mac80211,mt76}` and `hostapd` were used where
  the exact 25.12 source was unreachable.
- `package/kernel/mac80211/broadcom.mk`: b43 and brcmsmac firmware
  downloads disabled locally to avoid unreachable mirrors.
- `CONFIG_PACKAGE_urngd`, `ca-bundle`, `ca-certificates`,
  `linux-firmware`, and unused libelf were disabled.

These local changes were reverted from the working tree after the
build; the artifacts in `bin/` remain.

## 8. Private blobs (user must provide)

Place the owner's own files here before building a voice/WiFi image:

```text
package/g1425mb-dxs-firmware/files/airoha-voice/DXS_FW.bin
package/g1425mb-dxs-firmware/files/airoha-voice/DXS_BBD_IBB12.bin
package/utils/g1425mb-wifi/files/etc/wifi_cal/2g.bin
package/utils/g1425mb-wifi/files/etc/wifi_cal/5g.bin
```

They are gitignored. Without them the packages build empty and the
image is public-safe but voice firmware and per-unit WiFi calibration
are missing. Do not distribute an image that contains the DXS blobs.

## 9. Next steps / blockers

1. **Pinctrl**: the upstream 6.18 Airoha pinctrl driver (shared core +
   EN7528 variant) is now built for 6.12, including the small
   `pinmux_generic_add_pinfunction()` core backport. The remaining
   work is runtime validation of GPIO LEDs/buttons, the GPIO IRQ
   controller and PCM pinmux.
2. **Watchdog**: `drivers/watchdog/airoha_wdt.c` is now built and the
   G-1425-MB DTS matches `airoha,en7581-wdt`. Runtime validation
   (procd timeout 15 s, reset behaviour) is still needed.
3. **PCIe Gen2 retrain**: implemented and compile-verified on 6.12.
   6.12 provides `pcie_retrain_link()`; `041` now also relaxes the
   `PCIE_MEDIATEK` Kconfig dependency to `ECONET` so the host driver
   is built. Runtime link speed (Gen1 vs Gen2) still needs hardware
   validation.
4. **Hardware validation**: boot from UART/RAM first, verify NAND BMT,
   Ethernet switch, PCIe WiFi, USB, GPIO LEDs/keys, PCM/voice and the
   watchdog reset, then the single-A slot install. The stock
   bootloader and flash layout have not been exercised from this tree.
5. **Sysupgrade**: `platform.sh` intentionally refuses running-slot
   sysupgrade for this board; use the documented slot-A install
   procedure.
6. Reapply the local source overrides (or use a networked build host)
   before rebuilding in this sandbox.
