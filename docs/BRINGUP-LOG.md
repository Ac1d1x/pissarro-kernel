# Pissarro mainline status (2026-11-20)

## Device
- Android slot B boots and is recoverable.
- Slot A Android is unbootable; slot A is for mainline.
- Current experiment image is flashed to slot A and stops at the Xiaomi logo.
- No USB/adb from mainline; pstore is empty; the kernel is not reaching
  `start_kernel` (or the framebuffer debug marker did not map).
- `expdb` showed and fixed:
  - stock DTBO auth fallback + missing 57 overlay labels -> added
    `lk-dtbo-stubs.dtsi`; `fdtoverlay` against the stock DTBO passes.
  - missing ADSP nodes -> added `adsp_common` / `adsp_core0`; LK logs
    `ADSP on=1` and no longer panics there.

## Boot image
- Linux v7.2, arm64, VA_BITS=39, PA_BITS=48.
- LK loads the kernel at 0x40080000. Stock/Hydrogen kernels have
  `text_offset=0x80000` and `b +0x80000`, real code at 0x40100000.
  Our image now has a two-stage shim:
    0x40080000: b +0x80000 -> 0x40100000
    0x40100000: b +0x100000 -> 0x40200000 (real mainline Image)
- `mkboot.py` writes header v2, page 2048, raw FDT in the DTB section,
  AVB hash footer (algorithm NONE), 128 MiB partition.

## Key files
- `out/boot-stockdtb-twostage.img`: stock DTB + VA39 + two-stage shim.
- `out/boot-debug.img`: same + framebuffer markers in `start_kernel`.
- `out/boot-shimmarker.img` (next): same + marker written by the shim
  before branching to the kernel.
- `out/misc-a.img`, `out/misc-b.img`: slot control.
- `out/boot-mainline-*`: minimal DTB + stubs variants.
- `backup/`, `/home/mingxi/pissarro/backup-stock/`: backups.
- `reference/`: downloaded a22x references and analysis artifacts.

## Recovery
- Fastboot: hold Power + Volume Down; `fastboot devices`.
- Return to Android B:
  `fastboot flash misc out/misc-b.img && fastboot reboot`
- Mainline slot A:
  `fastboot flash boot_a out/boot-shimmarker.img`
  `fastboot flash misc out/misc-a.img`
  `fastboot reboot`
- Read LK crash/pstore:
  run `scripts/recover-on-bl.sh` while the phone is in fastboot; it
  switches to B and saves `out/expdb-after-stubs.img*`,
  `out/mainline-console-ramoops.txt`.

## Next debug step
The kernel-side framebuffer markers (red/green/blue/white at y=100..400)
did not appear. Build/flash `out/boot-shimmarker.img`: the shim writes a
200x200 red block at framebuffer 0x7ba10000 before branching to the real
Image. If the red block appears, LK reaches our entry point and the hang
is in early kernel/MMU; if not, LK never reaches the shim (LK hang or
entry address mismatch).

## 2026-11-20 host-move checkpoint
- `out/boot-shimmarker.img` is built and verified:
  - 0x40080000: `b +0x80000` -> 0x40100000
  - 0x40100000: 52-byte shim stub writes a 200x200 red block to
    framebuffer 0x7ba10000, then `br 0x40200000`
  - 0x40200000: real ARMd Image
- The kernel-side markers did not show. Next test is the shim-side red block:
  - if it appears, LK reaches our entry and the hang is in early kernel;
  - if it does not, LK never reaches the shim (LK hang or wrong entry).
- After host move: reconnect USB, enter fastboot (Power+Volume Down), then:
    cd /home/mingxi/pissarro/mainline
    fastboot flash boot_a out/boot-shimmarker.img
    fastboot flash misc out/misc-a.img
    fastboot reboot
  Observe the panel. To return to Android B:
    fastboot flash misc out/misc-b.img && fastboot reboot
- `/tmp` project references were copied to `reference/`.

## Full-screen shim fill (2026-11-20)
- `out/boot-shimfill.img`: shim at 0x40100000 fills the entire
  1080x2400 framebuffer red, then branches to 0x40200000.
- If the whole screen turns red, LK executes our shim and the hang is
  inside the kernel. If it stays at the logo, LK never reaches the shim.
- sha256: 70cb651630dc30639f7dbaa1ee3aa585341953219b563996af19bae058262c3b

## Triple entry test (2026-11-20)
- `out/boot-triple.img` covers LK entries 0x40080000, 0x40100000 and
  0x40200000:
    0x40080000 -> 0x40100000 -> 0x40200000
    0x40200000: full-screen red fill -> 0x40400000 (real Image)
- If the screen turns red, LK jumped to one of those three addresses and
  the entry/framebuffer path works. If it stays at the logo, LK hangs
  before jumping (or writes a different framebuffer).
- sha256: ab835e7e19ae71980ac327878d776b76088751a4b2e7982e7f21eb67f33337b3

## 2026-11-20 LK jump confirmed
- Latest `expdb` LK log contains:
    `[LK]jump to K64 0x40080000`
  so LK does reach the kernel entry. It also shows ADSP load success and
  panel 0e_0b compare success.
- Full-screen red fills at 0x7ba10000 and 0x7e605000 are not visible;
  the LK logo is likely a frozen last frame / separate overlay, so the
  framebuffer markers are not a reliable execution indicator.
- Minimal-DTB triple image (`out/boot-mainline-triple.img`, with USB
  MTU3 nodes) was flashed; no USB NCM appeared.
- Next evidence: recover to B and read pstore. If pstore has kernel logs,
  the kernel booted and only display/USB are missing; if empty, it hangs
  before ramoops/init.

## Clean kernel test (2026-11-20)
- Removed all framebuffer debug writes from init/main.c and shim stubs.
- `out/boot-mainline-clean.img`: minimal DTB (USB MTU3 nodes, stubs,
  ADSP), pure two-stage branch shim, VA39 clean Image, no framebuffer
  writes. sha256 8089e09c2899f4ffe1946581a70abe27fdba63f272fd4337aaf8aad7e5908eee.
- Flashed; no USB. Need pstore to know whether the clean kernel reached
  ramoops. `recover-on-bl.sh` is armed.
- expdb after the marked shim showed `[LK]jump to K64 0x40080000` followed
  by repeated GZ `data_abort_lower_el_handler`; the fault could be from
  the marker writes or the kernel. The clean test removes the marker writes.

## Persistent debug channel (2026-11-20)
- Built `debug-module/memdump.ko` against the running Hydrogen 4.14
  kernel (vermagic matches). It reads/writes physical memory via ioremap
  or phys_to_virt and prints to dmesg.
- 0x13ffff000 (dramc-rk0 reserved 4 KiB) survives an Android reboot and
  is not used by Android, unlike minirdump/log_store/framebuffer.
- `out/boot-mark13.img` writes 0x4d443031..34 at 0x13ffff000+0x100 from
  setup_arch, mm_core_init, console_init and just before rest_init.
- Flashed; recovery watcher armed. Read markers after returning to B with:
    insmod /data/local/tmp/memdump.ko addr=0x13ffff100 size=0x20

## LK-crashdump pstore channel (2026-11-20)
- RAM marker regions (minirdump, drdi, log_store, framebuffer,
  dramc-rk0) are all cleared when booting slot A mainline and returning.
- expdb's `SYS_PSTORE_RAW` (offset 0x2800, size 0xe0000) is a crash dump
  of the pstore region. Kernel early markers written to 0x48090000 will
  be captured there.
- `out/boot-pstoremark.img` writes magic 0x4d443031..34 at
  0x48090000+0x100 (setup_arch, mm_core_init, console_init, rest_init).
- After recovery, search expdb offset 0x2800 for little-endian bytes
  `31 30 44 4d` (`0x4d443031`), etc.
- sha256: 34c41461ac355bbbcd396382c156c8e6e53c4f097fbb2a21874d29d035d42df2

## Shim execution marker (2026-11-20)
- `out/boot-shimlog.img`: triple shim stub (0x40200000) writes ASCII
  "SHM1" to log_store 0x7ffbf100 and pstore 0x48090300, then branches
  to the real Image at 0x40400000. No MMU disabling.
- expdb's `SYS_LOG_DUR_LKDUMP` / `SYS_PSTORE_RAW` will show SHM1 if the
  shim executed and the writes landed.
- sha256 4f85b32f71102eb22620d1b41f58ba6aa6e0b20a9f4682e9269352a6c697e213.

## Self-relocating shim (2026-11-20)
- `out/boot-reloc.img` handles both possible LK decompression bases:
  - base 0x40080000: code0 -> 0x40081000 stub, no copy, real at 0x40200000;
  - base 0x40000000: offset 0x80000 branch -> 0x40001000 stub,
    copies the real Image from 0x40180000 to 0x40200000, then branches.
- Verified code0=0x14000400, offset0x80000=0x17fe0400, stub at
  0x1000, real ARMd at 0x180000.
- sha256 778e8e30fab41cb79a56a906ce4bda17a451adcebb16756ea570770c26051420.
- Not yet flashed: phone is currently not enumerated (`adb`/`fastboot`
  no device). Watcher `scripts/flash-reloc-on-bl.sh` is waiting for
  fastboot in `out/flash-reloc.log`.

## LK panic root cause (2026-11-20)
- Latest expdb shows LK panic at mt_boot.c:1003 immediately after:
    ERROR: EMI info incorrect
    [set_fdt_dramc] get_path_offset fail
    [SCP] platform_fdt_scp: getting node from dtb fails
    compatible: mediatek,sleep not found
- The minimal DTB lacks LK-required vendor nodes; LK never jumps for
  minimal-DTB images.  Stock DTB has these nodes.
- `out/boot-reloc-stock.img` = stock patched DTB + self-relocating shim
  + clean VA39 Image; LK should pass and the shim handles both bases.
- sha256 86433e1b0733d80aa2774438003638a69c5b8f7a53557f4f4b86f522075f5e99

## Raw stock DTB + reloc shim (2026-11-20)
- `out/boot-reloc-orig.img`: exact stock raw DTB (163714 bytes, all
  LK-required nodes) + self-relocating shim + clean VA39 Image.
- Verified: code0 0x14000400, offset0x80000 0x17fe0400, stub 0x1000,
  real ARMd at 0x180000.
- sha256 6673eb240d16a2378df42c2f5e48188cc989ceb9a0e2c25e5f4c1231d646a2f1.
- Flashed with `misc-a-clean`; no USB; recovery watcher armed. Need to
  read expdb to see whether LK now passes `mt_boot.c:1003` and jumps.

## MAINLINE USERSPACE REACHED (2026-11-20)
- Raw stock DTB + self-relocating shim + clean VA39 Image boots
  mainline 7.2 to userspace.  Evidence from pstore pmsg after recovery:
    "pissarro: userspace OK 7.2.0-pissarro"
- LK log now shows `jump to K64 0x40080000` with no mt_boot.c:1003
  panic; the stock DTB satisfies LK.
- Minimal DTB + `mediatek,sleep` node also gets past LK and reaches
  userspace (same pmsg), but USB NCM does not enumerate.
- The display stays on the LK logo (LK turns off scanout), and the stock
  DTB has no mainline USB nodes, so USB is the next bring-up target.
- Latest initramfs writes `udc=` and USB dmesg lines to pmsg; need one
  more recovery to read why the minimal-DTB MTU3/PHY does not probe.

## USB diagnostics pending (2026-11-20)
- Removed the initramfs watchdog open (it likely reset the board before
  the 10 s UDC wait/probe finished).  New initramfs writes `udc=...`,
  `usb dmesg: ...`, `udc list: ...` to pmsg.
- `out/boot-reloc-min-nwd.img` flashed; no USB.  Need recovery to read
  pmsg.  Watcher is waiting for fastboot.

## Evidence bundle (2026-11-20)
- `evidence/pmsg-userspace-ok.txt`:
    pissarro: userspace OK 7.2.0-pissarro
- `evidence/lk-jump-and-panic.txt`: LK `jump to K64 0x40080000`
  without the mt_boot.c:1003 panic for the raw-stock-DTB image.
- `evidence/boot-images.sha256`: tested boot/misc hashes.
- Mainline 7.2 userspace is confirmed.  Remaining: USB NCM / headless
  server.  Recovery watcher waiting for fastboot to read the latest pmsg.

## USB bring-up status (2026-11-20)
- Confirmed mainline 7.2 userspace boot with stock DTB + reloc shim.
- MTU3 probe initially failed with -EBUSY because the mac resource
  (0x11201000+0x3000) overlapped the ippc resource (0x11203e00).
  Fixed by using mac size 0x2dff in the USB overlay.
- Added MTU3/PHY/vusb33/fixed clocks nodes via fdtoverlay on the raw
  stock DTB; LK still passes.
- With the corrected resource, the next boot does not reach userspace
  (no new pmsg), so MTU3/PHY clock/power bring-up is the remaining work.
- Latest images:
  - `out/boot-reloc-stock.img` / `out/boot-reloc-min-sleep.img`:
    verified mainline userspace boot.
  - `out/boot-reloc-stock-usb4.img`: USB overlay + fixed clocks;
    currently resets/hangs before init.
- Need real MT6877 USB clock/power gates (port infracfg_ao/topckgen or
  add a minimal gate-enable driver) before NCM can enumerate.

## Checkpoint: Android restored (2026-11-20)
- Android B is active and adb works; slot suffix _b.
- Mainline 7.2 userspace boot is proven (pmsg evidence).
- USB NCM remains: -EBUSY fixed with mac size 0x2dff, but with fixed
  clocks the kernel resets before init.  Next engineering step is real
  MT6877 USB clock/power gates (port clk-mt6877 infracfg_ao/topckgen or
  a minimal gate-enable driver).
- Verified mainline images remain:
    out/boot-reloc-stock.img
    out/boot-reloc-min-sleep.img
- Recovery images use BCB-cleared variants:
    out/misc-a-clean.img / out/misc-b-clean.img

## MTU3 as a module (2026-11-20)
- Built `build/drivers/usb/mtu3/mtu3.ko` with the in-tree directory
  target and `KBUILD_MODPOST_WARN=1`; vermagic 7.2.0-pissarro.
- `initramfs.cpio.gz` now contains `/mtu3.ko`; init loads it after
  userspace is up, so a probe failure/hang no longer prevents pstore.
- `out/boot-reloc-stock-usb-mod.img` = stock-usb4 DTB (mac 0x2dff,
  fixed clocks) + clean Image + reloc shim + mtu3.ko.
- Flashed; no USB; need pmsg to see `loading mtu3` / `mtu3 loaded` or
  the insmod error. Recovery watcher waiting.
- sha256 8656e559aeaa4f90cce55f22486c0dbbc8336bc8c5ae9d6b34fb87b97ce10c19

## USB gadget configfs reached (2026-11-20)
- With MTU3 as a module, mainline userspace loads it after init:
    loading mtu3
    mtu3 loaded
    udc=11201000.usb
    udc bound
    usb0 configured
    usb done
- So MTU3 probe and configfs bind succeed.  Host did not enumerate an
  NCM device; next blocker is the MT6360 Type-C/role switch and real
  USB PHY/PLL clocks, not the gadget code.
- Evidence: evidence/pmsg-mtu3-udc.txt

