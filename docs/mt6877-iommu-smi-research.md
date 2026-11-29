# MT6877 IOMMU / SMI 上游支持研究

日期：2026-11-24
对象：Xiaomi Redmi Note 11 Pro/Pro+（pissarro，MT6877）
内核：mainline 7.2.15-pissarro + 板级 bring-up

## 1. 结论摘要

- **上游没有 MT6877 的 IOMMU/SMI 支持。** mainline 7.2.15 的
  `mtk_iommu`/`mtk-smi` 有 MT8186/MT8188/MT8192/MT8195 等数据，没有
  `mediatek,mt6877-*` compatible、DTS 节点或 larb port 表。当前上游
  7.3/7.4 的公开资料也没有看到 MT6877 的 IOMMU/SMI 补丁。
- vendor 使用的是 **Android 私有 M4U 栈**（`mediatek,m4u`，
  `drivers/misc/mediatek/m4u/2.4` 和 `drivers/iommu/mtk_iommu_v2.c`），
  不是 upstream `mtk_iommu` 绑定。vendor SMI 使用旧的
  `mediatek,smi_common`/`mediatek,smi_larb` 绑定，也不是 upstream
  `mtk-smi` 绑定。
- 手机当前 boot DTB（`out/stock-display-probe.dtb`）**确实包含** vendor
  M4U/SMI 节点，但 upstream 驱动不会 bind（compatible 不匹配），所以
  `/sys/kernel/iommu_groups` 为空、`mtk-iommu`/`mtk-smi-*` 只加载驱动
  没有设备。display-probe DTBO 还主动删除了显示组件的
  `iommus`/`mediatek,larb`/`mediatek,smi-id`。
- MT6877 的 **display SMI/LARB 基址与 MT8192 完全一致**
  (`smi@14002000`, `larb0@14003000`, `larb1@14004000`)，显示控制器也是
  MT8192 风格，因此硬件代际接近；但 **M4U 基址/IRQ、larb port map、
  clocks/power、secure SMC** 都不同，不能直接套 MT8192 数据。
- 可行性判断：**display-only 原型中等偏低可行性**，需要新 IOMMU/SMI
  data + DTS + larb port 表，并验证 stock ATF 的 secure SMC 与 M4U IRQ。
  完整 IOMMU（camera/vcodec/APU）是更大的 SoC enablement，不建议现在做。
- 当前 **Mesa kmsro + card0 分配 linear 缓冲** 的路径已经能正常显示；
  IOMMU 主要价值是 **zero-copy 导入 Panfrost/client dma-buf**、去掉
  linear 限制、改善性能，不是功能前提。

## 2. 当前状态（实测）

- `/proc/cmdline`：`slub_debug=0`（v30）。
- `iommu_groups` 数量：0。
- `/sys/bus/platform/drivers/mtk-iommu`、`mtk-smi-common`、
  `mtk-smi-larb` 驱动存在，但没有匹配设备。
- 启动 DTB 里有：
  - `m4u@10205000`（`mediatek,m4u`，仅 reg）
  - `m4u@10220000` / `10221000` / `10222000` / `10223000` / `10224000`
  - `smi_common@14002000`（`mediatek,smi_common`）
  - `smi_larb0@14003000`、`smi_larb1@14004000`
    （`mediatek,smi_larb0`/`mediatek,smi_larb`）
  - 还有 img/ipe/cam 等 sub-common/larb
- 参考：`out/stock-display-probe.dts` 约 2644（m4u）、3731（smi）、
  3797/3808（larb0/1）。

## 3. Vendor MT6877 拓扑

### 3.1 M4U

| 节点 | 地址 | compatible | 备注 |
|---|---|---|---|
| m4u | 0x10205000 | `mediatek,m4u` | 主 M4U，vendor 2.4 驱动 |
| m4u | 0x10220000 | `mediatek,m4u` | 同 compatible，另一实例/ bank |
| m4u | 0x10221000 | `mediatek,m4u` | 同上 |
| m4u | 0x10222000 | `mediatek,m4u` | 同上 |
| m4u | 0x10223000 | `mediatek,m4u` | 同上 |
| m4u | 0x10224000 | `mediatek,m4u` | 同上 |

