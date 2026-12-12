# rk3588-debian12-porting-notes
# RK3588 Debian 12 跨板级移植指南 (野火 SDK -> 正点原子)

本项目记录了将 **野火 (LubanCat) RK3588 Debian 12 SDK** 完整移植到 **正点原子 (ATK-DLRK3588)** 开发板的全过程。

由于两块板卡在 DDR 内存、U-Boot 启动配置、电源树、外设引脚（如屏幕、网卡）上存在巨大差异，整个过程涉及了底层的深度排雷。

## 移植成果
- **DDR 初始化**：已替换为正点原子原厂参数，稳定运行在 1560MHz。
- **U-Boot**：成功适配正点原子设备树，解决新版源码的 SPL 重定位溢出问题。
- **Linux Kernel (6.1)**：成功融合正点原子外设 DTS（支持双 MIPI 屏、双 HDMI、Motorcomm 网卡）。
- **Rootfs**：完美运行野火 Debian 12 (GNOME) 桌面系统。

---

## 仓库结构

- `docs/`：完整的移植思路、命令记录与踩坑笔记。
- `patches/`：按阶段导出的 Git Patch，可直接应用到野火原版 SDK 复现。
  - `01-rkbin-ddr-init.patch` (阶段 1：替换 DDR)
  - `02-uboot-porting.patch` (阶段 2：U-Boot 移植)
  - `03-kernel-dts-porting.patch` (阶段 4：内核 DTS 与网卡驱动)
  - `04-boardconfig-porting.patch` (阶段 3：BoardConfig 编译配置)

---

##  核心踩坑记录

1. **U-Boot SPL 编译溢出**：新版野火 U-Boot 的 `.rela.dyn` 段超出 SRAM 容量。通过修改 `u-boot-spl.lds` 对齐重定位段强行解决。
2. **交叉编译器报错 `x18`**：因系统默认调用 x86 GCC 导致。需手动在环境变量中指定 SDK 自带的 `aarch64` 交叉工具链。
3. **`build.sh` 报错找不到 `defconfig`**：野火构建脚本会自动给 U-Boot 配置加 `_defconfig` 后缀。需在 BoardConfig 中写纯名字 `alientek_rk3588`。
4. **内核网卡驱动缺失**：需手动将正点原子的 `motorcomm` 千兆网卡驱动源码合入内核树。

---

##  如何复现

1. **准备**：下载野火 RK3588 SDK 和正点原子 SDK。
2. **打补丁**：将 `patches/` 目录下的 4 个 patch 依次打入野火 SDK 的对应目录。
3. **配置**：运行 `./build.sh lunch`，选择新建的 `atk_rk3588_debian_defconfig`。
4. **编译**：运行 `./build.sh` 一键编译。
5. **烧录**：使用 RKDevTool 烧录 `rockdev/` 目录下的 `MiniLoaderAll.bin`、`parameter.txt`、`uboot.img`、`boot.img`、`rootfs.img`。