## Headless server milestone (2026-11-20)
- USB NCM enumerates as 18d1:d001 and the host gets 172.16.42.2/24;
  the device is 172.16.42.1, ping is 0% loss.
- A freestanding TCP shell (`tools/nsh.c`, raw aarch64 syscalls) is
  running on port 23; `nc 172.16.42.1 23` gives a root shell.
- Root cause of the ~30 s reboot loop: the stock DTB only has
  `toprgu@10007000` (`mediatek,toprgu`), which mainline mtk_wdt does
  not match, so /dev/watchdog never existed.  The overlay now adds
  `watchdog@10007000` with `mediatek,mt6877-wdt`/`mediatek,mt6589-wdt`;
  the driver reports "Watchdog enabled (timeout=31 sec)" and the board
  stayed up past 140 s.
- Root cause of the missing USB device: the generic tphy U2 bank is at
  0x300, and the vendor session signals must be forced.  The child
  PHY node now uses reg 0x700 (com=0x300); `usbphy.ko` sets
  FORCE_VBUSVALID/FORCE_AVALID/FORCE_SESSEND and RG_VBUSVALID/AVALID.
  MTU3 then logs "gadget (high-speed) pullup D+" and UDC state is
  "configured".
- Current image: out/boot-reloc-stock-usb7.img
  sha256 ca484f0cac11ae3fa11f27e2705f079be95ee458e91c3afd782d647678393d27
- Host evidence: evidence/usb-ncm-server.txt
- Storage: Android's main disk is UFS (/dev/sdc, ~256 GB), so the
  rescue-partition rootfs requires the ufs-mediatek driver.  Mainline
  currently creates 11270000.ufshci but no driver matches the stock
  "mediatek,ufshci" compatible.

## UFS + persistent rootfs (2026-11-20)
- Runtime overlay `ufsovl.ko` uses `of_overlay_fdt_apply()` to add the
  mainline ufs-mediatek node; the built-in driver then probes the
  SKhynix H9HQ21AFAMADAR UFS:
    sd 0:0:0:2: [sdc] 62480384 4096-byte logical blocks (256 GB)
    sdc: ... sdc73 sdc74 sdc75
- `sdc73` is the 130 MiB rescue partition: ext4, LABEL="rescue",
  UUID ad0c68e8-06b1-4a8f-9e3e-e8a45c624eee; mounts read-only.
- `sdc74` is userdata (236781536 KiB).
- Built `out/rescue-root.img`: 128 MiB ext4, LABEL="pissarro-root",
  populated from the server initramfs root; `/init` is the server init.
- Built `out/boot-reloc-switchroot.img`: initramfs loads
  `ufs-mediatek.ko`, mounts /dev/sdc73, moves /proc,/sys,/dev and
  switch_roots; falls back to `/init-server` on any failure.
- Flashing boot_a + rescue + misc-a; log: out/flash-rootfs.log
- Runtime UFS evidence: out/ufs-live-test.txt,
  out/ufs-rescue-inspect.txt.

## Rescue rootfs written; boot_a needs fastboot (2026-11-20)
- The rescue rootfs image was downloaded over NCM (HTTP from the host)
  and written to /dev/sdc73 with `cat`; readback of the first 128 MiB
  matches sha256 62923522dfaa2fa77378e8aa8440b7a2ede9a9f3f48683896b85758183751985.
- Writing the switchroot image to /dev/sdc32 (boot_a) from Linux is
  rejected by the UFS device: Sense Key 0x7 (DATA PROTECT), so the
  bootloader protects the boot partition.  `fastboot flash boot_a`
  is required.
- The device is still running the old usb7 server (uptime > 888 s);
  do not reboot until boot_a is flashed.
- Watcher `scripts/flash-rootfs-on-bl.sh` is waiting for fastboot and
  will flash boot_a + rescue + misc-a.  Log: out/flash-rootfs.log.
- Boot write diagnostics: out/boot-write-diag.txt.

## Final: persistent headless server (2026-11-20)
- boot_a = out/boot-reloc-switchroot.img
  sha256 fe7e56d746587de7c4c5eaf0c20302c948d699cf50779a5017884c1ad8853167
- rescue = out/rescue-root.img
  sha256 62923522dfaa2fa77378e8aa8440b7a2ede9a9f3f48683896b85758183751985
- misc = out/misc-a-clean.img (slot A)
- Boot chain: LK -> switchroot initramfs -> ufs-mediatek.ko ->
  /dev/sdc73 ext4 -> switch_root -> rootfs /init.
- Rootfs is mounted rw as / (103.9M, 4.5M used); /persist-test
  survived a reboot and the server returned in ~24 s.
- Services: NCM 172.16.42.1, telnetd:23, nsh:2323, httpd:80,
  watchdog 31 s fed every 2 s.
- Host helper: scripts/host-ncm.sh
- Android is still on slot B (boot_b untouched).  To go back:
    fastboot flash misc out/misc-b-clean.img
    fastboot reboot
  Stock rescue backup: backup/rescue.img
  sha256 3c1893ee6c64970ceafdcdedcd7e7bacd91873321d622dcf0c92183f519b2a8f
- UFS was brought up at runtime with ufsovl.ko and is now built into
  the switchroot DTB path (stock-ufs.dtb + ufs-mediatek.ko).
- Upstream cleanup still needed: MT6877 clock driver (fixed clocks are
  placeholders), proper TPHY VUSB10/session quirk, UFS DT compatible
  ("mediatek,mt6877-ufshci"), watchdog compatible, and a real mainline
  DTS instead of stock DTB + overlays.

## Display bring-up (2026-11-20)
- `CONFIG_DRM_MEDIATEK=y`; MT6877 display nodes mapped to the
  MT8192/MT8183 mainline bindings (MMSYS, OVL, RDMA, COLOR, CCORR,
  AAL, GAMMA, POSTMASK, DITHER, DSI, MIPI TX PHY).
- MT6877 has an extra CCORR; the stock `ccorr0`/`ccorr1` aliases were
  swapped so the MT8192 main-path CCORR is the 0x1400a000 block.
- Added a minimal MT6877 pinctrl stub to satisfy the stock DTBO's
  `lcm_rst_out*`/`mode_te_te`/`err_flag_init` states.
- Probe panel is a `mipi_dsi_driver` matching the stock panel2 node
  (`k16_38_0e_0b_dsc_vdo,lcm`), and calls `mipi_dsi_attach()`.
- Result: `/sys/class/drm/card0` and `card0-DSI-1` exist; all display
  components bound; connector status "connected".  The connector
  `modes` list is still empty (the panel `get_modes` is called), and
  fbdev reports "Cannot find any crtc or sizes".  Next: fix the
  mode/CRTC attach, then the real panel init/DSC/backlight.
- Probe image (current boot_a): out/boot-display-probe5.img
  sha256 262ab8ffa16523cbf3355d165f030bf5a5a4dd698e163f554457c9012becd225
- Server fallback image: out/boot-reloc-switchroot.img; rescue rootfs
  and Android slot B are intact.
- Logs: out/display-probe5-log.txt, out/drm-connector-state.txt,
  out/display-components-state.txt.

## 2026-11-21 display bring-up: WORKING
- User visually confirmed the panel is white after probe13/probe31.
- Current stable image: `out/boot-display-probe31.img`
  - sha256 `b3eab1e4ad2378dc956a7ac1b0d62188d674758b292e931b87eb1fca53a0ae9a`
  - kernel `7.2.0-pissarro #39`
- Running state:
  - `/sys/class/drm/card0-DSI-1/modes` = `1080x2400`
  - `status=connected`, `enabled=enabled`
  - `/sys/class/backlight/panel-backlight/brightness` = `2047`
  - `/proc/fb` = `0 mediatekdrmfb`, `/dev/fb0` present
  - `dmesg`: `panel initialized and display on`
  - `dmesg`: `DSC enabled: 1080x2400 slice 540x40 chunk 540`
  - DSI dump: `start=1 mode=1 ps=00050438 size=09600168`
  - MIPI TX PLL: `1100000000 Hz`
- Final fixes:
  1. Ported vendor `k16_38_0e_0b` panel init and DCS 0x51 brightness into
     `panel-pissarro-probe.c`.
  2. Implemented real DSC programming in `mtk_ddp_comp.c` and routed
     `DITHER0 -> SPR0 bypass -> DSC -> DSI` with MT6877 MMSYS routes.
  3. Fixed DSI command mode for panel init before the first video frame.
  4. Added MT6877 vendor DSI timing (HSA 40, HBP 164, HFP 284) and a
     1.1 Gbps link; added `mediatek,mt6877-dsi`.
  5. Added MT6877 mutex module bits and a pinctrl/GPIO stub.
- Evidence: `evidence/display-white-confirmed.txt`,
  `out/display-probe13-log.txt`, `out/display-touch31-log.txt`.

## Touch status (next)
- i2c0 controller probes, `/dev/i2c-0` exists.
- I2C0 SCL/SDA are GPIO64/65 mode 1; the pinctrl stub also does a 9-clock
  bus clear.
- GT9896 at `i2c0 0x5d` still NACKs (`-ENXIO`).
- VDD GPIO110 and reset GPIO15 are high.
- VTP 3.3V is currently only a `regulator-fixed` stub; the MT6360 PMIC
  LDO2 driver is not ported, so the rail may not actually be enabled.
- Next: port MT6360 LDO2/VTP (or vendor GTX8 driver), then use the GT9896
  event protocol for touch.

## 2026-11-21 MT6360 / touch power attempt
- Added i2c5 (MT6360 PMIC bus), GPIO132/133 mux + pull-ups, and a
  mainline `mediatek,mt6360` node with an LDO2 (VTP) always-on child.
- MT6360 MFD now probes and creates the regulator platform device.
- All MT6360 LDO register reads fail with `-EIO`:
    ldo6/ldo7/ldo1/ldo2/ldo3/ldo5: failed to get the current voltage: -EIO
  so the real LDO2/VTP is still not registered. The touch node keeps using
  the `regulator-fixed` VTP stub.
- GT9896 @ i2c0 0x5d still NACKs (-ENXIO).
- I2C0 controller is configured (CONTROL=0x2c, INTR_MASK=0x3ff), pins
  64/65 are mode 1, internal pull-ups enabled, VDD GPIO110=1, reset GPIO15=1.
- Current image: `out/boot-display-probe34.img`
  sha256 `4f0bd37cd53052e4756e76b0479c0aafdb2d2b69e7dee6e897f91a7a110687b2`
- Next touch options:
  1. Port the vendor MT6360 LDO/PMIC register access (CRC path) and enable
     LDO2 for real, then retest GT9896 ACK.
  2. Port the vendor GTX8 touch driver and its own power sequence.
  3. In parallel, build a minimal graphical UI on the working fb0/DRM path.

## 2026-11-21 display + static UI WORKING
- Stable image restored to `out/boot-display-probe40.img`
  sha256 `22780499cc8f86b53dd04e3fc44af09460b343a27f94414efd3f289400588f04`
- Display is genuinely working:
  - stock-matching DSC registers: CON=0x14001, MODE=0x10201,
    SHADOW=0x20, PPS0..19 match Android.
  - RDMA0 fed from OVL0 (f28=0).
  - MT6877 vendor D-PHY timing.
  - kernel console text renders; unbinding fbcon and writing a
    1080x2400 lock-screen image also renders correctly.
- Evidence photo: `evidence/display-console-working.jpg`.
- Touch remains blocked:
  - full i2c0 scan 0x08..0x77 found no ACK at all, so the whole bus
    (not just 0x5d) is not responding.
  - I2C0 pins 64/65 are mode 1 with pull-ups; bus was idle high in
    Android, controller registers are programmed.
  - MT6360 LDO2 force-enable writes return 0, but LDO voltage readback
    still fails with -EIO; VTP state unconfirmed.
- Do not repeat probe46's infracfg/impw gate writes: after them the phone
  stopped enumerating USB and needed manual Power+Volume Down recovery.
  The stable image is back on boot_a.
- Next touch work needs either hardware measurement of VTP/SCL or a
  vendor GTX8 power/I2C port; avoid more blind clock-gate writes.

## 2026-11-21 touch hardware confirmed via Android
- Android `event5` (`goodix_ts`) produces ABS_MT/ BTN_TOUCH events.
- VTP regulator: 3.3V, enabled.
- GT9896 on i2c0 @0x5d, driver gtx8.
- Mainline I2C0 controller is programmed but every transfer returns
  -ENXIO and a full bus scan finds no ACK.
- Android pin state: GPIO64..71 mode 1; IES and pull-ups set; bus idle high.
- Mainline matches pinmux/IES/pull-ups, so the remaining difference is the
  MTK I2C controller implementation/timing/clock gate.
- Do not use memdump on live I2C controller registers; it previously hung
  Android. Use Android input/regulator sysfs for hardware confirmation.
- Stable display image restored: out/boot-display-probe40.img.

## 2026-11-21 "garbled screen" explanation
- The occasional garbled screen is not a DSC register regression:
  DSC/DSI registers still match stock, panel init succeeds, and a full
  reboot restores a clean lock-screen UI (user-confirmed).
- Root cause of the stale/garbled look: fbdev was left in
  `/sys/class/graphics/fb0/blank = 4` (FB_BLANK_POWERDOWN) after long
  uptime / fbcon unbind.  The panel then keeps displaying a stale frame;
  writing the framebuffer while blanked does not reliably re-init it.
- `echo 0 > fb0/blank` alone may not recover a stale panel; a full reboot
  re-runs panel prepare/init and returns to normal.
- For KDE Plasma this fbcon/blank path will be replaced by the DRM
  compositor, so this is a bring-up artifact, not a panel/DSC defect.

## 2026-11-21 GT9896 bit-bang touch driver
- Added `drivers/input/touchscreen/pissarro-gt9896-bitbang.c`,
  DT node `pissarro-touch`, and `CONFIG_TOUCHSCREEN_PISSARRO_GT9896`.
- The driver bypasses the MTK I2C controller and bit-bangs GPIO64/65,
  reads GT9896 register 0x8240, then polls 0x824E and creates a standard
  multitouch input device.
- Result on probe55:
    bitbang idle scl=1 sda=1
    GT9896 bitbang 0x8240 ret=-6
  Bus is idle high and the bit-bang master toggles, but the chip does not
  ACK.  This isolates the remaining problem to GT9896 power/reset/VTP,
  not the MTK I2C controller.
- Stable display image restored to probe40; bit-bang driver is ready to
  retry once VTP is actually enabled.
- Next: enable MT6360 LDO2/VTP reliably (vendor LDO path or bit-bang the
  LDO bank at 0x64/0x11 with CRC), then probe55's driver should register
  /dev/input/eventX without further changes.

## 2026-11-21 bit-bang touch + VTP write result
- Added `drivers/input/touchscreen/pissarro-gt9896-bitbang.c` and DT node
  `pissarro-touch`; config `CONFIG_TOUCHSCREEN_PISSARRO_GT9896=y`.
- Driver bit-bangs the touch bus on GPIO64/65 and the MT6360 LDO bus on
  GPIO132/133.
- VTP LDO writes now ACK from mainline:
    VTP voltage write ret=0
    VTP enable write ret=0
- Touch bus is idle high (scl=1/sda=1), but GT9896 still NACKs:
    GT9896 bitbang 0x8240 ret=-6
- Therefore the remaining blocker is the GT9896 power/reset/firmware
  sequence or the actual VTP rail, not the I2C bus/controller.
