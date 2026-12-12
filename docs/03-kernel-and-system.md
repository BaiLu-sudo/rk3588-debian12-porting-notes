# 阶段 3-5：内核 DTS 移植与系统全编译

## 目标
让野火的 Debian 12 系统在正点原子的板子上运行，并解决编译过程中的各类兼容性报错。

## 核心操作
1. **BoardConfig 配置**：在 `device/rockchip/rk3588/` 下新建 `atk_rk3588_debian_defconfig`，指定 U-Boot 配置为 `alientek_rk3588`，内核 DTS 为 `rk3588-alientek-2mipi1080x1920-2hdmi`，并沿用野火的 rootfs 和 parameter。
2. **内核 DTS 搬运**：将正点原子内核的 6 个专属 dts/dtsi 文件（包含各种屏幕和摄像头配置）拷贝到野火内核的 `arch/arm64/boot/dts/rockchip/`。
3. **内核 Makefile 修改**：在 `kernel-6.1/arch/arm64/boot/dts/rockchip/Makefile` 中添加正点原子的 dtb 列表。
4. **整机编译**：运行 `./build.sh`，一键完成 U-Boot、Kernel、Debian rootfs 的编译与打包。

##  踩坑与解决记录
- **U-Boot 在 build.sh 中报错**：`defconfig` 被重置导致 `SPL_RELOC_TEXT_BASE` 为空。解决：直接把 `CONFIG_SPL_RELOC_TEXT_BASE=0x40000000` 写死在 defconfig 源文件末尾。
- **全盘编译后烧录**：使用 RKDevTool，同时勾选 Loader、parameter、uboot、boot、rootfs 全套固件，勾选“强制按地址写”，成功点亮系统！

## 验证结果
- 串口日志成功打印 Linux 内核启动信息。
- **Debian 12 系统在正点原子板子上完美运行！**
- 移植工程圆满收官。