Vendor 驱动：
- `kernel/drivers/misc/mediatek/m4u/2.4/m4u.c`
  - `.of_match_table`：`mediatek,m4u`、`mediatek,perisys_iommu`
  - `irq_of_parse_and_map(node, 0)` 取 IRQ
  - 多个 `pdev->id` 对应多个 M4U 实例
- `kernel/drivers/iommu/mtk_iommu_v2.c`
  - 包含 `mtk_secure_api.h` / `mtk_iommu_ext.h`，使用 vendor TEE/secure API
- **注意**：`m4u@10205000` 节点本身没有 `interrupts` 属性。upstream
  `mtk_iommu` 每个 bank 必须 `platform_get_irq()`，失败会直接 probe
  fail（`drivers/iommu/mtk_iommu.c:1377`），这是原型的第一个硬缺口。

### 3.2 SMI / LARB

| 节点 | 地址 | larb/smi id | clocks |
|---|---|---|---|
| smi_common | 0x14002000 | smi-id 21, smi-cnt 29 | scp-disp, mm-comm, mm-gals, mm-infra, mm-iommu |
| smi_larb0 | 0x14003000 | larb-id 0, smi-id 0 | scp-disp |
| smi_larb1 | 0x14004000 | larb-id 1, smi-id 1 | scp-disp |
| disp sub-common u0 | 0x1401b000 | smi-id 22 | scp-disp |
| disp sub-common u1 | 0x1401c000 | smi-id 23 | scp-disp |
| ... | ... | ... | img/ipe/cam larb 省略 |

Vendor SMI 数据（可直接用于构造 mainline data）：
- `kernel/drivers/misc/mediatek/smi/mt6877/smi_port.h`
  - `SMI_LARB_NUM=21`, `SMI_COMM_NUM=8`
  - larb0 5 ports, larb1 7 ports
- `kernel/drivers/misc/mediatek/smi/mt6877/smi_conf.h`
  - larb0 ostd：`{0x2,0x2,0x30,0x6,0x30}`
  - larb1 ostd：`{0x2,0x18,0x8,0xc,0x28,0x2,0x18}`
  - larb0/larb1 的 `SMI_LARB_CMD_THRT_CON`/`SW_FLAG` 配置
- `kernel/include/dt-bindings/memory/mt6877-larb-port.h`
  - display port IDs（见 3.3）

### 3.3 Display LARB port IDs（MT6877）

larb0：
```
POSTMASK0        (0,0)
OVL_RDMA0_HDR    (0,1)
OVL_RDMA0        (0,2)
DISP_UFBC_WDMA0  (0,3)
DISP_FAKE0       (0,4)
```
larb1：
```
OVL_2L_RDMA0_HDR (1,0)
OVL_2L_RDMA0     (1,1)
DISP_RDMA0       (1,2)
DISP_WDMA0       (1,3)
DISP_FAKE1       (1,4)
OVL_2L_RDMA1_HDR (1,5)
OVL_2L_RDMA1     (1,6)
```
这些与 MT8192 的 larb port 编号**不同**（MT8192 larb0 是
POSTMASK0/HDR/OVL/DISP_RDMA0/WDMA0/FAKE0，larb1 还包含
MDP_RDMA4/RDMA4/UFBC 等），因此显示节点的 `iommus` 必须使用
MT6877 的 port ID，不能直接搬 `mt8192` 的 `iommus`。

## 4. 与 mainline MT8192/MT8193 对比