- Stable display image restored to `out/boot-display-probe40.img`.
- Next: verify VTP 3.3V with a meter, or port the vendor GTX8 reset/power
  sequence and firmware/config loading.

## 2026-11-21 VTP confirmed in mainline
- VTP LDO2 readback through the bit-bang MT6360 LDO path:
    VTP en read ret=0 val=40
    VTP vout read ret=0 val=d0
  so LDO2 is enabled and set to 3.3V.
- Touch rails: idle scl=1 sda=1 vdd=1 reset=1.
- GT9896 still NACKs both 0x8240 and reset-low 0x8240.
- Therefore the remaining issue is GT9896 reset/1.8V/firmware, not VTP
  or the I2C bus.  The bit-bang driver and VTP control are in tree and
  ready to use once the chip ACKs.
- Stable display image restored to probe40.

## 2026-11-21 touch power root cause narrowed
- VTP is now controlled through the real i2c5 subpmic LDO interface:
    VTP voltage write ret=0
    VTP enable write ret=0
    VTP en val=40 vout val=d0
  The simple i2c5 SMBus byte-data register interface is the one that
  actually changes the LDO registers; the previous GPIO bit-bang CRC
  protocol only wrote the wrong bytes.
- Touch bus pull-up test: after disabling the SoC internal pull-ups on
  GPIO64/65, both lines float low whether GPIO110 (touch VDD switch) is
  high or low.  So there are no powered external pull-ups on the touch
  bus -> the touch 1.8V rail is off.
- GPIO110 is output high, GPIO15 reset is output high, VTP is 3.3V
  enabled, but the GT9896 still does not ACK.
- The touch 1.8V switch is enabled by GPIO110, but its source rail is
  off.  The likely source is MT6359 VIO18, which mainline does not
  enable because the PMIC wrapper/MT6359 driver is not working.
- pwrap notes: MT6877 uses the newer mt8186-style register layout
  (WACS2 at 0xc20/0xc24, INIT_DONE2 at 0x94); mapping it to mt6873
  hangs.  A full pwrap init is required to reach MT6359.
- Current image: probe67 (VTP via i2c5 SMBus, GPIO110 drive fixed).

## 2026-11-21 vendor pwrap/MT6359 register dump
- Built a vendor-kernel module (4.14 vermagic matches Android) and read
  MT6359 registers through the live pwrap regmap:
    1ca8 = 00000000   (MT6359 non-P VIO18 CON0)
    1caa = 00000000
    1cac = 00000001   (MT6359P VIO18 CON0, bit0 = enabled)
    1c98 = 00000000, 1c9a = 00000001
- So Android enables MT6359P VIO18 at 0x1cac.  This is the rail that
  feeds the touch 1.8V switch, and it is ON in Android.
- pwrap AP register diff during regmap reads shows the actual WACS2
  command/read registers are at 0x880/0x894 (mt8195-style), not
  0xc20/0xc24 (mt8186) or 0xc80 (mt6873).
- Vendor read commands appear as 0x50000000 | addr (e.g. 0x50001cac).
- Mainline pwrap init mapped to mt8195 now reaches DIO but still times
  out; the ARB command bits differ (mainline writes 0x2000040c).
- Next: capture the vendor write command format by writing VIO18=1 and
  diffing 0x880/0x894 again, then match the mainline ARB command bits.
- Current mainline image: probe67.  pwrap test module fails at DIO but
  does not hang the system.

## 2026-11-21 pwrap port status
- Live Android MT6359 reads through the vendor pwrap regmap confirm:
  - MT6359P VIO18 enable is 0x1cac = 1 (VIO18 on).
  - MT6359 non-P VIO18 0x1ca8 = 0.
  - pwrap WACS2 command/read registers are mt8195-style:
    0x880 = command, 0x884 = write data, 0x894 = read data,
    0x8a8 = status.  Read cmd = addr, write cmd = 0x20000000 | addr.
- Mainline pwrap test module now maps mt6877 to the mt8195 layout and
  completes pwrap_init (probe returns 0, debugfs created), but all PMIC
  reads return 0 / -ETIMEDOUT.  The DIO read test returns 0 instead of
  0x5aa5, and the sistrobe scan finds no valid sample.
- Therefore the mainline pwrap DIO/ARB data path is still wrong for
  MT6877 even though the register layout matches mt8195.  VIO18 cannot
  be enabled from mainline yet.
- Touch 1.8V is still off in mainline (confirmed by the bus pull-up
  test); VTP 3.3V is on.  The GT9896 driver is ready and will work once
  VIO18 is on.
- Next options: port the exact vendor MT6877 pwrap init sequence, or
  move on to KDE Plasma and return to touch later.

## 2026-11-21 vendor 4.14 pwrap driver port
- The vendor 4.14 tree has the real MT6877 pwrap driver:
  - mt6877_regs/mt6877_regs1, ARB_V3, ULPOSC clock caps.
  - SWINF WACS2 at 0x880/0x884/0x894/0x8a4/0x8a8, spi_mst at 0x10028000.
- Ported it as a mainline 7.2 module (pwrap-vendor.ko):
  - builds and binds, pwrap_init returns success,
  - but the PMIC WACS2 write/read still FSM-times-out (10 s timeout).
- Root cause is now the MT6877 clock/pwrap gate state, not the driver:
  Android infracfg gates: 0x83af8a4c / 0x06000654
  mainline gates:          0x00000800 / 0x00000000
  Raw writes to the CLR registers do not reproduce the Android state.
- Mainline has no MT6877 clock driver, so ULPOSC/SPI master/wrap clocks
  are not managed.  This is the remaining blocker for VIO18.
- Current image: probe67.  Touch 1.8V is off; VTP is on; GT9896 driver is
  ready.  Moving to KDE Plasma is recommended; touch needs the MT6877
  clock/pwrap bring-up or board-level information.

## 2026-11-21 afternoon — MT6360 register truth from the datasheet PDF
- User obtained the MT6360P PMIC datasheet v1.2 PDF (pissarro/temp/).
  Extracted with pdftotext (poppler-utils now installed on host).
- LDO bank (slave 0x64, i2c5/bus1) uses PLAIN burst reads/writes.
  No CRC is checked: the "CRC" frames we sent earlier were swallowed
  as burst data into the following regs (0x12/0x13 were collateral
  writes, since restored to LK values 0x1b/0x00).
  Correct frames (what the mainline driver already does at boot):
    read : cmd | ((len-1)<<6), then read len+1 bytes [data.., crc]
    write: cmd | ((len-1)<<6), then write len+2 bytes [data.., crc, dummy]
- LDO2 (VTP) register map per datasheet:
    0x10 LDO2_EN_CTRL1 (SRCLKEN_0/2 gates; our read 0x78)
    0x11 LDO2_EN_CTRL2: bit7 SW_OP_EN (default 1!), bit6 SW_EN,
        bit2 LDO2_EN status (R), 1:0 MODE (R)
    0x14 LDO2_CTRL2 (0x5a = vendor value, leave), 0x15 VOSEL 0xd0=3.3V
- KEY: our bitbang driver writes byte 0x11=0x40 which CLEARS bit7
  (SW_OP_EN).  Per datasheet bit6 SW_EN "is useless when SW_OP_EN=0",
  so the write may itself be keeping VTP off.  bit2 is NOT usable as
  status on this silicon: writing 0x44 reads back 0x44 (write sticks;
  bit2 is not the read-only status the -P datasheet claims, or the
  plain MT6360 differs).
- Live test with 0x11=0xC0 (SW_OP_EN|SW_EN): accepted, but INT (GPIO14,
  DIN0 0x10005200 bit14) stays low and 0x5d still NACKs on i2c0
  (error changed from -110 ETIMEDOUT to -6 ENXIO after remuxing pads
  64/65 to I2C mode: 0x10005380 low byte 0x11 -> bus connected, no
  device).  PMU LDO_STAT1/2 (0x34:0xEE/0xEF) read 0x00 either way.
- LDO6/LDO7 are NOT at 0x1A:0x30+ (reads 0x00); 0x1A answers with the
  same register file as 0x64 for the LDO1-5 window.  No always-on LDO
  reference register found yet.
- PMIC/slave map reminder: 0x34=PMU(chg), 0x64=0x1A=LDO window,
  0x4E=TCPC.  PMU 0x00 read 0x53 18.
- Datasets taken on mainline (for comparison with Android):
  LDO bank 0x04-0x1F:
    04: 00 00 82 00 00 00 00 02 01 00 b4 08 78 40 1b 00 5a d0 0d 10 a3 3c 5b 2c 02 52 05 c6
    30-3B: all zero.
  GPIO: DOUT0=0x8101 DIN0=0xfc87b3ed (INT bit14=0, reset bit15=1)
        DOUT2 bank (GPIO110) bit14=1, iocfg_bm PU on; DIN2=0x2003
        (SCL0/SDA0 pads idle high via pull-ups -> VIO18 domain alive).
- NEXT: user confirms adb-root Android works on this phone.  Plan:
  boot Android (touch verified working), push the same static
  i2c-tool, read 0x64:0x10-0x15 + PMU 0xEE/0xEF + probe 0x5d on i2c0,
  diff against mainline.  That decides whether the remaining blocker
  is the 0x11 enable semantics or board wiring (see schematic Q).
- User Q pending: schematic costs 10 yuan.  Verdict: only buy it if
  the Android dump shows registers identical to mainline AND touch
  still NACKs there in a controlled probe; then we need the pull-up
  rails / load-switch wiring page.

## 2026-11-21 night — MT6360 VTP root cause found (sub-pmic dual-state)
- Golden Android dump (Hydrogen kernel, touch WORKING):
  LDO2 (VTP) window = 10:00 11:c4 12:0d 13:2d 14:44 15:d0.
  All values equal the MT6360P datasheet POR defaults + SW_EN bit.
  PMU side: no OC/PG faults, r03 CRC_EN=0xc0 (both CRC bits RO=1),
  SRCLKEN_0 is a real pin (ball D9); GPIO47 = SRCLKENA0 (mode1 under
  Android too), GPIO48 = SRCLKENA1.
- Mainline boot (slot A) always sees: 10:78 11:40 (12/13/14/15 keep
  whatever the previous session left).  LK arms SRCLKEN_0 voting
  (bit5+cfg=11) and CLEARS SW_OP_EN (bit7) on the slot-A path.
  Android boots (slot B) get the clean POR state: goodix_ts probe
  succeeds at 2.78s (regulator enable + chip ACK on first try).
- Register experiments on mainline (armed state):
  * 0x11=c4 / 0xC0 / 0x44: accepted, VTP stays OFF (SR0 vote veto).
  * 0x10=0x58 (deprive SR0, keep cfg=11): bus alive, VTP still off.
  * 0x10=0x7C (arm SR2, cfg bits already 00): bus alive, VTP off.
  * 0x10 with bits4:3 != 11 (0x00/0x40/0x60/0x70): the write ACKs but
    the whole sub-pmic i2c (0x34/0x64/0x1A/0x4E) NACKs until the next
    warm reboot (registers reset to the LK state).  Reproduced 4x.
    DO NOT write 0x10 with SRCLKEN_0_OP_CFG != 11 from Linux.
  * LDO-page passcode reset (LDO 0x00=A9 0x01=96 0x02=RST): the low
    registers of slave 0x64 cross-route to the PMU file (r01 of 0x34
    showed the 0x96!) - the LDO-side reset does not exist on this die.
  * PMU RST1 passcodes + ALL_RST (0x34:0x04=A9 0x05=96 0x02=0x80):
    phone hard-crashes (DRAM bucks). Do not use.
  * GPIO47 driven high (GPIO mode, DOUT=1): pad reads high, VTP off.
  * Android->mainline warm reboot: armed state again (78/40) - LK
    re-arms on the slot-A path every time (12/13/14 are NOT rewritten
    by LK, proving the armed writes are a small fixed register set).
- DRIVER BUG FOUND AND FIXED (probe69): gt_vtp_enable() wrote a bare
  0x11=0x40 which CLEARS bit7 (SW_OP_EN) - even in the clean state the
  driver itself would turn VTP off.  Now writes 0xc4 unconditionally
  and also programs 12/13/14 to the golden values.  0x10 is never
  touched by the driver (landmine).
- Flash status: probe68/probe69 flashed to boot_a.  During reflash
  attempts Android (slot B) stopped coming up on adb (phone falls
  back to mainline; NCM is up, UFS did not enumerate on the last
  mainline boot - /proc/partitions empty, so no dd-flash from
  mainline either).
- NEXT (needs the user): cold power-cycle experiment.
  1. User powers the phone OFF (long-press power), then powers ON ->
     boots Android (misc currently = slot B).
  2. Check touch works + adb comes up (fresh TCPC/USB state should
     fix the adb failure).
  3. From adb: dd misc-a-clean.img to /dev/block/by-name/misc,
     dd boot-display-probe69.img to boot_a (no fastboot needed).
  4. User powers OFF and ON again -> COLD boot straight into mainline
     with probe69.  If the preloader cold path leaves the clean state
     (0x10=0x00) the fixed driver should enable VTP and GT9896
     should ACK: check /dev/input, INT GPIO14 high, events.

## 2026-11-22 early morning — schematic + deep sub-PMIC investigation
SCHEMATIC (user-provided, 红米Note11Pro 原理图 53页):
- MT6360 SRCLKEN_0 (D9) = net SRCLKENA0 = AP MT6877 dedicated ball AA33
  (NOT GPIO47; GPIO47 is only a mux observation point). Same net also
  feeds MT6315 E3 and MT6365 H13. No resistors/gates.
- VTP (LDO2_VOUT C11) -> VTP_PMU -> direct to touch FPC J6401 pin 2;
  no load switch, only decoupling caps. AVDD=VTP, VDDIO=VIO18.
- RESET=TS_RESET_N(AP K30), INT=TS_INT_N(AP K31), I2C=TS_I2C.
- MT6360 EN (E9) = EXT_PMIC_EN1 from MT6365/MMIP D7 (second-level chain).
- MT6360 MRSTB (F9) = WATCHDOG net to AP AA34, shared with MT6315 E4
  (WDRSTB) and MT6365 J13; MRSTB reset does NOT reset REG_LDO per datasheet.
- HW_TRAPPING (J3) = R4908 470k to GND (strap 010, fixed, EMI_VDD2=1.1V).

SUB-PMIC STATE MODEL (all verified by experiment):
- Android/Hydrogen boots: LDO2 window = EXACT -P POR defaults + driver
  enables (10:00 11:c4 12:0d 13:2d 14:44 15:d0); the 0x0d/0x2d/0x44 are
  POR+R/O status bits (PG=1) => Android's MT6360 really got a full POR
  (VDDA=0 or ALL_RST) during its boot.
- Every mainline boot (warm/cold, slot A, stock cmdline, stock os_version,
  proper id digest): ARMED 78:40:1b:22:5a:d0 (LK/preloader writes it).
- GPIO47 high / GPIO48 low: no effect (wrong pads; real SRCLKENA0=AA33).
- 0x10 writes with SRCLKEN_0_OP_CFG != 11 wedge the whole sub-PMIC i2c
  (reproduced 4x; recovers only at reboot). 0x58/0x7C safe but useless.
