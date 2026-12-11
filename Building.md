# 从源码构建

使用 Linux。需要 GCC、Clang、LLD、LLVM、Make、ZIP、Python 3、`uuid-dev`、`liblzma-dev` 和 `libssl-dev`。Windows 交叉编译需要 MinGW-w64；Android 模块、工具和应用组件需要 NDK。依赖版本可对照仓库 `.github/workflows/build.yml`。

```sh
git clone https://github.com/cvhhji/gbl_root_canoe.git
cd gbl_root_canoe
export NDK_PATH=/path/to/android-ndk
python3 -m pip install tree-sitter-language-pack==0.11.0 tree-sitter==0.25.2
make -C submodules/uefi build tools
make target_magisk_module USE_PREBUILT_EFI=1
```

| 目标 | 结果 |
| --- | --- |
| `target_toolkit_windows` | Windows 工具包 |
| `target_toolkit_linux` | Linux 工具包 |
| `target_toolkit_android` | Android arm64 工具包 |
| `target_magisk_module` | 手机模块 |
| `target_android_app_payload` | 供应用封装的 `canoe-payload.zip` |

工具包 ZIP 位于对应 `targets/toolkit_*/build/`，模块位于 `targets/magisk_module/build/module_android.zip`。应用组件位于 `tools/app_payload/build/`。构建这些文件不需要设备镜像。

## 应用组件

[应用仓库](https://github.com/cvhhji/gbl_root_manager) 的 `sources.lock.json` 固定本仓库提交。云端会按提交编译组件，记录来源和逐文件摘要，再封装进 APK。修改 EFI、模块或原生修补工具时，应提交到本平台仓库；应用 UI 和封装后端在应用仓库维护。

## 正式产物

正式版使用 GitHub Actions 构建。模块和三平台工具包使用同批 EFI 文件。发布时核对版本、标签提交及附件摘要，应用还需核对其内置平台提交。