| 项 | mainline MT8192 | vendor MT6877 | 结论 |
|---|---|---|---|
| MM M4U base | 0x1401d000 | 0x10205000 | 不同 |
| M4U IRQ | GIC SPI 277 | DT 未声明；vendor 驱动可选 | 需补/改为可选 |
| M4U clock | `mmsys CLK_MM_SMI_IOMMU` | vendor `mm-iommu` gate | 需 clock/PM 支持 |
| SMI common base | 0x14002000 | 0x14002000 | 相同 |
| larb0/1 base | 0x14003000/4000 | 0x14003000/4000 | 相同 |
| larb0/1 port map | 6/8 ports，ID 不同 | 5/7 ports，ID 不同 | 需 MT6877 表 |
| SMI clocks | apb/smi/gals0/gals1 | scp-disp/mm-comm/mm-gals/mm-infra/mm-iommu | 名称/数量不同 |
| secure SMC | `MTK_SIP_KERNEL_IOMMU_CONTROL` | vendor `mtk_secure_api` | 需验证 stock ATF |
| 显示控制器 | MT8192 bindings | 我们用 MT8192 bindings，基本可用 | 显示侧接近 |

Mainline 参考：
- `drivers/iommu/mtk_iommu.c`
  - `mt8192_data` / `mt6893_data` / `mt8195_data_*`
  - `mtk_iommu_probe` 要求 IRQ
  - `arm_smccc_smc(MTK_SIP_KERNEL_IOMMU_CONTROL, ...)`
- `drivers/memory/mtk-smi.c`
  - `mtk_smi_larb_mt8192_ostd` / `mtk_smi_larb_mt6893_ostd`
  - `MTK_SMI_FLAG_CFG_PORT_SEC_CTL` + SMC（MT8188 等）
- `arch/arm64/boot/dts/mediatek/mt8192.dtsi`
  - `smi@14002000`, `larb0@14003000`, `larb1@14004000`
  - `iommu0: m4u@1401d000`，IRQ 277，`mediatek,larbs`
  - display OVL/RDMA 的 `iommus`/`mediatek,larb` 是模板

## 5. 主要缺口

1. **M4U IRQ**：upstream probe 必须拿到 IRQ；MT6877 vendor DT 没有。
   需要从 vendor M4U 驱动/Android DTBO/ATF 找正确 SPI，或让
   `mtk_iommu` 在原型阶段允许“无 IRQ”（只做地址翻译，不处理 fault）。
2. **M4U 实例/银行拓扑**：`m4u@10205000` 与 `1022x000` 是不同
   M4U 实例还是 bank，需要 vendor 驱动/寄存器确认；display larb 连接
   哪一个 M4U 必须确定。
3. **IOMMU data/larb remap**：MT6877 的 `larbid_remap`/port ranges
   与 MT8192/MT6893 不同，需要新的 `mt6877_data`。
4. **SMI data/ostd**：mainline `mtk-smi` 需要新的 `mt6877` larb/com
   data；vendor `smi_port.h`/`smi_conf.h` 已给出 larb0/1 的 ostd 和
   port 数，可直接移植。
5. **DTS**：需要把 vendor M4U/SMI 节点改成 upstream compatible，
   补 `#iommu-cells`、`mediatek,larbs`、`mediatek,smi`，并把 display
   节点的 `iommus`/`mediatek,larb` 加回来（当前 DTBO 脚本主动删了）。
6. **clocks/power domains**：vendor 使用 `scpsys`/`mmsys_config_clk`
   的 `SCP_SYS_DISP`、`mm-comm`、`mm-gals`、`mm-infra`、`mm-iommu`；
   mainline MT6877 的 mmsys/scpsys 驱动尚不完整。原型可以靠
   `clk_ignore_unused`/`pd_ignore_unused` 和 bootloader 已开的时钟，
   但 upstream 需要补齐。
7. **secure world/ATF**：mainline `mtk_iommu` 用
   `MTK_SIP_KERNEL_IOMMU_CONTROL` SMC；vendor M4U 用
   `mtk_secure_api`。stock ATF 是否实现 mainline 期望的 SMC/参数是
   最大不确定性；如果 ATF 只支持 vendor 私有 SMC，需要适配或放弃。
