# 阶段 2：U-Boot 移植记录

## 目标
将正点原子 (ATK) 的 U-Boot 移植到野火 (LubanCat) 的 SDK 中，使其能在 ATK 板子上正常启动并引导内核。

## 核心操作
1. 拷贝正点原子的配置文件 `alientek_rk3588_defconfig` 到野火的 `u-boot/configs/` 目录。
2. 拷贝正点原子的板级设备树 `rk3588-alientek.dts` 到野火的 `u-boot/arch/arm/dts/` 目录。
3. 修改野火的 `u-boot/arch/arm/dts/Makefile`，将 `rk3588-alientek.dtb` 加入编译列表。

## 踩坑与解决记录
移植过程中遇到了两个棘手的编译问题：
1. **`x18` 寄存器报错**：
   - 原因：编译系统使用了 x86 架构的本地 GCC 编译器。
   - 解决：手动指定 SDK 自带的交叉编译器路径 `export CROSS_COMPILE=.../aarch64-none-linux-gnu-`。
2. **`u-boot-spl` 的 `.rela.dyn` 段溢出**：
   - 原因：正点原子的旧版配置与野火的新版 U-Boot 源码在 SPL 重定位功能上不兼容，导致超内存。
   - 解决：修改 `arch/arm/cpu/armv8/u-boot-spl.lds`，直接将 `.rela.dyn` 段的起始和结束地址对齐，强制消除它的空间占用。

## 验证结果
- 编译成功生成 `uboot.img`。
- 成功烧录进正点原子板子，串口打印 `Model: ATK-DLRK3588 Board`。
- 成功引导并进入了原正点原子系统（Linux），证明 U-Boot 运行正常，阶段 2 圆满成功。
