[![English](https://img.shields.io/badge/Language-English-blue)](README.md) [![中文](https://img.shields.io/badge/%E8%AF%AD%E8%A8%80-%E4%B8%AD%E6%96%87-red)](README.zh-CN.md)

# Device Mask

源码 / 发布：https://github.com/SnzLabs/device-mask

![version](https://img.shields.io/badge/version-v1.0.46-blue)
![Android](https://img.shields.io/badge/Android-8.1%2B-green)
![LSPosed](https://img.shields.io/badge/LSPosed%20%2F%20Vector-module-teal)
![license](https://img.shields.io/badge/license-MIT-lightgrey)

**Device Mask** 是一款 LSPosed 模块，让所选应用看到不同的设备身份——型号、制造商、国家/地区、运营商、时区、EID 和 SIM 信息——而真实设备保持原样不受影响。这只是显示层面的伪装：检测或测试应用会显示所选数值，真实 eSIM、SIM 和手机永远不会被更改。

## 预览

<img src="https://raw.githubusercontent.com/SnzLabs/device-mask/main/screenshots/01-main.jpg" width="200" alt="主页"> <img src="https://raw.githubusercontent.com/SnzLabs/device-mask/main/screenshots/03-device-ids.jpg" width="200" alt="设备"> <img src="https://raw.githubusercontent.com/SnzLabs/device-mask/main/screenshots/05-sim1.jpg" width="200" alt="eSIM"> <img src="https://raw.githubusercontent.com/SnzLabs/device-mask/main/screenshots/02-privacy.jpg" width="200" alt="设置">  

- 包名：`io.github.snzlabs.devicemask`
- 当前版本：**1.0.46**（versionCode 87）

## v1.0.46 更新内容

**修复 Android 17 和 Android 18 beta。已完整测试，工作正常。**

- Android 17 支持：设备详情（设备名称、品牌、制造商、硬件、主板、产品、显示 ID）和指纹现在可在 Android 17 的目标应用中再次正确生效
- 目标应用数量已修正：主页、提示消息和 Diagnose 现在显示 LSPosed scope 中真实勾选的应用数量
- Scope 批准处理已修正：已在 LSPosed scope 中勾选的应用不再重复请求批准；仅新应用需要批准
- 设备详情伪装覆盖更全面，包括系统属性读取
- 目标应用选择和 scope 处理更流畅
- 整体稳定性和可靠性改进

要求：Android 8.1+ · LSPosed / Vector，libxposed API 101+。

## 它能做什么

选择一个设备配置——来自 1,177 款真实型号，或使用你自己的自定义数值——并按目标应用应用。目标应用随后会读取配置中的身份，而不是真实身份：

- **1,177 款设备型号**——21 个品牌、44 个国家/地区，可搜索选择。
- **设备身份**——型号、制造商、品牌、设备、产品、主板、硬件、构建指纹、构建 ID、显示、Android 版本、SDK、安全补丁、构建日期、bootloader、radio。
- **标识符**——Android ID、IMEI、MEID、序列号、硬件序列号、广告 ID（GAID）、GSF ID、Widevine DRM ID、MediaDRM ID、Firebase Installation ID、安装 / 实例 ID、设备 ID、Build ID、显示 ID、boot ID、网络 ID 以及厂商标识符（OAID/VAID/AAID、三星设备 ID、华为 ODID、小米 / 传音 / Vivo / Oppo / 一加 ID）。
- **eSIM / SIM**——“Enable eSIM support”（默认开启）会显示所选运营商的 eSIM 配置：运营商、国家/地区、ICCID、IMSI、EID、电话号码、MCC/MNC、网络类型、漫游和 SIM 状态，并提供可直接扫描的激活二维码。“Keep real eSIM”则保留你真实 eSIM 的身份（EID / ICCID / IMSI / 号码），同时设备身份仍被伪装。
- **位置与时间**——时区、区域设置 / 语言、国家/地区、GPS / 网络坐标、Wi-Fi 信息（SSID / BSSID / MAC / IP / 信号）、蓝牙名称 / 地址、基站信息（LAC / CID / TAC / PCI / EARFCN / ARFCN / 信号）。
- **硬件**——CPU / SoC、GPU、RAM、存储、显示（分辨率 / 密度 / 刷新率）、电池（电量 / 状态 / 健康度 / 温度 / 电压 / 容量 / 充电循环）、传感器、摄像头、音频采样率、Vulkan / OpenGL、WebView 用户代理。
- **按应用配置**——为每个目标应用设置不同身份，支持自定义数值、随机生成、导入 / 导出和配置备份。
- **Scope 助手**——搜索已安装应用，在 LSPosed scope 中勾选它们，模块会为你处理 scope 批准请求。
- **Diagnose**——在 v1.0.43 中新增：更清晰、更真实的设置状态检查，包括所选设备 / 运营商 / 目标应用、哪些标识符被伪装、哪些真实信息仍会泄露，以及针对泄露的自动修复 / 重新生成。
- **安全与工具**——PIN 锁与指纹解锁、隐藏应用图标、自动备份、二维码工具（扫描 / 创建 / 复制 / 保存 / 分享）。
- **Premium 功能**——高级伪装与实时诊断等功能通过订阅解锁。

## 下载

- LSPosed Store：在 LSPosed 中搜索 **Device Mask**，或从本仓库的 Releases 获取最新版本。
- 源码与发布：https://github.com/SnzLabs/device-mask/releases

## 注意事项

- 如果目标应用在切换配置后仍显示旧值，请清除其存储（1.0.46）。
- 仅显示层伪装：不会修改真实 eSIM、SIM 或设备数据。

## 许可证

MIT
