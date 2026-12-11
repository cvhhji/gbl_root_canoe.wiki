# 安装 Canoe

先确认设备属于 Canoe 平台，具备 root、兼容的 ABL 入口和可用的恢复方式。Hawi 的 UefiSecApp、qmcs 安装流程不能用于 Canoe。

## 用应用安装

安装 [EFI Manager](https://github.com/cvhhji/gbl_root_manager/releases/latest)，授予 root，在管理页确认平台为 Canoe。进入“安装”，读取当前槽位加载器。应用会检查当前 ABL 能否加载 efisp；需要旧版入口时，按产品名匹配内置旧 ABL，并检查摘要。缺少匹配文件时可以获取仓库版本或手动导入。

Android 的 `boot.efi` 仍从当前固件加载器生成。内置旧 ABL 只用于建立入口，不应该拿它替代当前固件的 Android 加载器。安装确认框会列出目标和可选修补。

## 用模块安装

在 KernelSU、Magisk 或 APatch 安装 `magisk_module.zip`，按音量键选择：

1. 语言。音量上为中文，音量下为英文；超时保留已有语言。
2. 是否修补 first-stage（init_boot）。
3. 是否修补 vendor_boot，仅限一加。
4. 确认当前槽 ABL 是官方原厂镜像；未确认应退出并恢复对应镜像。
5. 首次部署，或只安装更新模块。

已有 BDS、`persist/efisp/boot.efi` 且能正常启动时，选择“非首次安装”，保留现有入口。然后打开 WebUI 更新 BDS 和工具。

首次部署会生成 Android 加载器，把菜单和工具放入 `persist/efisp`，并把 BDS 刷入 efisp 分区。如果当前 ABL 不具备入口能力，安装器会单独询问是否使用匹配的旧 ABL。拒绝后中止安装。

**Canoe 模块的首次安装提示包含进入 Recovery 格式化 Data。** 这会清除用户数据，需事先备份并理解自己选择的启动状态。已有环境的日常模块更新不要选择首次安装。Hawi 不使用这套首次安装步骤。

## 可选修补

first-stage 处理 Android 首次挂载阶段，支持官方 `init` 和 root 保存的 `init.real`。已有 root 的镜像会保留其包装器和其他 ramdisk 文件。

vendor_boot 仅限一加，用于处理 `oplus_secure_guard_new` 的加载。这两项互不代替；修改受校验分区时，根据实际需求选择 first-stage。

模块不保存分区镜像备份。更新不同内容的 `boot.efi` 时，保留旧加载器为 `boot_backup.efi`；该文件不能恢复 `init_boot` 或 vendor_boot。

## 完成后

核对安装日志，再重启验证 Android 和 root。仅安装模块不代表 BDS 已更新；WebUI 的更新结果和实际文件都应检查。模块卸载不会恢复已部署的启动内容。