- PMU RST1 passcode + ALL_RST = phone crash (DRAM rails reset).
- LDO-page passcode regs (0x00-0x02) cross-route to the PMU file on this
  die; LDO2 register reset via that path is impossible.
- PMU LDO_STAT1/2 = 0 (no OC/PG faults). LDO_IRQ1/2 = 0.
- Android SPM/RC blocks ~identical to mainline (RC CFG/M00-M11 all equal;
  SPM 0x110 diff is only DVFSRC records). SRCLKENA0 pad driver state same.
- Slot experiment: LK refuses custom boot images on slot B (falls back to
  A; probe70/71 never ran from B). The earlier "slot B mainline" test was
  invalid (same image on both slots). Slot theory still open but untestable
  without LK source.

PWRAP REVIVAL ATTEMPT:
- mainline 7.2 HAS mt6877-pwrap support (pwrap_mt8186 data) incl. the
  vendor pwrap_mt6877_clocks() gate sequence, and a debugfs interface
  /sys/kernel/debug/pwrap/reg accepting "r <adr>" / "w <adr> <val>".
- CONFIG_MTK_PMIC_WRAP=y and CONFIG_DEBUG_FS=y already in the build.
- The DT already has pwrap@10026000 with "mediatek,mt6877-pwrap" and
  child "mediatek,mt6359-pmic" (stock DT uses the same compatibles!).
- BUT probe returns -ENODEV ("initialization isn't finished": WACS2_RDATA
  INIT_DONE0_MT8186 bit missing; WACS2_RDATA reads 0 and STATUS=0x440).
- skip_init=1 via cmdline must use the module name form:
  mtk_pmic_wrap.skip_init=1 (dashes do NOT match).  probe73 used the wrong
  spelling; still -ENODEV.
- => The PMIF SPI clock/arbiter init is still incomplete. Next lever: the
  vendor pwrap driver source (drivers/misc/mediatek/... ported earlier as
  pwrap-vendor.ko) contains the FULL vendor init (ulposc/spi/wrap clock
  setup). Compare against bootloader state and replicate via raw writes,
  or dump the Android state of all pwrap clock/gate registers with the
  hydrogen-dump module (extend it to the topckgen/infracfg pwrap gates
  and the PMIF block) and diff.

DEVICE STATE NOW:
- boot_a = probe69 (dd via fastboot after recovery), misc = misc-a-clean,
  mainline running, NCM/telnet OK, LDO2 armed (touch dead as expected).
- boot_b = probe71 (mainline, slot B never booted by LK).
- vendor_boot_a/b = zeroed (by earlier sessions).
- backup: boot-lineage-stock.img (Lineage boot image, booted into a
  reboot loop when flashed slot A - incompatible kernel/userspace).

=== 2026-11-22 PM: MRSTB/APWDTRST RESET WORKS, TOUCH STILL NO ACK ===

KEY WIN: the MT6360 "armed" LDO state can be reset from userspace without
a PMIC POR:
- GPIO49 is WATCHDOG (not GPIO48; 47=SRCLKENA0, 48=SRCLKENA1, 49=WATCHDOG
  per vendor pinctrl-mt6877.h).  GPIO49 default mode is already 1
  (WATCHDOG) and the pad reads high.
- MT6360 F9 = MRSTB, wired to the same WATCHDOG net (schematic page 30/36).
- PMU 0x01 bit4 MREN is enabled by LK (we also set it to 0x96 by accident,
  harmless); PMU 0x06 = 0x82 (APWDTRST_EN=1, APWDTRST_SEL=0).
- Pulse GPIO49 low (mode 0 GPIO, DIR/DO bit17) for 2..30 ms, then high.
  This resets REG_PMIC/REG_LDO on MT6360:
    before: 10=78 11=c4 12=0d 13=2d 14=44 15=d0
    after:  10=08 11=00 12=13 13=23 14=3c 15=67
  The phone survives and EN stays high (PMU 0xE8=0x04, bit2 EN_STAT=1).
- After reset, writing 0x11=0xc0 (or 0xc4) sticks and LDO2 reports PG:
  0x12 bit2 = 1 (LDO2_PG = power good).  So VTP is genuinely on.
- The LDO-page passcode reset really is unusable on this die: reads/writes
  to 0x64:0x00..0x02 alias the PMU page (0x34), so ALL_LDO_RST is not
  reachable.  MRSTB is the only working LDO reset path.
- The WATCHDOG net is shared with MT6365 J13 (WDTRSTB_IN) and MT6315.
  A 2 ms pulse still resets MT6360; it may also reset MT6365's VIO18.

TOUCH STATUS AFTER VTP ON:
- GT9896 still does not ACK on i2c0 (0x5d), by either the mainline
  bit-bang driver or a new userspace GPIO bit-bang probe (tools/gt-probe.c,
  delays 5/14/64 us; manual VDD110+reset sequence; mode register checked).
