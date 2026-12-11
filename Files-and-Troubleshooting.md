# 文件位置与排错

| 内容 | 位置 |
| --- | --- |
| BDS | 原始 `efisp` 分区 |
| Android 加载器 | `/mnt/vendor/persist/efisp/boot.efi` |
| 回退加载器 | `/mnt/vendor/persist/efisp/boot_backup.efi` |
| 原始加载器 | 工具包根目录的 `ABL_original.efi` |
| 启动项 | `persist/efisp/BOOTENTRIES` |
| 工具子菜单 | `persist/efisp/tools/ENTRIES` |
| 菜单设置 | `persist/efisp/settings.fat` |
| 模块日志 | `/data/adb/modules/gbl_root_canoe/tmp/flash.log` |

`BOOTENTRIES` 的基本格式是 `名称:路径`，路径相对启动目录。Android Tools 的工具条目由 `tools/ENTRIES` 提供。应用可管理已有条目，修改前先确认文件路径。

## 安装失败

保存完整安装日志，以及模块 `tmp` 下的 `flash.log`。安装尚未生效时，日志可能在 `/data/adb/modules_update/gbl_root_canoe/tmp/`。同时记录机型、系统版本、当前槽位、模块版本和选择的修补项。

“启动文件修补失败”需要继续看详细日志。分区不存在、镜像特征不匹配、原生工具加载失败和写入受阻应分别处理。不要反复换同芯片其他机型的固件尝试。

## 修补后自动重启

记录最后修改的分区。若只改了 `init_boot`，先恢复本机对应版本的该分区，再收集 Recovery 中保留的启动日志。保留 root 的恢复镜像与官方镜像有区别，不要混用。

first-stage 和加载器处理不同阶段；能进入加载器不代表 Android 已挂载所有分区。修改文件系统后的镜像还需要符合分区大小、压缩格式和系统挂载要求。

## 菜单按键与存储

按键检测在枚举之后开始，检测前会清队列。第一屏亮起的时间并不等于检测窗口已经开始。反馈延迟时，请注明按键时间、菜单是否出现和固件版本。

## 卸载

卸载模块只移除管理程序，不恢复已写入的加载器、BDS 和分区。模块不保存分区镜像备份。应用的可选备份保存在下载目录，已存在的 `boot_backup.efi` 只是加载器回退文件。
