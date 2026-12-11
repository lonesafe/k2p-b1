# 斐讯 K2P B1 OpenWrt

**🌍 全球首发：K2P B1 博通版 OpenWrt 双频固件**

本项目为**博通方案的斐讯 K2P B1**移植 OpenWrt，基于 OpenWrt 25.12 和 Linux 6.12.121，集成 LuCI 网页管理、双频无线兼容层和 K2P B1 专用设备树。

> 仅适用于 Broadcom BCM47189 平台的 K2P B1，不适用于联发科方案的 K2P A1/A2。刷机前请核对机身硬件版本。

## 系统截图

![K2P B1 的 OpenWrt LuCI 状态页面](docs/images/k2p-b1-luci-overview.png)

## 硬件简介

| 项目 | 配置 |
| --- | --- |
| 处理器 | Broadcom BCM47189B0，单核 ARM Cortex-A7，900 MHz |
| 内存 | 128 MiB，设备树声明范围 `0x00000000–0x07ffffff` |
| 闪存 | 16 MiB SPI NOR |
| 2.4 GHz | PCIe 无线芯片，官改日志报告 BCM43227 / 设备 ID `0x43a9` |
| 5 GHz | BCM47189 内置 BCM43c8 无线核心 |
| 交换机 | Broadcom BCM53125 系列 |

## 固件与测试状态

持久化固件已完成刷机、启动及 2.4 GHz、5 GHz Wi-Fi 测试，双频均可使用。固件编译和 TRX 格式校验通过；各物理网口逐口测试、WAN/LAN 隔离、恢复流程、吞吐量和长期稳定性尚未单独记录。

固件默认关闭无线，启用前请设置符合当地法规的无线地区和 WPA2 密码。刷机前请备份完整闪存及设备专属数据，确认具备可靠的恢复方式；不要使用其他设备的无线校准数据。

前往 [Releases 下载固件](https://github.com/lonesafe/k2p-b1/releases)：

- `*-squashfs.trx`：持久化固件镜像。
- `*.manifest`：镜像的软件包清单。
- `*.sha256`：固件校验值。

## 网口与分区

依据官改 NVRAM 和交换机配置，交换机端口 0–3 属于 LAN，端口 4 属于 WAN；LAN 使用 CPU 端口 8，WAN 使用 CPU 端口 5。项目中的设备树和专用 DSA 补丁按此配置，机身 LAN 插孔与端口编号的对应关系、双 CPU 转发及隔离仍需进一步验证。

固件分区大小限制为 14.5 MiB。K2P 专用分区解析器根据官改分区大小和内核布局推导偏移，并将启动器、设备信息和 NVRAM 等区域标记为只读。该保护在 OpenWrt 启动后生效，不能保证官改或 CFE 的写入行为。

内存、闪存分区表及设备树细节请参阅 [中文 Release 说明](https://github.com/lonesafe/k2p-b1/releases/tag/v0.1.0)和 [移植记录](K2P-B1-EXPERIMENT.md)。

## 自行编译

推荐使用 Linux 构建环境。本项目的无线兼容模块需要 TP-Link Archer C1200 v2 SDK 中的专有对象和用户态程序；这些文件未包含在 Git 源码树中，需自行从 [TP-Link 官方 SDK](https://static.tp-link.com/resources/gpl/Archer_C1200v2_GPL.tar.gz) 获取，并按移植记录校验哈希。

解压 SDK 后，将 `K2P_WL_SDK` 指向 SDK 的 `main` 目录，将 `K2P_WL_ROOTFS` 指向 SDK 中的 `rootfs` 目录，然后运行：

```sh
export K2P_WL_SDK=/你的路径/c1200v2_us/boards/model_brcm_bcm470x/sdk/linux-2.6.36-router-9.10.178.50/main
export K2P_WL_ROOTFS=/你的路径/c1200v2_us/boards/model_brcm_bcm470x/image/c1200v2_us/rootfs
./scripts/feeds update -a
./scripts/feeds install -a
cp k2p-b1.seed .config
make defconfig
make -j$(nproc)
```

固件输出位于 `bin/targets/bcm53xx/generic/`。完整依赖、SDK 哈希和已知限制见 [K2P-B1-EXPERIMENT.md](K2P-B1-EXPERIMENT.md)。

## 致谢与许可

本项目基于 [OpenWrt](https://github.com/openwrt/openwrt)，无线 ABI 兼容层、用户态调度和 `iwinfo` 补丁参考 [Archer C1200 v2 OpenWrt 项目](https://github.com/Vygis1/archer-c1200-v2-openwrt)。OpenWrt 及兼容层源码按各自的 GPL-2.0 许可发布；固件还包含 Broadcom/TP-Link 专有组件，许可情况见各组件来源。
