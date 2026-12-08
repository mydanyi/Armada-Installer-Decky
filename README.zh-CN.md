# Armada Installer Decky

[English](README.md) | **简体中文**

这是 [ArmadaOS Installer](https://github.com/mydanyi/ArmadaOS-Installer/blob/main/README.zh-CN.md) 的 Decky 插件。在支持的 ARM64 安卓掌机上，从 Armada OS 安装 SD 卡启动后，打开 Decky 面板里的 **Armada Installer**，就能把系统装到内部存储，或把 TF 卡接入 Steam 游戏库。两项功能都不需要登录 Steam，也不要求已有游戏库。

**[下载最新插件 ZIP](https://github.com/mydanyi/Armada-Installer-Decky/releases/latest)** · [插件问题反馈](https://github.com/mydanyi/Armada-Installer-Decky/issues)

发布页中请选择 `armada-installer-<版本>.zip`，不要选 GitHub 自动生成的 `Source code (zip)`。这里发布的是掌机插件；如果你要在电脑上备份系统、恢复原机或运行 Windows 安装向导，请看[主项目的 Windows 指南](https://github.com/mydanyi/ArmadaOS-Installer/blob/main/windows/docs/README.md)。掌机支持列表和安装镜像由 [Armada OS 主项目](https://github.com/armada-os/armada)提供。

## 从 SD 卡安装到内部存储

1. 用安装 SD 卡启动掌机，接上充电器，在 **系统安装** 页按 **检测磁盘**。面板会显示目标磁盘、分区布局、容量和供电状态。仅打开面板或查看方案不会写盘。
2. 根据检测结果核对清除范围：

   | 检测到的布局 | 可以怎么选 | 会清除什么 |
   | --- | --- | --- |
   | 全新布局（`fresh`） | 调整 Android 保留空间，查看 Armada 可用空间；只有确认正在充电才显示滑块。 | Android 将恢复出厂设置，**全部 Android 用户数据都会被清除**。请先另存照片、存档和应用数据。 |
   | 已有布局（`occupied`） | 沿用已有分区，不调整容量。 | 清除方案中列出的 Armada 目标分区，保留 Android 及其数据。 |

3. 在确认窗口再次核对磁盘和容量。取消或按 B 不会开始写入；明确确认后，关闭面板也不会取消安装。成功后按提示关机、拔出 SD 卡，再从内部存储启动。如果安装失败，可在启动菜单选择 SD 卡重新进入安装器；**UNINSTALL CFW** 不是重试步骤。

## 把 TF 卡接入游戏库

1. **先在 Android 分配空间。** 使用[智能 TF 卡分配器](https://github.com/ArmadaOS-Freedom/smart-tf-allocator)（[APK 下载](https://github.com/ArmadaOS-Freedom/smart-tf-allocator/releases/latest)）建立 Android 存储和 Linux 保留分区。**全新分配会清空整张卡**，已有文件请先备份。
2. **再在掌机上接入游戏库。** 插卡后打开 **TF 卡游戏库**，重新扫描并选择该卡。确认格式化时，插件只处理 Linux 保留分区 `p1`，将它格式化为 ext4；Android 的 `p2`、`p3` 及其数据保留。重新扫描和预览不会写盘。
3. **已有游戏库无需再格式化。** 插件会重新挂载并接入 Steam。若提示“已挂载、等待 Steam”，可稍后重试接入；重试不会格式化。已有 ext4 分区也不会被自动重新格式化。

面板提供系统安装、TF 卡游戏库和设置三个标签页。语言默认跟随 Steam/Decky，也可在设置页手动选择简体中文或英文。

## 开发与许可

在仓库根目录执行：

```sh
npm ci
npm test
npm run typecheck
npm run build
```

[界面源码](src/)调用 [Python 后端](py_modules/armada_installer/)完成磁盘检测、方案确认和任务状态查询。Rollup 将插件构建到 `dist/`；制作系统镜像时，`decky-build` 阶段会将其随其他插件一起安装。Android 与 Linux 之间如何识别同一张卡，见 [TF 卡交接协议](docs/tf-handoff.md)。

插件源码采用 [GPL-3.0-or-later](LICENSE)；Armada OS 和内置组件的许可见[系统项目说明](https://github.com/armada-os/armada/blob/main/LICENSE.md)。感谢 **深圳市退格科技有限公司** 对插件开发、测试和维护的支持。

[爱发电](https://afdian.com/a/meetmiku) · QQ 粉丝群：487945399 · QQ 交流二群：477426414