8. **显示风险**：当前 kmsro 路径依赖 card0 分配 linear 缓冲；加 IOMMU
   后要验证 mediatek-drm 的 PRIME import、AFBC/linear、dumb 回退和
   atomic commit；错误配置可能挂死显示，需要 v30/v31 双镜像回退。

## 6. 建议的 display-only 原型

目标：只让 mediatek-drm + OVL/RDMA/DSC 走 MM M4U + larb0/1，
验证 Panfrost dma-buf 能否被 `drmPrimeFDToHandle(card0, fd)` 成功导入。

### 6.1 DTS/DTBO

在 `out/stock-display-probe.dts`（或新的 overlay）上：

- `m4u@10205000`：
  - compatible 改为 `mediatek,mt6877-iommu-mm`（新）或先用
    `mediatek,mt8192-m4u` 做 probe 试验；
  - `reg` 保持 0x10205000/0x1000；
  - `#iommu-cells = <1>`；
  - `mediatek,larbs = <&smi_larb0>, <&smi_larb1>;`
  - 补 `interrupts`（先尝试 vendor/MT8192 候选，或暂时改驱动为可选）；
  - clocks/power-domains：先用 vendor `mm-iommu`/`SCP_SYS_DISP`，或
    fixed-clock/`pd_ignore_unused`。
- `smi_common@14002000`：
  - compatible `mediatek,mt6877-smi-common`（或先 mt8192）；
  - `mediatek,smi` 不需要（common 是被 larb 引用）；
  - clocks 映射到 mainline 需要的 `apb`/`smi`/`gals0`/`gals1`，必要时
    加 `mm-iommu` 额外 clock（驱动当前只认 4 个，可能需要扩展）。
- `smi_larb0/1`：
  - compatible `mediatek,mt6877-smi-larb`（或 mt8192）；
  - `mediatek,smi = <&smi_common>;`
  - 保留 `mediatek,larb-id`、clocks/power；
  - 删除 vendor 的 `mediatek,smi-id`（upstream 不认）。
- display 节点：
  - OVL0/OVL_2L0/RDMA0/DSC 等加：
    ```
    iommus = <&m4u0 M4U_PORT_L0_OVL_RDMA0>,
             <&m4u0 M4U_PORT_L0_OVL_RDMA0_HDR>;
    mediatek,larb = <&smi_larb0>;
    ```
    端口 ID 使用 MT6877 头文件；具体哪些组件需要 larb0/1 以 vendor
    `mt6877.dts` 的 `iommus`/`mediatek,larb` 为准。
- 若使用 DT overlay：需要确认内核 `CONFIG_OF_OVERLAY` 和
  `/sys/kernel/config/device-tree/overlays`；否则直接做 v31 boot image。

### 6.2 驱动 data

- `mtk_iommu.c`：新增 `mt6877_data`（以 `mt8192_data` 为模板），
  填入 MT6877 的 `larbid_remap`、`iova_region_larb_msk`、`banks_num`、
  flags、`M4U_MT8192`/`M4U_MT8195` 选择；加
  `mediatek,mt6877-iommu-mm` compatible。
- `mtk-smi.c`：新增 `mt6877` larb/com data；ostd 用 vendor 的
  larb0/1 值；加 `mediatek,mt6877-smi-common/larb` compatible。
- 原型阶段若 IRQ 缺失：给 `mtk_iommu` 加一个 **可选 IRQ** 分支
  （`bank->irq < 0` 时跳过 fault IRQ），仅用于验证地址翻译；正式
  上游必须补正确 IRQ。
- secure SMC：先保留 mainline `MTK_SIP_KERNEL_IOMMU_CONTROL` 路径；
  若 probe/attach 失败，再对比 vendor `mtk_secure_api` 的 SIP ID/参数。

### 6.3 测试

1. 生成 v31 boot image（保留 v30 回退），刷 `boot_a`。
2. 启动后检查：
   - `/sys/kernel/iommu_groups` 非空；
   - `dmesg` 有 mtk-iommu/mtk-smi probe；
   - display 正常、触摸正常、120Hz 可选；
