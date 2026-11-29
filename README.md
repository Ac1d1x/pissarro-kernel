# [WIP] MT6877 (pissarro) mainline kernel patches — Linux 7.2.15

> ⚠️ **WORK IN PROGRESS — do not treat this as a finished/upstreamable series.**
> These are experimental bring-up patches assembled while getting a
> Plasma Mobile desktop running on the MT6877. Several patches are
> vendor-derived, some are board/bootloader-specific, and patch 0016 is a
> pure debug hack that must be dropped before any serious use. The board
> DTS depends on the stock bootloader DTB + DTBO stubs and is not a
> standalone upstream device tree. See the per-patch table and "Known
> gaps" below before using anything here.

Mainline bring-up patches for the **Xiaomi Redmi Note 11 Pro / Pro+ 5G**
(`pissarro`, MediaTek MT6877 / Dimensity 920). They apply to a pristine
`linux-7.2.15` tree from kernel.org.

This repo contains the kernel-side work only: a patch series, the IOMMU/SMI
research notes, and the full bring-up log. No vendor kernel source is
redistributed here.

## What works with these patches

* DSI panel 1080x2400 at **60 / 120 Hz**, selectable in Settings
* Panfrost Mali-G68 GPU
* GT9896 touchscreen
* NCM USB networking / SSH
* Plasma Mobile on the mainline kernel
* MT6877 display IOMMU (MM M4U + SMI larb0/1), enabling **zero-copy**
  scanout of Panfrost dma-bufs at full 120 Hz

Ground truth for the display path: a pure KMS pageflip loop measured
**122.64 Hz** with 8.154 ms per flip and 6 µs jitter. The remaining gap
to a 120 Hz *composited desktop* is KWin userspace pacing, not the kernel.

## Applying

```sh
# in a clean linux-7.2.15 tree
git am patches/00*.patch
# or: for p in patches/*.patch; do git apply "$p"; done
```

`series` lists the patches in dependency order. All 16 patches apply
cleanly in order and reproduce the development tree byte-for-byte.

The baseline is a **pristine 7.2.15** tarball, so none of the stable
7.2.1–7.2.15 changes are accidentally included in the series.

## Which commits actually matter

The series is ordered by dependency, **not** by importance. This table is
the answer to "which of these are meaningful".

| # | Patch | What it adds | Upstream value |
|---|-------|--------------|----------------|
| 0001 | i2c-mt65xx MT6877 registers | MT6877 I2C register map + compatible | **Real SoC enablement**; register offsets are vendor-derived and need a spec/datasheet check |
| 0002 | pinctrl MT6877 stub | Minimal pinctrl for display/touch | **Drop** — bring-up stub, not a real pinctrl driver |
| 0003 | PMIC MT6359/MT6360 + pwrap | PMIC bits for display/touch power | Device-specific; vendor port, needs review against mainline PMIC bindings |
| 0004 | MT6877 clocks | apmixedsys/topckgen/infra_ao/imp_iic_wrap/mfgcfg | Necessary SoC enablement, but large vendor port; many leaf clocks still lack real parents in DT |
| 0005 | MT6877 power domains | scpsys-style pm domains for GPU/display | Self-contained SoC enablement; useful once DT is complete |
| 0006 | mmsys/mutex routing | MT6877 routing bits inserted into the MT8192 tables | **Needs rework**: must become an `mt6877` data table + compatible, not an in-place MT8192 redefinition; also contains a temporary register-dump `pr_info` |
| 0007 | `drm_panel.mode_set` callback | Optional `mode_set` op forwarded by the panel bridge | **Clean upstream fix** — no behaviour change for existing panels, needed for panels that switch refresh rate |
| 0008 | mtk-drm DSC + DSI timing | DSC wrapper component, DSC programming, vendor DSI timing, opaque primary OVL | Device-specific; the DSC sequence is vendor-derived and needs hardware review |
| 0009 | pissarro k16 panel | Mainline `drm_panel` port of the vendor AMOLED panel (init, 60/120 Hz, DCS brightness) | Good code structure, but board-specific panel |
| 0010 | Panfrost Mali-G68 | G68 feature/issue masks, normalized ID `0x9004`, MT6877 compatible with 4 pm domains | **One of the best patches** — self-contained hardware enablement |
| 0011 | MT6877 IOMMU + SMI | `mediatek,mt6877-iommu-mm`, `m4u_plat = M4U_MT6877`, SMI larb ostd tables, 3 DT binding docs, plus the `!larb->mmu` guard | **Most valuable patch overall**: enables display zero-copy on MT6877. Caveats below |
| 0012 | GT9896 touch | bit-bang I2C touch driver + goodix_berlin MT6877 addressing | Bit-bang driver is **drop**; the goodix_berlin I2C change may be upstreamable |
| 0013 | mtu3 bottom-half fix | `local_bh_disable()` around the gadget lock | **Clean, independent upstream fix** — fixes an NCM TX hrtimer deadlock; mirrors dwc3 |
| 0014 | reserved-memory LK nodes | Treat LK framebuffer as no-map, tolerate duplicate mblock nodes | Board/bootloader-specific; unlikely upstream in this form |
| 0015 | arm64 DTS + DTBO stubs | `mt6877.dtsi`, board DTS, LK DTBO stubs | Board DTS is assembled against the stock bootloader DTB, not standalone upstream material; the SoC skeleton is reusable |
| 0016 | local debug hacks | framebuffer markers in `init/main.c`, private-futex-hash disable | **Drop entirely.** The futex bug is fixed in 7.2.15 already, so these are actively obsolete |

