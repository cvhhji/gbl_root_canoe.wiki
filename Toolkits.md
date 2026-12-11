# Canoe 工具包

解压完整工具包，把本机固件的 `abl.img` 放到 `images/abl.img`。Windows 双击 `build.bat`；Linux 执行 `bash build.sh`；Android 用支持脚本的文件管理器执行 `build.sh`。不需要输入路径参数。

成功后得到 `efisp/boot.efi`，原始加载器为根目录的 `ABL_original.efi`，修补过程保存在 `patch_log.txt`。工具包还提供 `BDS.efi`、启动项和工具子菜单。

## 入口能力与 Android 加载器

日志出现 `Warning: Failed to patch ABL GBL`，表示该 ABL 没有可用的旧入口。Android 加载器仍可能已生成，但仅复制这个文件不能建立完整启动入口。需要匹配本机的旧 ABL，或使用应用处理入口。

`boot.efi` 与入口 ABL 可以来自不同版本。Android 加载器应使用准备启动的固件版本，避免把旧入口固件中的加载器误用作系统加载器。

## 手动部署

需要 root，先确认本机布局和入口条件。把 `efisp/` 的内容复制到 `/mnt/vendor/persist/efisp/`，保留自己的设置，再将 `BDS.efi` 写入 `/dev/block/by-name/efisp`。这个分区保存原始 EFI 文件，不按 FAT 目录处理。

`ABL_original.efi` 是提取出的 Android 加载器，不能刷到 efisp 分区。手动安装前请读[安装指南](Installation)，首次部署的数据处理与已有环境更新不同。

工具包不会自动写手机分区。需要自动识别、写入和日志管理时，使用模块或 EFI Manager。
