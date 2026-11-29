# MT6877 display IOMMU: validation plan

The v35 image keeps IOMMU only for the display nodes:

- `disp_ovl0` -> larb0 ports 2, 1
- `disp_ovl0_2l` -> larb1 ports 1, 0
- `disp_rdma0` -> larb1 port 2
- `disp_wdma0` -> larb1 port 3

All other `iommus` properties are removed from the prototype DTB, because
`iommu_device_register()` walks every platform device and aborts the whole
IOMMU probe if any device references a larb that is not registered.

## Cold boot

A kexec test of v33 hung the phone before NCM came up.  It is not yet clear
whether this was a kexec/warm-reset artifact or the display IOMMU itself.
Use fastboot for the next test.

## Step 1: confirm non-secure `mmu_en` is writable

Boot the known-good v31 image, then load `smi-probe.ko` **before** binding
the IOMMU:

    insmod /tmp/smi-probe.ko

The module reads `SMI_LARB_NONSEC_CON[0..7]` without runtime-resuming the
larbs (v31 has no IOMMU bind and the existing SMI driver would dereference
`larb->mmu == NULL`). It sets and clears `F_MMU_EN` on port 4 (`DISP_FAKE*`,
unused by scanout) and prints `mmu_en_sticky`. On v31 both larbs returned 1.

Interpretation:

- `mmu_en_sticky=1`: the non-secure world controls the SMI mmu_en bit.
  The mainline SMI driver can enable translation without an ATF call.
- The separate SMC probe returned `a0=-1` for
  `MTK_SIP_KERNEL_IOMMU_CONTROL` + `IOMMU_ATF_CMD_CONFIG_SMI_LARB`.
  The display prototype therefore uses the writable non-secure register.

## Step 2: cold-boot v35

Use the clean build with the SMI null check. Keep the v31 image available
on the host for fastboot rollback:

    fastboot flash boot_a out/boot-plasma-v35-iommu-disp.img
    fastboot reboot

Check:

    ls /sys/kernel/iommu_groups
    dmesg | grep -iE 'mtk-iommu|mtk-smi|iommu group|fault'
    ps | grep -E 'kwin_wayland|plasmashell'
    kscreen-doctor -o

Expected: an IOMMU group contains the display devices; mtk-iommu bound
larb0/larb1; KWin/Plasma alive at 120 Hz; no translation faults.

## Step 3: rollback

If the phone hangs or the display is black:

- Enter fastboot (rebooting alone would load v35 again, because it replaces
  `boot_a`). Flash `out/boot-plasma-v31-iommu.img` to `boot_a` and reboot.
- If v31 fails, flash `out/boot-plasma-v30-120hz3.img` instead.

## Open risks

- MT6877 M4U register layout vs the MT8192 template is unverified.  The M4U
  probe and larb bind succeeded on the live v31 kernel, but no display DMA
  has gone through the page tables yet.
- `mt6877_data` currently reuses the MT8192 multi-domain and larb-region
  masks; larb0/larb1 are covered by region 0, which is all the display
  needs.
- The prototype DTS uses fixed `mainline_clk26m` for the M4U/SMI clocks and
  omits `power-domains`; upstream support needs the real mmsys/scpsys
  clocks and power domains.
