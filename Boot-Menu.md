# 启动菜单与 Superfastboot

BDS 完成分区枚举后，会清空输入队列，再检测音量上键 2 秒。要进入菜单，请在检测期间按音量上；在检测开始前已经按下又松开的事件不会保留。音量键选择，电源键确认。

Android 启动项加载 `persist/efisp/boot.efi`。存在旧加载器时，可以用 Android backup 启动回退文件。Android Tools 下有 Reboot Tools、BL Tools、ARB Tools。工具会修改对应设备状态，使用前应确认自己需要的操作。

## Superfastboot

从启动菜单进入 Superfastboot 后，电脑可用 `fastboot devices` 检查连接。它提供分区查询、刷写和临时启动 EFI 程序等功能。常用的只读查询：

```sh
fastboot getvar current-slot
fastboot getvar has-slot:init_boot
fastboot getvar partition-size:init_boot_a
```

使用完整分区名可以明确目标槽位，例如 `init_boot_a`、`init_boot_b`。设备名称冲突、槽位或大小不能确认时，先停止操作并查看报错。

菜单最下面的“返回”会结束当前 USB 会话，直接回到启动菜单。之后可以再次进入 Superfastboot，不必重启。

## 设置

菜单设置保存在 `persist/efisp/settings.fat`，应用可管理启动项和菜单行为。正常更新会保留该文件。设置异常时先保存原文件和日志，不要直接格式化 persist 或整分区。
