# 阶段 1：更换 DDR 初始化固件

## 操作记录
- 原野火固件：Path1=bin/rk35/rk3588_ddr_lp4_1848MHz_lp5_2400MHz_v1.18.bin
- 替换为正点原子固件：rk3588_ddr_lp4_2112MHz_lp5_2400MHz_v1.21.bin
rk3588_spl_v1.14.bin
- 修改了 野火 `rkbin/RKBOOT/RK3588MINIALL.ini` 。
1. [CODE471_OPTION] 下的 Path1：
改为：Path1=bin/rk35/rk3588_ddr_lp4_2112MHz_lp5_2400MHz_v1.21.bin
2. [LOADER_OPTION] 下的 FlashData：
改为：FlashData=bin/rk35/rk3588_ddr_lp4_2112MHz_lp5_2400MHz_v1.21.bin
3. [LOADER_OPTION] 下的 FlashBoot：
改为：FlashBoot=bin/rk35/rk3588_spl_v1.14.bin
4. [OUTPUT] 下的 ：
改为：PATH=rk3588_spl_loader_v1.21.114.bin

- 编译并生成新的 Loader

## 验证结果
- 烧录 MiniLoaderAll.bin 成功。
- 串口日志输出：DDR Version ... training done。
- **结论：DDR 初始化打通。**
