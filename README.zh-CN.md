[![English](https://img.shields.io/badge/Language-English-blue)](README.md) [![中文](https://img.shields.io/badge/%E8%AF%AD%E8%A8%80-%E4%B8%AD%E6%96%87-red)](README.zh-CN.md)

# Device Mask

源码 / 发布：https://github.com/SnzLabs/device-mask

![version](https://img.shields.io/badge/version-v1.0.44-blue)
![Android](https://img.shields.io/badge/Android-8.1%2B-green)
![LSPosed](https://img.shields.io/badge/LSPosed%20%2F%20Vector-module-teal)
![license](https://img.shields.io/badge/license-MIT-lightgrey)

**Device Mask** 是一款 LSPosed 模块，让所选应用看到不同的设备身份——型号、制造商、国家/地区、运营商、时区、EID 和 SIM 信息——而真实设备保持原样不受影响。这只是显示层面的伪装：检测/测试应用会显示你所选的数值，真实的 eSIM、硬件、SIM 和系统数值永远不会被更改。

- 包名：`io.github.snzlabs.devicemask`
- 当前版本：**1.0.44**（versionCode 85）

## v1.0.44 更新内容
- Diagnose 现在会以清晰的措辞显示真实、准确的状态
- 可以轻松恢复之前的登录，并新增了复制用户名按钮
- 通知现在也会出现在系统通知栏中
- eSIM 支持现在完全遵循你的 EID 开关设置
- 更新弹窗现在带有下载最新版本的按钮
- 登录界面现在允许截图
- 整体稳定性和可靠性改进

- 系统要求：已 Root 的 Android（KernelSU 或 Magisk）+ LSPosed / Vector
- **无需向 Device Mask 本身授予 Root 权限。**
- 下载：[本仓库最新版本](https://github.com/Xposed-Modules-Repo/io.github.snzlabs.devicemask/releases/latest) · [源码仓库最新版本](https://github.com/SnzLabs/device-mask/releases/latest)

## 预览

<p>
<img src="screenshots/preview-model.jpg" alt="Device Mask - 型号与国家/地区" width="300">
<img src="screenshots/preview-privacy.jpg" alt="Device Mask - 隐私与设备 ID" width="300">
</p>

## 你可以用它做什么

- **伪装你的设备**——让任何所选应用看到另一台手机：型号、制造商、品牌、指纹和设备代号，来自 1068 款真实型号。
- **伪装你的位置和国家/地区**——GPS 坐标、国家/地区和时区会跟随你所选的国家/地区（220 个国家/地区、301 个时区）。
- **伪装你的网络**——按 SIM 卡分别伪装运营商、运营商名称、MCC/MNC、SIM 序列号（ICCID）、IMSI 和电话号码。
- **伪装你的 EID**——向应用显示的 eSIM 标识符可以改为所选设备对应的 EID。
- **启用 eSIM 支持**——检查设备是否支持 eSIM 的应用会看到设备支持 eSIM。
- **其余信息也能伪装**——IMEI、MAC 地址、WebView User-Agent 等，每一项都有独立的开关。

## 使用方法（如何应用）

1. 安装 Device Mask，并在 LSPosed / Vector 中启用它。
2. 在 LSPosed / Vector 作用域中勾选目标应用。
3. 打开 Device Mask，在 **Target apps（目标应用）** 列表中勾选相同的应用，选择型号和国家/地区，然后保存。（两处都要勾选：LSPosed/Vector 作用域 **以及** 应用内的 Target apps 列表。）
4. 强制停止目标应用后重新打开。

无需向 Device Mask 本身授予 Root 权限——只需在 LSPosed / Vector 中启用它并勾选目标应用。

## 功能特性

- **1068 款设备型号**，涵盖所有主流品牌，每款都附带真实的指纹和设备代号。
- **220 个国家/地区**，附带运营商、拨号代码、时区和 GPS 坐标；**301 个时区**。
- **逐功能开关**，可控制每一个伪装字段。
- **一键全部随机（Random all）**——点一下即可在你所选的国家/地区内随机生成设备身份和 SIM/移动网络字段，并使用该国家/地区正确的电话号码格式。悬浮快捷按钮让你随时一键操作。
- 兼容旧版 LSPosed 以及最新版本。
- **Diagnose（诊断）**——查看真实测得的模块状态，隐私数值会打码显示。v1.0.44 已修复框架绑定（Framework binder），Diagnose 会显示 “Framework binder: bound ✓”，且伪装与实时设置刷新已修复，更改会在目标应用中生效。“How to apply（如何应用）”已移至 Premium 徽章旁的 ? 按钮中。
- **Premium（高级版）**——免费版包含 10 款型号和 10 个国家/地区；Premium 解锁全部功能，包括时区和 EID 部分。

## 下载

从[本仓库的最新版本页面](https://github.com/Xposed-Modules-Repo/io.github.snzlabs.devicemask/releases/latest)下载最新 APK，或从[源码仓库的最新版本页面](https://github.com/SnzLabs/device-mask/releases/latest)下载。当前版本：**1.0.44**（versionCode 85）

## v1.0.44 更新内容
- Diagnose 现在会以清晰的措辞显示真实、准确的状态
- 可以轻松恢复之前的登录，并新增了复制用户名按钮
- 通知现在也会出现在系统通知栏中
- eSIM 支持现在完全遵循你的 EID 开关设置
- 更新弹窗现在带有下载最新版本的按钮
- 登录界面现在允许截图
- 整体稳定性和可靠性改进
。

## 注意事项

- 如果你从使用旧签名密钥的非常旧的版本升级，请先卸载一次，再安装本版本（1.0.44）。
- 这只是显示层面的伪装：真实的 eSIM、硬件、SIM 和系统数值永远不会被更改。
- 源码 / 发布：https://github.com/SnzLabs/device-mask

## 许可证

MIT——见 [LICENSE](LICENSE)。