### If only a handful of patches go upstream

Send these first, in this order:

1. **0013** — mtu3 BH fix (independent, obviously correct).
2. **0007** — `drm_panel.mode_set` op (small, generic).
3. **0010** — Panfrost G68/MT6877 (self-contained).
4. **0011** — MT6877 IOMMU/SMI (split the `!larb->mmu` guard into its own
   patch first — it is an independent robustness fix and can go in alone).
5. **0001** — i2c MT6877 register map (after checking the offsets).

Patches 0004/0005 (clocks/pm domains) are prerequisites for 0010/0011 on
real hardware, so they need to land too, but they are the largest review
burden.

## Known gaps in the "meaningful" patches

* `mtk_iommu.c`: `larbid_remap` and the larb port header are still the
  **MT8192** values. The DT binding mentions a
  `dt-binding/memory/mt6877-larb-port.h` that is **not in this tree**.
  Full MT6877 port IDs must come from the vendor kernel before upstream.
* `mtk-smi.c`: `mediatek,mt6877-smi-common` reuses the MT8192 common data.
* `mtk_dsi.c` / `mtk_ddp_comp.c`: 120 Hz timings and DSC programming were
  derived empirically from the vendor 4.14 driver; no public MT6877 display
  spec was available.
* `panfrost_gpu.c`: the raw product ID `0x9204` must be written as `0x9004`
  because `panfrost_model_cmp()` normalizes MediaTek IDs with `& 0xf00f`.
* The IOMMU prototype uses fixed 26 MHz clocks in the *board DT* (outside
  this series) because mmsys/scpsys clock suppliers are incomplete.

## Documentation

* [`docs/mt6877-iommu-smi-research.md`](docs/mt6877-iommu-smi-research.md) —
  IOMMU/SMI hardware analysis, vendor register sources, secure-SMC findings.
* [`docs/mt6877-iommu-smi-test-plan.md`](docs/mt6877-iommu-smi-test-plan.md) —
  validation plan and hardware results.
* [`docs/BRINGUP-LOG.md`](docs/BRINGUP-LOG.md) — full chronological log
  (boot chain, display, touch, PMIC, GPU, 120 Hz, IOMMU, performance).

## License

Kernel sources: GPL-2.0 only, see [`COPYING`](COPYING). Individual files
carry their own SPDX headers.