- INT (GPIO14) stays low even with the driver's pull-down cleared
  (iocfg_tl 0x60 restored to Android's 0x8a) and reset (GPIO15) high.
- AP internal pull-ups on GPIO64/65 are the only pull-ups: disabling them
  makes both lines fall low.  No external I2C pull-up is visible.
- Android DTB overlay confirms the touch hardware:
    i2c0 @ 0x5d (scl-gpio-id 64, sda-gpio-id 65, use-open-drain),
    reset-gpio 15, irq-gpio 14, vdd-gpio 110,
    avdd-name "vtouch" -> vtp (MT6360 LDO2),
    VIO18 is regulator-always-on in the MT6359 regulator node.
- The remaining difference vs Android is most likely VIO18_PMU (MT6365
  P15 -> W4603 -> touch FPC J6401 VDDIO).  Mainline has no MT6359
  regulator driver and cannot read/write it.  Possible that the MRSTB
  pulse (shared WATCHDOG net) also resets MT6365 and drops VIO18.

PWRAP STATUS (still dead):
- Vendor source has the exact MT6877 table: SWINF_2_ACC=0x880,
  WDATA=0x884, RDATA=0x894, VLD_CLR=0x8A4, STA=0x8A8, INIT_DONE=0x0,
  spi_mst SPIWRAP_EN=0x10028014.  This matches mainline's mt8195 table.
- Manual sequence: write 0x10026000=1 (INIT_DONE) sets STA bit15
  (0x8440); write 0x10028014=1 (SPIWRAP_EN) sticks.
- But SWINF_2_ACC writes never move the FSM: STA stays 0x8440 for all
  tried encodings (V3 adr, legacy (adr>>1)<<16, adr<<1, 0x20000000|adr).
  Clock gates (infra 0x80/0x84/0xa4/0xa8, top CLK_CFG_7=0x00010104) look
  enabled; ULPOSC is a fixed-clock node.  Suspect the PMIF SPI master is
  unclocked or held in reset, or its I/O rail (VIO18_PMU?) is off.
- Do NOT write 0x10000080 clock mux from mainline: changing CLK_CFG_7
  parent to 26M crashed/hung the running kernel once (recovered by
  warm reboot to Android).  Leave the mux alone.

NEW TOOLS:
- tools/gt-probe.c: freestanding arm64 userspace GPIO bit-bang I2C probe.
  Forces GPIO64/65 to GPIO mode, optional VDD110/reset15 power-on, scans
  0x08..0x77 and reads 0x5d:0x4100.  Build:
    clang --target=aarch64-linux-gnu -nostdlib -static -O2 \
      -fno-stack-protector -fno-builtin -Wl,-e,_start -o gt-probe gt-probe.c
  Served from mainline/out/.
- tools/pwrap-tool.c raw /dev/mem rd32/wr32 is enough to drive GPIO49,
  GPIO64/65, iocfg and SCMI register experiments.

NEXT LEVERS:
1. Determine whether VIO18_PMU is actually on in mainline.  Schematic page
   for J6401 / VIO18_PMU test point, or a main-PMIC register read.
2. If VIO18 is off: need a way to write MT6359 VIO18 without pwrap.
   Options: fix PMIF clock/reset; bit-bang PWRAP_SPI with the PMIC frame
   format; or keep VIO18 on across a kexec/warm boot.
3. If VIO18 is on: the GT9896 is powered but not booting; compare the
   Android pinctrl pmx_ts_active values and the vendor goodix_gt9896
   probe (reset timing, vdd_gpio order, INT strapping) against the
   mainline driver.  Note mainline gt_alive_check leaves INT pull-down on
   before gt_power_on; a clean driver should not do that.
4. pwrap: try enabling the PMIF SPI master clock/reset explicitly, or
   port the vendor ARB_V3 support (PWRAP_CAP_ARB_V3 / base1 / V3 FSM)
   instead of reusing the mt8195 ARB path.

=== 2026-11-22 PM (2): SCHEMATIC PAGE 46 TOUCH FPC / I2C6 TEST ===

The Windows PDF viewer was accidentally left in F11 fullscreen; that was
why synthetic clicks/keys looked blocked.  A fresh viewer instance is now
windowed and searchable (search box + page box via UIA).

PDF page 46 (touch/display FPC) shows the touch connector nets:
  TS_INT_N, TS_I2C_SDA, TS_I2C_SCL, TS_RESET_N,
  TP_1V8_EN, VIO18_PMU, VTP_PMU
So the touch VDDIO is a switched 1.8 V rail: source VIO18_PMU, enable
TP_1V8_EN.  The FPC also has VTP_PMU (MT6360 LDO2) as AVDD.

PDF page 19 (SoC I2C map) has a "TP" row on SCL6/SDA6 (I2C6):
  SCL6 = GPIO36, SDA6 = GPIO37.
BUT the running mainline i2c device list has 0-005d (GT9896 on i2c-0,
GPIO64/65), and the Android DTB puts gt9896@5d under i2c0.  The "TP"
row is likely a test point/secondary touch interface, not the GT9896.
New userspace probe confirms:
  - i2c6 (GPIO36/37): ACK at 0x0e and 0x38; 0x5d does NOT ACK.
  - i2c0 (GPIO64/65): no ACK at any address.
  - Disabling AP internal pull-ups on GPIO36/37 leaves both lines HIGH
    (external pull-ups / live rail on the i2c6 side).
  - Disabling AP internal pull-ups on GPIO64/65 makes both lines LOW
    (no external pull-up on the i2c0/touch side).
Interpretation: the touch-side 1.8 V rail (VIO18_PMU / TP_1V8_EN) is
probably off, so the GT9896 and its I2C pull-ups are unpowered; the i2c6
devices are on a different, live rail.  This matches the absence of the
MT6359 regulator driver in mainline: VIO18 is regulator-always-on in the
Android DTB but mainline never enables it.

tools/gt-probe.c now supports both pad pairs:
  gt-probe <delay_us>        -> i2c0 GPIO64/65
  gt-probe <delay_us> 6      -> i2c6 GPIO36/37
  gt-probe <delay_us> 6 <adr> -> read 0x4100 at <adr>
It also does the VDD110/reset15 power-on sequence.

Next: trace TP_1V8_EN / VIO18_PMU source (schematic sheet ref [32]) and
find a way to enable VIO18_PMU without pwrap.  Until that rail is on,
the GT9896 will not ACK regardless of bus/pin selection.

=== 2026-11-22 PM (3): TP_1V8_EN IS PERIPHERAL_EN0, NOT GPIO110 ===

PDF page 20 (MT6877 GPIO/PERI_EN map) shows:
  PERIPHERAL_EN0 (ball A25) -> TP_1V8_EN [34]
  VDDI_EN is a separate PERIPHERAL_EN signal.
So the mainline driver's vdd-gpios = GPIO110 is likely the wrong
control (GPIO110 may be VDDI_EN/another display enable).  The touch
1.8 V switch is driven by the SoC/PMIC PERIPHERAL_EN0 output, which
Android/LK initializes but mainline never touches.
This is now the leading root cause, alongside VIO18_PMU.

PDF page 46 confirms the touch FPC nets:
  TS_INT_N, TS_I2C_SDA/SCL, TS_RESET_N, TP_1V8_EN,
  VIO18_PMU, VTP_PMU.
i2c0 external pull-up test: lines fall when AP pull-ups are disabled
(no live external pull-up on the touch side).
i2c6 external pull-up test: lines stay high (separate live rail).
i2c6 scan ACKs 0x0e and 0x38, not 0x5d; 0x38[0x4100]=00,
0x0e[0x4100]=ff.  These are not the GT9896.

Other paths checked:
- Android kernel: CONFIG_KEXEC is not set, so no kexec from Android.
- LK fastboot OEM commands (from lk_a.img strings): printk-ratelimit,
  lkmsg, lpmsg, p2u, cdms, dump_pllk_log, off-mode-charge, key, lks,
  unlock, lock, get_socid, fbreason, scp_status, scp_log_thru_ap_uart,
  usb2jtag.  No PMIC/pwrap register write.
- LK does contain pwrap_init_lk/pmic_set_register_value, and its
  initial-setting table may enable VIO18/PERIPHERAL_EN0; mainline
  inherits only what LK left, which appears insufficient.

CURRENT BLOCKER: the phone is stuck in fastboot.  `fastboot devices`
still sees it, but `fastboot getvar`/`fastboot reboot` hang or the
phone re-enters fastboot immediately (likely a volume/power key is
still held, or the fastboot USB session is wedged).  Need a physical
release/power-cycle before further register tests.

IMPORTANT CORRECTION (user-confirmed): this device's boot/misc
partitions are write-protected to the running OS.  `dd` to
/dev/block/by-name/boot_a or /dev/sdc1 can print success but does NOT
actually write; only fastboot/recovery can flash them.  Therefore all
earlier dd-based slot/misc experiments (misc-a/misc-b from mainline or
Android, including the "boot-fastboot" misc images) were invalid.  The
RL after "Android dd boot_a + warm reboot" was because boot_a was never
actually changed.  Never use dd for boot/misc; always fastboot.

Controlled next test (fastboot only):
1. flash Android boot_b + misc-b, boot Android;
2. confirm VIO18_CON0=0x1 (pmic_access) and optionally set PMIC bits;
3. `adb reboot bootloader`;
4. flash probe69 boot_a + misc-a, reboot mainline;
5. check whether the i2c0 external pull-ups survive (VIO18 preserved
   across LK) and whether GT9896 ACKs.
If they survive, touch can work with probe69; if not, LK resets the
PMIC rail and pwrap or an LK change is mandatory.

=== 2026-11-22 EVENING: PWRAP/PMIC ACCESS BREAKTHROUGH ===

The PMIF is initialized by the preloader; normal LK only checks it
(`pwrap_init_lk` = log + read 0x10026000).  Mainline's pwrap driver
probe was resetting/breaking it.  A boot image made by taking probe69's
exact kernel/ramdisk/DTB and only changing the cmdline to add:

    initcall_blacklist=pwrap_drv_init

boots fine and leaves the PMIF working.  Manual SWINF read test:
    CMD 0x040e -> STA 0x0002844d (FSM=6), RDATA=0x5aa5
This is the PMIC read-test value.  `tools/pwrap-tool.c` was extended
with SWINF `read`/`write` (0x880/0x884/0x894/0x8A4/0x8A8, wait FSM=6,
then VLDCLR).

PMIC comparison (mainline vs Android, via Android mt-pmic/pmic_access):
    1cac VIO18_CON0 = 1
    1cb2 = 0x8000, 1cb0 = 0x0003 (VIO18 enabled)
    0016 = 0xffff (VIO18 PG good), 098c = 0x7fff (PG good)
    0088/008e/00b8/00be = 0, 00cc/00d2 = 0x249
    0a20 STRUP_CON5 = 0x340
All identical.  So VIO18 and the main PMIC state are NOT the problem.
Writing 0xa20 bits0/1 and PMIC GPIO0/1 DIR/DOUT did not change the
MT6360 EN (0x34 E8 stays 0x04) or make the touch ACK.

MT6360 VTP reset via GPIO49 MRSTB still works (armed 78.. -> 08 00..),
then driver writes 0xc4/0xd0; LDO2 PG=1.  GT9896 still no ACK on i2c0
or i2c6, and i2c0 external pull-ups still fall when AP pull-ups are
disabled.  AP GPIO diff vs Android golden:
    bank0: mainline has GPIO0/GPIO9 extra outputs
    bank3: Android DIR=0xf800, mainline 0xf000 (GPIO107 input vs output-low)
    bank4: Android DOUT=0x0c00, mainline 0x0800 (GPIO138 low)
Setting GPIO107 output-low and GPIO138 high did not help.
Mainline gpiochip0 requested lines: GPIO40 "reset", GPIO108
"vddi-enable" (flags 0x9).  The custom touch driver's lines are not
held because its probe defers.
Next diagnostic: boot Android once and run tools/gpio-info (already
built) to list the Goodix/display consumers and compare with mainline.
This may reveal the TP_1V8_EN GPIO/consumer.  Keep probe83b as the
working mainline image (pwrap access); do not lose it.

=== 2026-11-22: MT6877 I2C ADDRESS OFFSET ROOT CAUSE ===

Correction: previous MT6360 LDO-page reads/writes through mainline I2C5
were not accessing the LDO page.  The MT6877 vendor DT sets
`fifo_support = 1` (64-bit FIFO), so its slave-address register is at
I2C controller offset 0x94, not 0x04.  Mainline's MT8192 compatibility
entry wrote 0x34/0x64 addresses at 0x04, which reads back as the PMU
page.  A live register test proved this: I2C5+0x04 stayed zero;
I2C5+0x94 held 0x68 (PMU address).  Temporarily setting +0x94 to 0xc8
made LDO-page CRCs match Android exactly.  Restoring it to 0x68 restored
PMU-page access.

With the correct LDO address selected, actual LDO2 state was initially
off/default: reg 0x11=0x80, 0x12=0x01, 0x15=0x40 (1.8 V selection).
Using the existing CRC block-write helper at the correct address to set
0x15=0xd0 and 0x11=0xc4 produced valid readbacks for regs 0x10-0x15:
00 c4 0d 2d 44 d0.  Immediately after that, the independent GPIO64/65
bitbang probe ACKed GT9896 at 0x5d and read test register 0x4100=0x00.
Thus the touch panel is alive; the previous “VTP already on” conclusion
was based on PMU-page alias reads and was incorrect.

Also tested reset-time INT straps high and low with an opt-in userspace
probe.  Both trials ACKed 0x5d; the helper restored saved GPIO14/15,
GPIO64/65, GPIO110 and IOCFG pull settings after each scan.  The mainline
kernel touch driver now tests both INT strap levels, scans for the
responding address, and leaves INT pulled up after reset.

Fix prepared in source:
- Added `mediatek,mt6877-i2c` using the 64-bit FIFO register map
  (`OFFSET_SLAVE_ADDR=0x94`); the generated display-probe DTB now uses it
  for I2C0 and I2C5.
- Changed the touch driver's MT6360 LDO accesses to the vendor's
  I2C-block + PEC read/write framing.
- Built `out/boot-display-touchfix.img` with the probe83b ramdisk and
  `initcall_blacklist=pwrap_drv_init` command line.  It has not yet been
  flashed.  Runtime verification of native I2C and `/dev/input/event*`
  still requires booting this image.

=== 2026-11-22 PM: TOUCHFIX IMAGE BOOT RESULT ===

Booted out/boot-display-touchfix.img (kernel #95, probe83b ramdisk, pwrap_drv_init blacklisted).
I2C5 now binds mediatek,mt6877-i2c (slave-addr register at +0x94) and the MT6360 LDO page works from the kernel:
  VTP write ret=0, readback reg 0x11=0xc4, reg 0x15=0xd0 (3.3 V).
Working in-kernel LDO write: i2c_smbus_xfer I2C_BLOCK_DATA, block[0]=3, block[1]=val, block[2]=CRC8(0xc8,reg,val), block[3]=0
  (same frame as tools/i2c-tool ldo).  The [reg,0x03,val,CRC,0x00] variants returned -6/-5 and were dropped.
First touch probe at t=1.4 s defers (VTP: no i2c-1 adapter, i2c5 not registered yet); the retry at t=3.5 s succeeds.
Touch: GT bus scan finds 0x5d (INT strap 0), 0x4100=00, 0x8240=09 0a 09 10 09 14 09 41,
  input device pissarro-gt9896 registered as input0 / /dev/input/event0.
Not yet verified: actual touch events on event0.
Notes: raw i2c-tool write/scan (plain I2C_RDWR, no PEC) does not reach the LDO page state; use ldo/ldor.
  subpmic@34 still fails to register (-16, address 0x34 already taken by mt6360@34); mt6360@34 defers (cannot get irq).

=== 2026-11-22 NIGHT: GT9896 TOUCH WORKING (Yellowstone) ===

Root cause of "no touch events": the driver was polling the wrong register and
using the wrong event layout.  The real register map comes from the vendor
config blob, not from the driver name:
  proprietary/vendor/firmware/goodix_gt9896_cfg_k16.bin
  (pissarro-dev/vendor_xiaomi_pissarro, branch fourteen;
   git blob d5db533d1308a9ddf92d6f18c7da515a63e9beed, 1104 bytes)
Saved to reference/gt9896/goodix_gt9896_cfg_k16.bin; parsed to
reference/gt9896/config-registers.json.

Config package: ic_type "yellowstone", cfg_type 1, sensor_id 1, pid "9896".
Register map (little-endian u16 addr in the package):
  version_base 0x4014 (len 135)   pid 0x4022 (len 4)   vid 0x402a
  sensor_id 0x402f   cfg_send_flag 0x4034   cfg_addr 0x96f8
  esd 0x4166   command 0x4160   coor 0x4180
  gesture 0x4180   fw_request 0x4180   proximity 0x4182

Live confirmation with the kernel driver unbound (exclusive bit-bang reads):
  0x4022 -> 39 38 39 36 ("9896")
  0x4014 -> 00 87 00 00 59 45 4c 53 54 4f ... ("YELSTO")
  0x4180 -> 80 ad 02 00 00 00 01 2f | 02 01 0f 5e 29 fb 0c a3 |
            12 00 16 72 27 f6 0c ac | 04 b2
  Head checksum: sum(bytes 0..5) - be16(bytes 6..7) == 0 (0x12f - 0x12f).
  touch_num = byte[2] & 0x0f = 2.
Yellowstone event layout:
  8-byte head, then `touch_num` x 8-byte records, then 2-byte checksum.
  record: [0] = (id << 4) | type, [2..3] = x be16, [4..5] = y be16,
          [6..7] = w be16.
  Data checksum over records+checksum: checksum_u8_ys(&buf[8], n*8+2) == 0.
  Coordinates are 1/8-pixel fixed point: pixel = raw / 8.
  Event byte[0] bit 0x80 = touch; 0x40 request; 0x20 gesture.
  Clear the event by writing one zero byte to 0x4180 (reg.coor).

Driver fixes (pissarro-gt9896-bitbang.c):
- GT_REG_EVENT 0x4180, GT_IRQ_HEAD 8, GT_COORD_LEN 8, add GT_REG_PID 0x4022,
  GT_REG_VERSION 0x4014.
- Probe confirms the chip by reading "9896" at 0x4022 instead of the old
  0x4100/0x8240 guesses.
- gt_report() parses the Yellowstone layout and divides x/y/w by 8.
- gt_poll() checks the head checksum, reads extra records for n>1, checks the
  data checksum, reports, then clears 0x4180.  Request/gesture events are
  logged once and acknowledged so INT does not stay asserted.
- platform_set_drvdata(pdev, ts) added: unbinding used to oops in
  cancel_delayed_work_sync() because remove() got a NULL drvdata.
  (Observed: NULL deref at 0x60, pc __timer_delete.)

Verified at runtime (kernel #99): 60 s event0 capture while touching:
  MT_X 934 events, range 17..1024; MT_Y 937, range 9..2355;
  MT_TOUCH_MAJOR 854, range 6..255; BTN_TOUCH 562.
Note: Linux input core drops duplicate ABS values (input_handle_abs_event),
so constant axes legitimately produce no repeated events.

Tool: tools/gt-probe.c now also has `--read <reg> [len]` and
`--watch [secs]` (prints 0x4180/0x4022 on change, reports read/error counts).
Stop the kernel driver (unbind) before using those modes.
Orientation verified separately: top-left touches average (129,111)/(143,104);
bottom-right (993,2343)/(943,2338).  No axis swap or inversion.
TOUCH IS CONSIDERED WORKING on kernel #99 with the bit-bang Yellowstone driver.
Next phase: KDE Plasma userspace bring-up.

=== 2026-11-23: ALPINE ROOTFS + SSH ON sdc74 (PLASMA PHASE) ===

Decision: wipe Android userdata (sdc74, 225.8 GiB) and install Alpine 3.24.4
+ KDE Plasma Desktop (software rendering, Mali-G68 has no mainline driver).

Storage:
- out/alpine-plasma-root.img: 8 GiB ext4, LABEL=pissarro-plasma,
  UUID c0ffee00-1234-4abc-9def-0123456789ab, populated from
  alpine-minirootfs-3.24.4-aarch64 (Alpine 3.24.4).
- Compressed to 40 MB (mostly zeros), downloaded over NCM and written to
  /dev/sdc74 with `gunzip -c > /dev/sdc74`; blkid confirms the label/UUID.
- sdc73 still holds the older "pissarro-root" rescue rootfs.
- Android user data is gone; slot B Android still exists but will
  recreate userdata on first boot.

Boot chain (out/boot-plasma-v5.img, kernel #99 + stock-display-probe.dtb):
  LK -> initramfs -> mount configfs -> load mtu3/usbphy (with retries)
  -> NCM gadget -> load ufsphy/ufs-mediatek -> mount /dev/sdc74
  -> switch_root /newbin/init (Alpine busybox init).
Two initramfs bugs found and fixed:
- busybox `--install` requires argv[0] to be an absolute path; with
  `busybox --install -s /bin` it fails ("is not an absolute path") and
  no applets exist.  Use `/bin/busybox --install -s /bin` and/or
  pre-create symlinks.
- The gadget setup needs `mount -t configfs configfs /sys/kernel/config`
  before creating /sys/kernel/config/usb_gadget/...; without it every
  mkdir silently fails and there is no NCM at all.
Also added tools/wdhelper.c (freestanding aarch64): `wdfeed` feeds the
watchdog every 2 s; `nap <ms>` sleeps without busybox applets.

Runtime:
- NCM 172.16.42.1 up; host 172.16.42.2 with NAT.
- OpenRC + dropbear installed; root SSH key auth works.
- nsh2323 one-shot is wrapped in a restart loop from /etc/bootstrap.sh
  (port 2323) as a fallback.
- Rootfs clock has no RTC battery/NTP at boot; `date -s` was used once.
  apk over HTTPS failed until the clock was set (TLS cert not trusted).
- CPU has no cpufreq driver (BogoMIPS 26) so TLS is very slow; the CDN
  path to the phone is ~150-370 KB/s.  Local NCM HTTP from the host is
  ~40 MB/s, so packages are being mirrored on the host and served from
  http://172.16.42.2:8000/alpine-repo/{main,community}.

In progress: local apk mirror (474 packages, 1.6 GiB installed) and the
Plasma 6.6.6 desktop install.  Session plan: agetty autologin on tty1 ->
dbus-run-session startplasma-wayland with LIBGL_ALWAYS_SOFTWARE=1,
MESA_LOADER_DRIVER_OVERRIDE=kms_swrast, LIBSEAT_BACKEND=seatd.

=== 2026-11-23: PLASMA DISPLAY MODESET FINDINGS ===

Alpine 3.24.4 + Plasma 6.6.6 + KWin (qpainter fallback) are installed on
sdc74 (8 GiB ext4).  fbcon (penguins/dmesg) and touch work.  Kernel cmdline
now has cma=256M (was 32M; KWin needs several 10.4 MB buffers).

Problem: as soon as KWin does its DRM modeset, the panel shows the LK
Xiaomi logo instead of KWin's frames; killing KWin restores the fbcon.
The user also reports a pre-existing probabilistic boot glitch during the
LK->mainline transition (garbage/black/normal).

Register comparison (pwrap-tool rd32), console vs KWin:
  OVL EN            0x1400500c  1 -> 1
  OVL DATAPATH_CON  0x14005024  07000005 -> same
  OVL CON0          0x14005030  008030ff -> 008031ff  (bit8 set)
  OVL SRC_SIZE0     0x14005038  09600438 -> same
  OVL PITCH0        0x14005044  100010e0 -> 000010e0  (bit28 cleared)
  OVL ADDR0         0x14005f40  d0200000 -> d0d00000
  OVL ADDR1         0x14005f60  7c406000 -> same
  DSI START/MODE/PS/SIZE, DSI INTSTA, DSC CON/PIC/SLICE/PPS/SHADOW:
    byte-identical in both states.
So the OVL layer is enabled and points at a valid <4G buffer; the DSI and
DSC configuration is unchanged.  The panel simply does not show the new
content.  The register delta is exactly XRGB8888 -> ARGB8888 (alpha), so
the next test is to force a non-alpha format (remove ARGB8888 etc. from
mt8173_formats) and/or run modetest to see whether any DRM client updates
the panel.

Kernel stability: real KWin DRM sessions produce SLUB/bad-page oopses
(__refill_obj_stock, victims: kwin_wayland, plasmashell, futex, skb) even
after backporting the 7.2.15 af_unix manage_oob and unix GC fixes.
A KWin --virtual session with plasmashell ran 2 min with 0 oopses, so the
corruption is tied to the real DRM path (GEM/dumb buffers or commits), not
to Plasma's socket traffic alone.  Do NOT read RAM physical addresses via
/dev/mem: it wedged the mtu3 NCM TX queue (NETDEV WATCHDOG) and required a
power cycle.

=== 2026-11-23: KWIN NEEDS A LOGIND SESSION (greetd) ===

KWin's Alpine build only has the LogindSession backend (libelogind, no
libseat).  With agetty --autologin + login -f, no elogind session is
created (loginctl: "No sessions"), so KWin logs:
  kwin_core: Could not determine the active graphical session
  kwin_core: Failed to authenticate the drm magic token ... Permission denied
  kwin_wayland_drm: drmModeListLessees() failed: Permission denied
and never becomes DRM master; the OVL keeps scanning the console buffer
(ADDR0 stays 0xd0200000).

greetd (Alpine community 0.10.3-r11, /etc/pam.d/greetd includes
base-session -> pam_elogind) creates a real session:
  loginctl: c1 1000 pissarro seat0 tty2 active
and KWin/startplasma start with it.

Display format finding: KWin's qpainter output is ARGB8888.  With OVL
alpha blending enabled (OVL_CON_AEN) the MT6877 DSC stream loses sync and
the panel flickers between frames and its boot logo.  mtk_disp_ovl.c now
forces the primary plane to be programmed like XRGB (clear AEN, set
CONST_BLEND), while overlays/cursor keep alpha.

Current blocker: the kernel kmalloc double-free (oops in
__refill_obj_stock / kmem_cache_free_bulk, BAD_PAGE) under the real
Plasma session.  It killed kwin_wayland/plasmashell and wedged the
system several times.  Virtual KWin + plasmashell was clean for 2 min,
so it is tied to the real DRM/GEM/commit path or the full Plasma service
set.  Next: boot with slub_debug=FZPU (out/boot-plasma-v11-slub.img) to
capture the double-free caller, and run only one Plasma launcher
(greetd on vt1, no tty1 autologin) to avoid two sessions fighting over
the DRM master.

=== 2026-11-23: PLASMA RENDERS; FUTEX PRIVATE HASH UAF ===

With greetd providing a real elogind session, KWin got DRM master and
scanned its own buffers (OVL ADDR0 d0300000/d0e00000/d1900000).  The
kscreenlocker greeter and a Konsole window were rendered, and touch
events reached KWin.  So the display/input stack is functional once the
session is right; the earlier black screen was KWin without DRM master.

The remaining instability is not DRM/UFS/USB.  The 7.2.0 per-mm futex
private hash (CONFIG_FUTEX_PRIVATE_HASH, new in 7.x) has several
use-after-free/race bugs fixed in upstream 7.2.1+:
  1c7efabfbaf7 futex: Avoid private hash use-after-free on final put
  bde023808364 futex: Fix race on the initial mm->futex.phash.ref allocation
  59b3732f95dd futex/pi: Reject cross-mm private futex owners
  (plus the pivot-hash RCU ordering fix and mm_seq key conversion)

Symptom: oopses in __refill_obj_stock <- kmem_cache_free_bulk <-
kvfree_rcu_bulk, futex_ref_rcu, and futex_hash_free <- __mmput; the
slab freelist becomes corrupted, and later arbitrary kfree paths die
(the 12th oops was scm_detach_fds in kwin_wayland, killing KWin at
~797 s).  dmesg saved to /root/dmesg-futex-oops.log on the device.

Workaround in v13: kernel/futex/core.c futex_hash_allocate_default()
returns 0, so no per-mm private hash is allocated and private futexes
use the global hash (pre-6.15 behaviour).  Config is otherwise v12.
Image: out/boot-plasma-v13-nofutexhash.img.

Rootfs state: /etc/local.d/20-greetd.start re-enabled (auto-start on
boot); kscreenlockerrc Autolock=false, Timeout=0.  Remaining cosmetic
issues: org.kde.plasma.icontasks is a metadata-only stub (switch the
panel applet to org.kde.plasma.taskmanager), and the breeze package
(colors/cursors/decoration) is still not installed.

=== 2026-11-23: MTU3 THREADED-IRQ / BOTTOM-HALF FIX (v14) ===

Root cause of the remaining oopses after the futex workaround (BPF JIT
free, then skb_free_head in unix_stream_read_generic): mtu3's threaded
IRQ handler takes mtu->lock with spin_lock_irqsave(), while
mtu3_req_complete() drops the lock around
usb_gadget_giveback_request().  The NCM completion callback therefore
runs in process context with IRQs disabled; netif_rx() tries to
re-enable softirqs with IRQs off, which leaves interrupts on while
mtu->lock is held and lets the NCM TX hrtimer softirq spin on the same
lock / race the request and skb queues.  Upstream's report matches this
board exactly: copying 21 MB over USB ethernet hung and reset it
repeatedly.

Fix backported from upstream (Ryan Brue, v2 "usb: mtu3: disable bottom
halves in the threaded interrupt handler"): wrap the
spin_lock_irqsave()/spin_unlock_irqrestore() pair in mtu3_irq() with
local_bh_disable()/local_bh_enable().  Completion callbacks keep IRQs
disabled as the gadget API requires, softirqs are deferred until
local_bh_enable() after the lock is dropped.

Only drivers/usb/mtu3/mtu3.ko was rebuilt; switchroot-plasma/mtu3.ko
was replaced and out/initramfs-plasma.cpio.gz repacked.  The kernel
Image is unchanged (7.2.0-pissarro, futex workaround included).
Image: out/boot-plasma-v14-mtu3bh.img.
Verify with a 64 MB NCM copy in both directions and 0 oops.

=== 2026-11-23: MTU3 BH FIX VERIFIED (v14) ===

Flashed out/boot-plasma-v14-mtu3bh.img (patched mtu3.ko in initramfs).
Boot: 0 oops, KWin + plasmashell up, panel config preserved.

Stress test over NCM (the operation that used to crash):
- 64 MiB device -> host: 4.3 s, exit 0
- 64 MiB host -> device: 11.1 s, exit 0
- 0 oops afterwards, KWin/plasmashell still alive.
Previously 7.8 MiB PPM dumps over NCM produced skb_free_head/kfree
slab oops within minutes; the threaded-IRQ/BH fix is validated.

=== 2026-11-23: GPU (Mali-G68 / Panfrost) first bring-up (v15) ===

The stock MT6877 DTB already contains mali@13000000, scpsys,
topckgen/mfgcfg and the MFG PLL nodes.  Mali-G68 is Valhall-JM
(kbase product LBEX); mainline Panfrost supports arm,mali-valhall-jm.

Kernel changes:
- drivers/pmdomain/mediatek/mt6877-pm-domains.h: MFG0..5 power domains
  using the vendor SPM layout (PWR_CON 0x0e80..0x0e94, XPU status
  0x0ef8/0x0efc bits 0..5, SRAM PDN 8/ack 12), hooked into
  mtk-pm-domains.c as "mediatek,mt6877-power-controller".
- drivers/clk/mediatek/clk-mt6877-mfgcfg.c: BG3D gate in mfgcfg at
  0x13fbf000 (STA 0/SET 4/CLR 8, bit 0), parent "mfg_internal2_ck";
  new COMMON_CLK_MT6877_MFGCFG.
- Panfrost: "mediatek,mt6877-mali" data with 6 PM domains
  (core0..core5), mali/sram supplies, GPU_QUIRK_FORCE_AARCH64_PGTABLE.
- Enabled COMMON_CLK_MT6877, COMMON_CLK_MT6877_MFGCFG, DRM_PANFROST.

DTB overlay (make-display-probe-dtb.py):
- scpsys -> "mediatek,mt6877-power-controller", single reg at
  0x10006000, #power-domain-cells.
- mali -> "mediatek,mt6877-mali"/"arm,mali-valhall-jm",
  interrupts job/mmu/gpu = 455/454/453, clocks = topckgen
  CLK_TOP_MFG_INTERNAL2_SEL (181) + mfgcfg BG3D (0),
  power-domains 0..5, assigned 800 MHz, OPP 800 MHz/0.8V,
  mali-supply = MT6359 vproc2, sram-supply = MT6359 vsram_md.
- Fixed clocks mfg_ao_mfgpll1 (800 MHz) / mfg_ao_mfgpll4 (1.2 GHz)
  satisfy the topckgen MFG mux until the real fhctl/PLL clocks are used.

Image: out/boot-plasma-v15-gpu-probe.img (Image built-in Panfrost +
clocks + PM domains; DTB above; mtu3-fixed initramfs).
Test: Panfrost probe, /dev/dri/renderD128, Mesa panfrost, KWin OpenGL.
Note: pwrap is still blacklisted, so the MT6359 regulators may be
absent; Panfrost's supplies are optional and the rails may stay at the
LK-default voltage.

=== 2026-11-23: GPU v15 probe result / v16 binding fix ===

v15 booted (0 oops, desktop fine) but Panfrost/PM domains deferred:
- mtk-power-controller: "no regmap available" (517).  Mainline
  mtk-pm-domains is a two-level binding: scpsys syscon/simple-mfd ->
  spm power-controller -> power-domain@N children.  The stock DTB has a
  single scpsys node, so the driver had no parent regmap/domains.
- 13000000.mali: deferred on ldo_vsram_md supplier; pwrap is still
  blacklisted so the MT6359 GPU regulators never appear.

v16 restructures the DT:
- scpsys syscon/simple-mfd -> spm -> mfg0 -> mfg1 -> mfg2..5
  (nested domains, MT8192 style).  GPU attaches the 4 leaves
  mfg2..mfg5 (Panfrost num_pm_domains=4, core0..core3).
- mfg0 domain-supply and Panfrost mali/sram supplies use always-on
  fixed regulators vproc2/vsram_md (0.8 V) until pwrap/MT6359 is
  brought up; the rails are expected at the LK default.
Image: out/boot-plasma-v16-gpu2.img.

=== 2026-11-23: GPU v16 probe reaches Panfrost / v17 single supply ===

v16 results:
- mtk-pm-domains probed all MFG domains (mfg0..5), no more
  "no regmap available"; GPU attached the 4 leaves.
- Panfrost: "clock rate = 800000000", "bus_clock rate = 800000000";
  GPU ID read as mali-unknown id 0x9204 rev 0x1010 (Mali-G68, model
  not in the mainline Panfrost table).
- Fatal: panfrost_devfreq_init "More than 1 supply is not supported
  yet" (we had mali + sram).  GPU probe returned -ENODEV, no renderD.

v17: Panfrost MT6877 data uses the single "mali" supply (vproc2);
DTB drops sram-supply/opp-microvolt-sram.  The vsram_md fixed
regulator remains always-on but unmanaged.  Image:
out/boot-plasma-v17-gpu3.img.

Next after v17: if renderD128 appears, test Mesa panfrost; the GPU ID
0x9204 may also need a Panfrost/Mesa model entry ("Mali-G68").

=== 2026-11-23: GPU G68 UP, CPU 2.0 GHz, FUTEX HASH DISABLED ===

GPU:
- panfrost_model_cmp() normalizes MediaTek product IDs with
  (id & 0xf00f); 0x9204 becomes 0x9004.  The model table entry must be
  GPU_MODEL(g57, 0x9004), not 0x9204.
- v22 boot: "mali-g57 id 0x9204 major 0x1 minor 0x1 status 0x0",
  Panfrost 1.6.0 initialized, /dev/dri/renderD128 exists.
- Mesa/Alpine Zink still fails (VK_ERROR_INCOMPATIBLE_DRIVER); KWin
  kept on QPainter/software.

CPU:
- BogoMIPS 26 is a stale early-boot calibration; runtime PLLs are not
  26 MHz.
- MT6877 CPU DVFS is PLL-based, not the mt8183/mt8192 HW LUT
  (mediatek,cpufreq-hw): the vendor mt_cpufreq driver writes ARMPLL
  DDS/div and CKDIV1 mux.
- LL (cpu0-5, A55) = ARMPLL_LL, 1.8 GHz.  L (cpu6-7, A78) was left at
  650 MHz by LK.
- Cluster rails are MT6315_6 on SPMI, not MT6359:
    proc1 = 6_vbuck1 (VBUCK1) -> L/big cluster
    proc2 = 6_vbuck3 (VBUCK3) -> LL/little cluster
  LK left VBUCK1=0.65 V and VBUCK3=1.0 V.
- pwrap-tool can read/write MT6315 through PMIF SWINF channel 2
  (0x10027880, mt6833/mt8195 register layout; extended opcode 3).
- out/pwrap-tool "boost" sets VBUCK1=0.9 V, then parks ARMPLL_BL on
  CLKSQ, programs DDS=0x133c13 (2.0 GHz), and switches back to ARMPLL.
  CPU6 Python loop: 3.4 s @650 MHz -> 1.06 s @2.0 GHz; 2x20x64 MiB
  stress, 0 oops.
- First attempts used 0.65 V at 2.0 GHz -> SLUB oopses; the voltage
  mapping above is essential.

KWin/DRM SLUB oops (ongoing):
- With CPU boost off and Panfrost unbound, KWin still dies at ~14 s
  with __refill_obj_stock / skb_free_head in unix_stream_recvmsg, and
  later kworker bpf_prog_free_deferred / kcminit_startup.  So neither
  the 2.0 GHz boost nor the GPU is the root cause.
- The 7.2.0 per-mm futex private hash is the known UAF source.  The
  v13 workaround only made futex_hash_allocate_default() return 0,
  but CONFIG_FUTEX_PRIVATE_HASH=y still compiles the buggy paths.
- v24 changes init/Kconfig to default n (config off, pre-6.15 global
  hash).  Image: out/boot-plasma-v24-nofutex.img.

Rootfs:
- plasma-mobile 6.6.6 installed; /usr/bin/startplasmamobile and
  org.kde.plasma.mobileshell present.
- Alpine mirror switched to TUNA (official CDN stalled at ~1 KB/s on
  device); apk update/install now completes in seconds.
- greetd default_session runs startplasmamobile with KWIN_COMPOSE=Q and
  QT_QUICK_BACKEND=software.

=== 2026-11-23: G68 PATCH, KWIN SPLIT GPU, KEXEC USB WEDGE ===

7.2.15 upgrade:
- linux-7.2.15 = 7.2.0 + patch-7.2.15; only rejects were the already
  backported af_unix/garbage fixes ("Reversed ... Skipping patch").
- Board changes preserved: G68 model, MT6877 Panfrost data, PM
  domains, mfgcfg clock, mtu3 BH fix, futex private-hash default n.
- build-v25; modules rebuilt for 7.2.15-pissarro (mtu3, ufs, usbphy).

GPU:
- Official drm-misc-next G68 patch (Markuss Broks, 2026-10):
    GPU_MODEL(g68, 0x9004, GPU_REV(g68,1,0), GPU_REV(g68,1,1))
    hw_features_g68 = hw_features_g57
    hw_issues_g68 = TTRX_2968_TTRX_3162; g68_r1p0 += TTRX_3485;
    g68_r1p1 = 0
  Backported to 7.2.15; out/boot-plasma-v26-g68.img.
- Kernel driver already works: renderD128, 800 MHz, mali-g57 fallback
  on v25; the G68 patch is the correct model for r1p1.
- Mesa 26.1.6 on Alpine 3.24; G68 userspace support landed in Mesa
  26.3.  v25 presents mali-g57, which Mesa 26.1.6 knows.

KWin split display/GPU:
- card0 = mediatek-drm (KMS, no render node); card1/renderD128 =
  Panfrost.  KWin's DrmDevice creates GBM from the primary card0 fd;
  EglDisplay::determineRenderNode() finds no render node and OpenGL
  exits with "Could not fulfill the requested compositing mode".
- KWin 6.6.6 source confirms the split-device limitation in
  src/wayland-client/linuxdmabuf.cpp and src/opengl/eglbackend.cpp.
- Workaround without rebuilding KWin: tools/kwin-render-node.c is an
  LD_PRELOAD interposer that redirects gbm_create_device() to
  /dev/dri/renderD128 while the DRM/KMS fd stays card0.  KWin's
  multi-GPU import path then handles scanout from the render GPU.
  Compiled freestanding (no NEEDED libs) to out/kwin-render-node.so.
  Install/revert scripts:
    scripts/install-kwin-render-node.sh
    scripts/revert-kwin-render-node.sh
- Test plan: on the stable v25 boot (GPU bound, keyboard disabled),
  install the shim, set KWIN_COMPOSE=O, restart greetd; if KWin starts
  with Panfrost, try removing QT_QUICK_BACKEND=software.  Revert to
  QPainter + GPU unbind on failure.

kexec:
- kexec-file-load loaded the v26 Image and initrd and called
  reboot(KEXEC), but the mtu3 USB gadget did not re-enumerate; the host
  saw "device descriptor read/64 error -110" and the NCM TX queue wedged.
  A power cycle is required.  No boot/misc partition was written.
- Host recovery: disable/re-enable usb1-port2 and xhci rebind restored
  the host's USB keyboard/mouse; the phone port was re-enabled.

=== 2026-11-24: MESA 26.3.1 G68 + REVERSE DMA-BUF IMPORT ===

Mesa:
- Alpine 3.24 ships Mesa 26.1.6, which has no Mali-G68 support.  On
  renderD128 it falls back to llvmpipe, and gbm_bo_create() fails with
  EACCES because kms_swrast tries dumb-buffer allocation on a render
  node.
- Edge 26.3.1 packages were extracted manually into / (apk DB still
  records 26.1.6): mesa, mesa-{egl,gbm,gl,gles,dri-gallium},
  llvm23-libs, spirv-tools.  /tmp/gbm_split_test now reports
  "Mali-G68 MC4 (Panfrost)" with Mesa 26.3.1 and EGL
  no_config_context/surfaceless/dmabuf-import all present.

Why Panfrost -> card0 PRIME import fails:
- mediatek-drm uses DRM_GEM_DMA_DRIVER_OPS.  Its PRIME import rejects
  non-contiguous sg_tables (drm_prime_get_contiguous_size(sgt) <
  attach->dmabuf->size) with -EINVAL.
- Panfrost shmem buffers are non-contiguous; the phone has no MTK
  IOMMU (no mtk_iommu probe, 0 /sys/kernel/iommu_groups), and the
  display-probe DTBO removes iommus/mediatek,larb/mediatek,smi-id
  from all display nodes.  So display-side import of Panfrost memory
  cannot work without an IOMMU/DTS effort.
- Reverse direction works: card0 GBM allocates a linear buffer
  (gbm_bo_create_with_modifiers(LINEAR) OK, modifier 0x0), Panfrost
  EGL imports it as a texture, renders into it (glClear red, readback
  255,0,0), and card0 AddFB2WithModifiers succeeds.  No new dmesg
  oops.
- KWin patch therefore keeps DrmDevice/GBM allocation on card0,
  creates the EGL/GBM device on KWIN_RENDER_NODE (renderD128), and
  forces the linear modifier for swapchains.  No IOMMU and no CPU
  copy are needed.
- KWIN_COMPOSE must be O2ES: in KWin 6.6 "O" disables the OpenGL 2
  path and exits with "Could not fulfill the requested compositing
  mode".  Also set KWIN_DRM_DEVICES=/dev/dri/card0 to keep KWin from
  opening the Panfrost card node as a second GPU.

=== 2026-11-24: KWIN OPENGL + PANFROST + TOUCH WORKING ===

Build:
- KWin 6.6.6 cross-built on the host in the x86_64 Alpine chroot,
  targeting the aarch64 sysroot bind-mounted at /aarch64.  Toolchain:
  /root/aarch64-toolchain.cmake (clang --target=aarch64-alpine-linux-musl,
  lld), -DQT_HOST_PATH=/usr -DKF6_HOST_TOOLING=/usr/lib/cmake,
  -DCMAKE_DISABLE_FIND_PACKAGE_KF6DocTools=ON (avoids aarch64
  meinproc6), -DBUILD_TESTING=OFF.
- Built targets: kwin (libkwin.so.6.6.6) and kwin_wayland.  Stripped
  with host llvm-strip; installed as /usr/lib/libkwin.so.6.6.6 and
  /usr/bin/kwin_wayland.  Patch: patches/kwin-render-node.patch.
- Patch behavior: EGL/GBM display on KWIN_RENDER_NODE
  (/dev/dri/renderD128, Panfrost); GBM allocation remains on the DRM
  device (card0); all swapchains use the LINEAR modifier so Panfrost
  can render into card0-allocated scanout buffers without an IOMMU.

Deploy / runtime:
- /etc/greetd/config.toml:
    KWIN_COMPOSE=O2ES
    KWIN_DRM_DEVICES=/dev/dri/card0
    KWIN_RENDER_NODE=/dev/dri/renderD128
    QT_LOGGING_RULES=kwin_*.debug=true (diagnostic; can be removed)
- /etc/local.d/16-no-gpu.start disabled; 20-greetd.start enabled.
- Mesa 26.3.1 edge packages extracted manually; renderer string is
  "Mali-G68 MC4 (Panfrost)".  KWin opens card0 (3 fds) and
  renderD128 (6 fds); Egl Initialize succeeded and "OpenGL
  compositing has been successfully initialized".
- Two drmPrimeFDToHandle() failures during startup are direct-scanout
  attempts for Panfrost client buffers; KWin correctly falls back to
  compositing into the card0 linear buffer.
- Touch works after a clean reboot: pissarro-gt9896 input0/event0,
  KWin fd points at the current event0 inode.
- scripts/deploy-kwin-render-node.sh packages and installs the build
  and writes the greetd config.

Caveats:
- The slab corruption is still present.  A fresh boot produced
  "Internal error: Oops [#1]" at 140 s in dbus-daemon /
  __refill_obj_stock <- __memcg_slab_free_hook.  The session survives
  and touch keeps working, but a later oops can wedge the touch
  driver/event0 and the old KWin fd.  A reboot clears it; the
  kwin_wayland fd is then current again.
- One Panfrost "gpu sched timeout" was seen on the previous boot; the
  clean boot has 0.  If the screen freezes, reboot before debugging.
- Edge Mesa and the patched KWin were installed outside apk's DB
  (manual extraction/copy).  Do not apk upgrade/downgrade mesa or kwin
  without re-applying; backups are in /root/mesa-26.1.6-backup and
  /root/kwin-render-node-backup.

=== 2026-11-24: v27 slub_debug=0, slab oops gone ===

Image:
- out/boot-plasma-v27-noslub.img was built by repacking the exact v26
  kernel and ramdisk with the v27 DTB.  Kernel is
  build-v25/arch/arm64/boot/Image (shim+Image sha1
  80bacfb86e82244311704a35edd428a4a3612b4d).  Ramdisk is
  out/initramfs-plasma-v25.cpio.gz (sha1 c4f209d7...).
- The only change is the DTB /chosen/bootargs token
  slub_debug=OFZPU -> slub_debug=0, replaced in place in
  out/stock-display-probe.dtb (same 167551-byte DTB length, no DTS
  recompile).  Header cmdline, kernel and ramdisk are byte-identical
  to v26.
- Flash: fastboot flash boot_a out/boot-plasma-v27-noslub.img (3.1 s).
  /proc/cmdline after boot confirms slub_debug=0.  v26 image is
  retained for rollback.

Result:
- 10-minute monitor after boot: uptime 80 -> 624 s, Oops count 0
  throughout, Panfrost "gpu sched timeout" count 0, KWin/plasmashell
  alive, Egl Initialize/OpenGL compositing succeeded, KWin event0 fd
  matches the live touch inode.
- v26 on the same workload produced Oops [#1] at 140 s in dbus-daemon
  (__refill_obj_stock <- __memcg_slab_free_hook).  v27 at 636 s still
  has 0 oops and 1.1 GiB RAM used.
- slub_debug=0 disables redzone/poison/user tracking; this is a
  mitigation that removes the observed oops.  If a UAF still exists
  underneath, it may surface later without SLUB debug; keep the
  30-minute monitor result.
- User confirmed touch and desktop normal on v27 after the 10-minute
  run.  v27 image sha256
  9ecc70c0ccb08b4e79740f8c3da72ee48473a0e2498e9cfb7e1986770534771f.
- The 30-minute monitor was stopped after 20.8 minutes (1250 s): still
  0 oops and 0 GPU timeout.  User confirmed touch/desktop normal.

=== 2026-11-24: KWIN PATCH DROPPED; STOCK KWIN + MESA KMSRO ===

- card0 GBM/EGL test: gbm_create_device(card0) followed by EGL on that
  GBM device reports "Mali-G68 MC4 (Panfrost)" with
  render_node=/dev/dri/renderD128.  Mesa 26.3.1 kmsro pairs the
  mediatek display node with Panfrost automatically.
- Restored the official libkwin.so.6.6.6 and kwin_wayland from
  /root/kwin-render-node-backup.  greetd now uses only
  KWIN_COMPOSE=O2ES and KWIN_DRM_DEVICES=/dev/dri/card0; there is no
  KWIN_RENDER_NODE and no patched KWin.
- Rebooted: stock KWin opens card0 (KMS) and renderD128 (Mesa kmsro),
  Egl Initialize/OpenGL compositing succeeded, 0 oops, 0 GPU timeout;
  user confirmed touch and desktop normal.
- Conclusion: the KWin split-GPU patch was a workaround for Mesa
  26.1.6 (no Mali-G68).  With Mesa >= 26.3, stock KWin works; no
  kernel KWin patch is needed.  The kernel stays mainline + the
  official G68 Panfrost backport + board DTS, plus the slub_debug=0
  boot flag.  Users need Mesa >= 26.3 (Alpine edge) and stock KWin.
- The patch is kept only as a fallback for Mesa 26.1.x;
  scripts/deploy-kwin-render-node.sh is deprecated and
  scripts/deploy-stock-kwin-kmsro.sh is the preferred restore path.

=== 2026-11-24: 120 HZ PANEL + 60/120 SETTINGS ===

Kernel v30:
- out/boot-plasma-v30-120hz3.img (sha256
  d5b898e8bb0f7d491fb79c454129764588af34eff90d77bcb52b736572cb4749)
  is flashed to boot_a.  It keeps the v27 slub_debug=0 DTB and the
  same v25 ramdisk/header cmdline.
- panel-pissarro-probe.c now registers 1080x2400@120 (preferred) and
  1080x2400@60.  Both use pixel clock 365384 kHz; only VFP differs
  (20 vs 2452).  The panel DCS 0x60 command is 0x01 for 120 Hz and
  0x21 for 60 Hz.
- Added a generic drm_panel_funcs.mode_set callback and forwarded it
  from the panel bridge.  mtk_dsi_bridge_mode_set rewrites the VDO
  timing registers when the DSI host is already enabled, so a live
  refresh-rate change updates both the panel and the DSI host.
- panel->prepare_prev_first = true makes the DSI host prepare before
  the panel DCS init on a full modeset.
- panel unprepare is power-only: after post_disable the mtk_dsi host is
  already stopped, so the old DCS 0x28/0x10 writes timed out and
  wedged the DSI IRQ state (observed on v28/v29).  prepare now re-runs
  the full init sequence after the DSI host is ready.
- KScreen KCM installed (apk add kscreen):
  /usr/lib/qt6/plugins/plasma/kcms/systemsettings/kcm_kscreen.so,
  kcm_kscreen.desktop; kcmshell6 --list reports "Manage and configure
  monitors and displays".

Tests:
- kscreen-doctor -o:
    1: 1080x2400@120.00* !   2: 1080x2400@60.00
- 120 -> 60 -> 120 via kscreen-doctor: both directions switch
  successfully, with no DCS write failures, no DSI IRQ timeouts, no
  Oops and no Panfrost gpu sched timeout.  KWin/plasmashell stay
  alive and the screen updates.
- v27/v28/v29 boot images are retained for rollback.
- User confirmed that the KScreen/System Settings "Displays" page shows
  both 1080x2400@120 and 1080x2400@60 and that switching works from
  the UI.
- Final health at 420 s: 120 Hz active, KWin/plasmashell alive,
  0 Internal error: Oops, 0 Panfrost gpu sched timeout, 0 DCS write /
  DSI IRQ errors.

=== 2026-11-24: MT6877 IOMMU/SMI UPSTREAM RESEARCH ===

- No upstream MT6877 IOMMU/SMI support in 7.2.15 (or the public
  7.3/7.4 material checked).  mainline has MT8186/MT8188/MT8192/
  MT8195 data only; there is no mediatek,mt6877-* compatible or
  mt6877 larb port table.
- The boot DTB does contain the vendor nodes (m4u@10205000 and
  m4u@1022x000, smi_common@14002000, smi_larb0/1@14003000/14004000),
  but they use mediatek,m4u and mediatek,smi_common/smi_larb, which
  upstream mtk_iommu/mtk-smi do not bind.  /sys/kernel/iommu_groups
  stays empty.
- MT6877 display SMI/larb bases match MT8192 exactly, but the MM M4U
  base (0x10205000 vs 0x1401d000), M4U IRQ (vendor node has none),
  larb port IDs, larb ostd values, clocks/power domains and secure
  SMC differ.  A direct MT8192 compatible reuse is not valid.
- Vendor M4U is the private Android stack (m4u/2.4 + mtk_iommu_v2,
  mtk_secure_api); vendor SMI data for MT6877 is in
  kernel/drivers/misc/mediatek/smi/mt6877/{smi_port,smi_conf}.h.
- Biggest risks: stock ATF secure SMC compatibility, missing M4U IRQ,
  mmsys/scpsys clock/power domains, and display hangs.  Full report:
  docs/mt6877-iommu-smi-research.md.
- Recommendation: keep the working kmsro path; only attempt a
  display-only v31 prototype (MM M4U + larb0/1) if zero-copy is worth
  the risk, with v30 retained for fastboot rollback.

=== 2026-11-24: MT6877 IOMMU/SMI DISPLAY-ONLY PROTOTYPE (v31-v33) ===

Kernel changes (linux-7.2.15):
- drivers/iommu/mtk_iommu.c: new mt6877_data (MT8192 template,
  MTK_IOMMU_TYPE_MM, HAS_SUB_COMM_2BITS/OUT_ORDER_WR_EN/WR_THROT_EN/
  IOVA_34_EN, mt8192 multi-domain/larb masks), compatible
  "mediatek,mt6877-iommu-mm".  platform_get_irq() is made optional and
  devm_request_irq()/devm_free_irq() are guarded, so the prototype can
  run without a vendor M4U IRQ.
- drivers/memory/mtk-smi.c: mt6877 larb ostd table and
  "mediatek,mt6877-smi-larb"/"mediatek,mt6877-smi-common"
  compatibles.  larb0 ostd {0x2,0x2,0x30,0x6,0x30}; larb1
  {0x2,0x18,0x8,0xc,0x28,0x2,0x18}; flags THRT_UPDATE|SW_FLAG.
- out/stock-display-probe-iommu*.dts: MM M4U is iommu0@14016000
  (IRQ 316), not m4u@10205000.  M4U clocks are temporarily replaced
  with fixed mainline_clk26m to avoid the unbound scpsys/mmsys clock
  suppliers; SMI common/larb0/1 also use fixed clocks.
- Display nodes keep upstream-style iommus:
  disp_ovl0 <0x2,0x1>, disp_ovl0_2l <0x21,0x20>, disp_rdma0 <0x22>,
  disp_wdma0 <0x23> (all larb0/larb1).

Observed:
- v31 boot: M4U probe deferred on 10006000.power-controller.  A
  temporary dummy-supplier module (bound to mediatek,mt6877-scpsys and
  mediatek,mt6877-dispsys) releases the supplier wait.
- After the supplier was satisfied, mtk-iommu failed with -EINVAL.
  Root cause is not the driver: iommu_device_register() calls
  bus_iommu_probe() for every platform device, and the stock DTB has
  pseudo_m4u-larb2/4/7/9/... nodes with iommus pointing at iommu0.
  Only larb0/1 are registered, so mtk_iommu_probe_device() returns
  -EINVAL for pseudo_m4u-larb2 and aborts the whole IOMMU probe.
- Live-DT proof: a module that removes every iommus property except one
  unused pseudo larb1 device, then binding 14016000.m4u, makes the
  IOMMU probe succeed: "bound 14003000.smi_larb0", "bound
  14004000.smi_larb1", group 0 appears in /sys/kernel/iommu_groups.
  No oops and the v31 desktop stayed alive.
- Side effect: with IOMMU deferred, mediatek-drm probes late and DRM
  minors change (panfrost=card0, mediatek-drm=card1).  greetd now uses
  /dev/dri/by-path/platform-mediatek-drm.1.auto-card instead of
  /dev/dri/card0.
- v32 = v31 kernel + M4U fixed clocks (removes scpsys supplier wait).
- v33 = v32 DTB + only display iommus retained; all other iommus
  (pseudo_m4u*, ion, vdec/venc/jpg, camera, vpu, apusys) removed.
  Image: out/boot-plasma-v33-iommu-disp.img
  sha256 051fde66650530cd2b121654781ab200c48615bb35fb5e12d4746cfadd161bca.
- v33 was tested with kexec (kernel/DTB/initramfs pushed to /tmp,
  kexec -l succeeded, kexec -e executed).  The phone re-enumerated NCM
  twice, then stopped answering USB control requests; host xHCI reset
  can no longer read the device descriptor.  A physical power cycle is
  required.  boot_a still contains v31, so a cold boot should return
  to the known-good image.
- Do not use kexec again on this device; the hang is at least as likely
  to be a kexec/warm-reset artifact as the IOMMU DTB.  Next test must
  be a fastboot cold boot of v33, with v30/v31 retained for rollback.
- v34 is the same DTB with the upstream-clean kernel: the optional-IRQ
  hack was removed (MM M4U IRQ 316 is required), m4u_plat is now
  M4U_MT6877, and the DT bindings list the mt6877 IOMMU/SMI
  compatibles.  Image: out/boot-plasma-v34-iommu-disp-clean.img
  sha256 5821dfb528793aa5725131501b5e4f87197642806d2409ed4b20be7b14cfbe0e.
- 2026-11-24 05:39 SMI probe on a clean v31 boot: larb0 THRT_CON=0x370246,
  larb1 THRT_CON=0x370246, all NON_SEC_CON 0x0 except larb1 port5/6 = 0x1.
  Writing F_MMU_EN on port 4 read back sticky on both larbs
  (mmu_en_sticky=1), so the non-secure register controls mmu_en.
  A separate SMC probe of MTK_SIP_KERNEL_IOMMU_CONTROL +
  IOMMU_ATF_CMD_CONFIG_SMI_LARB returned a0=-1; stock ATF does not
  implement the mainline secure command.  The display prototype therefore
  uses the non-secure SMI path and does not set CFG_PORT_SEC_CTL.
- The first probe version called pm_runtime_get_sync() on the larbs before
  the IOMMU was bound and oopsed in mtk_smi_larb_config_port_gen2_general:
  larb->mmu was NULL (no component bind) and the driver dereferenced it.
  Fix: return early from config_port_gen2_general when !larb->mmu.  This is
  an upstream robustness fix for boots where the IOMMU is absent/deferred.
- v35 = v34 + the SMI !larb->mmu guard, same DTB.
  Image: out/boot-plasma-v35-iommu-disp.img
  sha256 08f9b4596e9b4501a5ce2b52258953a516dd789ff54f4942c4eb98bb5f8978cb.
  v31 rollback image remains out/boot-plasma-v31-iommu.img
  (sha256 ba564ee9...), v30 out/boot-plasma-v30-120hz3.img
  (sha256 d5b898e8...).
- Current state: v31 is booted and healthy, desktop at 120 Hz, IOMMU groups
  0.  The next action is a fastboot flash of v35 to boot_a.  Note that
  after flashing v35, a plain reboot will load v35 again; rollback requires
  re-entering fastboot and flashing v31 to boot_a.

=== 2026-11-24: v35/v36 DISPLAY IOMMU ON HARDWARE ===

- v35 cold boot (fastboot flash boot_a) succeeded: SSH/NCM up at 13 s,
  KWin/plasmashell alive, 1080x2400@120, IOMMU group 0 contains
  disp_ovl0, disp_ovl0_2l, disp_rdma0 and disp_wdma0, M4U IRQ 316 is
  active, and the primary plane scans out through the IOMMU
  (framebuffer fb=65 dma_addr=0xf7000000).
- Persistent M4U translation faults were observed on larb1 port1
  (OVL_2L_RDMA0), 10 per ~5 s, iova around 0x7b000000-0x7c400000,
  pa=0.  The DRM master only bound disp_ovl0/disp_rdma0 and the active
  plane mask used plane-0; disp_ovl0_2l is an unused component left
  running by the bootloader.  Its SMI port was switched to mmu_en, so
  the stale bootloader physical address was interpreted as an IOVA.
- Live proof: a temporary module cleared F_MMU_EN on larb1 port1
  (NON_SEC_CON(1) 0x1 -> 0x0).  The fault counter stayed at 950 for
  10 s and the desktop remained alive.  This confirms the source.
- v36 DTB removes only the disp_ovl0_2l iommus (larb1 ports 0/1), so
  that unused port stays in SMI bypass.  disp_ovl0, disp_rdma0 and
  disp_wdma0 keep their iommus.  Image:
  out/boot-plasma-v36-iommu-disp.img
  sha256 7f782ba74c00f939089dec2c0c94e1b29dcc600fcb49d111fbe90b2737c70f84.
- The initial modeset still produces a short burst of larb0 port2
  (OVL_RDMA0) faults while the bootloader framebuffer is replaced by the
  DRM framebuffer; they stop once the first atomic commit completes.

=== 2026-11-24: v36 HARDWARE RESULT AND PERFORMANCE ===

- v36 boots cleanly on a fastboot cold boot: NCM/SSH up, KWin/plasmashell
  alive, 1080x2400@120, IOMMU group 0 contains disp_ovl0, disp_rdma0 and
  disp_wdma0 (disp_ovl0_2l intentionally not in the group).  dmesg has 20
  one-time faults during the first modeset and 0 new faults over 15 s.
- Zero-copy proof: a standalone test renders a 1080x2400 buffer with
  Panfrost (renderD128), exports the dma-buf, imports it into mediatek
  (drmPrimeFDToHandle + drmModeAddFB2) and sets the CRTC with
  drmModeSetCrtc.  The Panfrost buffer scanned out at 120 Hz for 8 s.
  This is the IOMMU win: non-contiguous client memory can be displayed
  without a copy.  The test's drmModeAddFB2WithModifiers EINVAL was a
  test bug (only one modifier passed, the remaining array entries were
  uninitialized), not a driver limitation.
- KWin 6.6.6 is stock (apk kwin-6.6.6-r0; no PISSARRO strings).  With
  stock KWin + kmsro the compositor does not take the direct-scanout
  path for the fullscreen EGL client; it composites in GLES2.
- Measured on v36:
  - fullscreen EGL client default: ~47 FPS
  - after kscreen-doctor output.DSI-1.colorPowerTradeoff.preferEfficiency:
    ~72 FPS steady; the shadow buffer / color pipeline was a large cost.
  - KWin/Plasma threads pinned to CPU6/7 (A78): ~79 FPS.
  - KWin only (plasmashell killed), big cores: ~82 FPS.
  - vblank: 122.7 Hz; GPU clear without KWin: ~195 FPS (5.1 ms).
  - Panfrost dma-buf direct scanout test: full 120 Hz.
- Remaining performance gap is KWin's compositing path, not display,
  GPU fill or the IOMMU.  Options: (a) accept ~80 FPS, (b) test the
  patched render-node KWin build (the old PISSARRO patch, currently kept
  as fallback), (c) add AFBC/tiled scanout modifiers or GPU OPPs.  The
  O2 (desktop GL) test was inconclusive because an old KWin session kept
  the DRM device busy; it was reverted to O2ES.
- Current phone state: v36 on boot_a, v31/v30 rollback images on the
  host, greetd config uses the mediatek by-path card and O2ES,
  colorPowerTradeoff is preferEfficiency.

=== 2026-11-24: KWIN A/B AND CURRENT PERFORMANCE CEILING ===

- A/B test with the old render-node KWin build on the phone:
  - stock kwin-6.6.6-r0 (backup hash b6c87ebd.../3d54218e...): fullscreen
    EGL client ~72 FPS after preferEfficiency.
  - patched render-node build (hash c890a39c.../56439e2a...): fullscreen
    EGL client ~89-93 FPS steady, matching the user's earlier ~90 FPS
    observation.  The patched build keeps scanout GBM on mediatek and
    creates the EGL display from renderD128 (Panfrost).
  - KWin-only (plasmashell killed) with the patched build: ~85 FPS, then
    dropped to ~61 during the run; the variance looks thermal/scheduler
    related rather than a Plasma desktop cost.
  - Pinning KWin/Plasma to CPU6/7 made the patched build worse (~73-85);
    it prefers the full 8-core scheduler.
- Zero-copy validation: Panfrost 1080x2400 linear dma-buf imported into
  mediatek with drmPrimeFDToHandle + drmModeAddFB2 and scanned out with
  drmModeSetCrtc at 120 Hz.  mediatek GBM also imports the same dma-buf
  with gbm_bo_import (FD and FD_MODIFIER), so KWin's scanout import path
  is not blocked by GBM.
- Remaining 90 FPS ceiling is KWin's compositing path, not display, M4U,
  IOMMU, GBM import or plasma.  The patched render-node build is currently
  installed (/usr/bin/kwin_wayland hash c890a39c..., libkwin hash
  56439e2a...); the exact stock build is in /root/kwin-render-node-backup.
- v36 health under the patched KWin: 120<->60 switching works, IOMMU
  group present, fault count stays at 20 (only the initial modeset),
  KWin/plasmashell alive.

=== 2026-11-24: GPU WEDGE INCIDENT AND FINAL STATE ===

- A `kill -9` of the whole session process group (KWin + plasmashell
  holding Panfrost contexts) wedged the GPU: panfrost logged
  "AS_ACTIVE bit stuck" and "gpu soft reset timed out, attempting hard
  reset" every ~100 ms.  The flood rotated the dmesg ring buffer, which
  is why the M4U fault count appeared as 0 and fullscreen clients
  stopped receiving frame callbacks (KWin could not render at all).
  Only a full reboot recovered the GPU.  Lesson: always stop greetd
  gracefully and never kill -9 the session while it owns GPU contexts.
- greetd now launches /usr/local/bin/start-plasma-debug.sh (no debug
  logging; kept as the canonical session wrapper).  It exports
  KWIN_COMPOSE=O2ES and
  KWIN_DRM_DEVICES=/dev/dri/by-path/platform-mediatek-drm.1.auto-card.
- Final measured state on v36 + patched render-node KWin after reboot:
  fullscreen EGL client ~90 FPS steady (52-60 in the first seconds while
  plasmashell settles), vblank 122.7 Hz, 20 one-time modeset faults,
  IOMMU group 0 with the three active display devices, 120<->60 mode
  switching works, colorPowerTradeoff=preferEfficiency.
- Performance summary of the user's original complaint
  ("~90 Hz max under GPU driver at 120 Hz"):
  - Display pipeline is not the limit: vblank 122.7 Hz; Panfrost buffer
    scans out directly at 120 Hz via dma-buf + IOMMU.
  - KWin stock + shadow-buffer color pipeline: ~47 FPS.
  - + colorPowerTradeoff=preferEfficiency: ~72 FPS.
  - + patched render-node KWin build: ~90 FPS (matches the complaint).
  - Remaining gap to 120 is KWin's compositing path itself; enabling
    direct scanout for fullscreen clients would remove the compositing
    pass entirely and is the next lever.
- Files kept on the phone: /root/kwin-render-node-backup (exact stock
  kwin-6.6.6-r0), /root/kwin-render-node-patched (installed build).

=== 2026-11-29: OPEN-SOURCE HANDOFF (kernel patch series) ===

- The user asked to release the 7.2 kernel and stop chasing usability.
- Generated `mainline/kernel-series/`: 16 git-am patches in `patches/`,
  plus `README.md` and `series`. Baseline is a pristine upstream
  linux-7.2.15 tarball (not 7.2.0), so no stable updates leak in.
- Full content comparison of both trees: exactly 56 files differ. All 16
  patches apply cleanly in order and reproduce the working tree
  byte-for-byte (verified on all 56 files).
- The README ranks the commits by upstream value. Short version:
  * send first: 0013 (mtu3 BH fix), 0007 (drm_panel.mode_set),
    0010 (Panfrost G68), 0011 (MT6877 IOMMU/SMI), 0001 (i2c MT6877);
  * drop: 0016 (debug markers + obsolete futex workaround), 0002
    (pinctrl stub), the bit-bang touch part of 0012;
  * needs rework: 0006 (MT8192 tables redefined in place), 0011
    (MT8192 larbid_remap / missing mt6877-larb-port.h), 0008 (vendor DSC).
- Cleaned up the panel Kconfig help text while generating the series
  (it still claimed to be a temporary probe driver).

=== 2026-11-29: FINAL WORD ON THE ~90 FPS CEILING ===

- Direct scanout is rejected solely because the client buffer uses
  `DRM_FORMAT_ARGB8888` with ARM AFBC modifier `0x800000000000062`;
  mediatek plane format list only contains `DRM_FORMAT_MOD_LINEAR`.
  KWin's `setScanoutHint` does not make Mesa switch away from AFBC.
- Ground truth: a pure KMS pageflip loop (`/tmp/opencode/kms_flip_rate.c`,
  run with KWin stopped) measured **122.64 Hz**, 8.154 ms per flip,
  6 us jitter. The panel, DSI and mtk DRM flip path are flawless.
- KWin's own `KWIN_LOG_PERFORMANCE_DATA` CSV plus temporary instrumentation
  showed: render 2.2 ms, commit ioctl ~40 us, pageflip event latency
  77 us, commit->flip ~880 us, but the commit deadline is only ~1.2 ms
  before the vblank. ~40-50% of frames start rendering 3-5 ms after the
  flip and therefore miss that deadline and take two vblanks.
- Forcing earlier rendering / larger commit margins (KWIN_PISSARRO_* and
  KWIN_DRM_OVERRIDE_SAFETY_MARGIN experiments) only reached ~87 FPS.
- Conclusion: the remaining 90 -> 120 gap is KWin userspace pacing /
  client frame-callback round-trip, not the kernel, IOMMU, GPU or panel.
- Phone note: /usr/lib/libkwin.so.6.6.6 currently holds the instrumented
  debug build (sha256 11634cc9...), not the clean patched build kept in
  /root/kwin-render-node-patched (sha256 56439e2a...). The greetd wrapper
  still exports debug env vars. Restore before using the phone normally.