3. 运行 `drm_import_test`/`render_import_test` 变体：
   - Panfrost GBM/EGL buffer 导出 dma-buf；
   - `drmPrimeFDToHandle(card0, fd)` 是否成功（之前 EINVAL）；
   - AddFB2/AddFB2WithModifiers + 扫描输出；
4. 若成功，再评估 KWin 是否能直接用 Panfrost 分配的 buffer 扫描输出，
   以及性能/功耗；
5. 任何挂死/黑屏：fastboot 回刷 v30，记录 dmesg。

## 7. 上游化路径与工作量

建议拆成：

1. `dt-bindings: mediatek: add MT6877 IOMMU/SMI/larb port bindings`
2. `iommu/mediatek: add MT6877 MM IOMMU support`（data + IRQ/secure）
3. `memory: mtk-smi: add MT6877 SMI/LARB support`（ostd/port data）
4. `arm64: dts: mediatek: add MT6877 IOMMU/SMI nodes`
5. `arm64: dts: mediatek: add MT6877 display iommus/larb links`
6. clock/power domain enablement（mmsys/scpsys）如果原型依赖
   `clk_ignore_unused`，正式上游必须补驱动/DTS。

工作量估计：
- display-only 原型：1–3 天（如果 M4U 是 MT8192 类似物、ATF 支持）。
- 可接受的 upstream display 支持：2–6 周（含硬件测试、review）。
- 完整 multimedia IOMMU（camera/vcodec/APU）：数月，不建议现在。

## 8. 风险

- **ATF 私有 SMC**：最大风险；如果 stock ATF 只支持 vendor 的
  `mtk_secure_api`，mainline `mtk_iommu` 可能无法启用 secure IOMMU。
- **M4U 拓扑/IRQ**：错误 IRQ 或 bank 配置可能 fault/挂死。
- **clocks/power**：依赖 bootloader 状态不是 upstream 方案；断电/
   suspend 后可能失效。
- **显示回归**：IOMMU 错误会让当前正常的 120Hz 显示黑屏；必须保留
  v30 镜像和 fastboot 回退。
- **收益有限**：当前 kmsro 已能工作；IOMMU 主要是性能/zero-copy
  优化，不是必须。

## 9. 参考

- `linux-7.2.15/drivers/iommu/mtk_iommu.c`
  - mt8192/mt6893/mt8195 plat data, `MTK_SIP_KERNEL_IOMMU_CONTROL`
- `linux-7.2.15/drivers/memory/mtk-smi.c`
  - `mtk_smi_larb_mt8192_ostd`, `MTK_SMI_FLAG_CFG_PORT_SEC_CTL`
- `linux-7.2.15/arch/arm64/boot/dts/mediatek/mt8192.dtsi`
  - `smi@14002000`, `larb0/1`, `m4u@1401d000`, display `iommus`
- `kernel/drivers/misc/mediatek/m4u/2.4/m4u.c`
- `kernel/drivers/iommu/mtk_iommu_v2.c`
- `kernel/drivers/misc/mediatek/smi/mt6877/smi_port.h` / `smi_conf.h`
- `kernel/include/dt-bindings/memory/mt6877-larb-port.h`
- `out/stock-display-probe.dts` m4u/smi/larb 节点
- `mainline/STATUS.md` v30 120Hz 结果

## 10. 推荐

- **不要直接改当前 v30 内核**；先做离线寄存器/data 对比。
- 若继续，先做 **display-only、无 secure SMC 依赖** 的 v31 原型：
  - 用 MT8192 data 做最小 probe；
  - 确认 M4U IRQ/寄存器/ATF 行为；
  - 再决定是否投入正式 data/DTS。
- 如果 ATF/secure 或 M4U 拓扑无法确认，保留 kmsro；IOMMU 不是当前
  120Hz/触摸/GPU 功能的必要条件。
