# 欢效 iOS SDK

本文介绍欢效 iOS SDK 的 CocoaPods 安装方式，支持直接接入及通过聚合平台接入。

- 当前版本：`1.6.261209`
- 系统要求：iOS 13.0 及以上

## 直接接入

将以下配置添加到项目的 `Podfile`，并将 `YourApp` 替换为 App 的实际 Target 名称。已有 Podfile 的项目，将两行 `source` 添加到文件顶部，将 SDK 依赖添加到对应的 Target 中。

```ruby
source 'https://github.com/AdHuanxiao/HuanxiaoSpecs.git'
source 'https://cdn.cocoapods.org/'

platform :ios, '13.0'

target 'YourApp' do
  use_frameworks! :linkage => :static

  pod 'HuanxiaoSDK', '1.6.261209'
end
```

在 `Podfile` 所在目录执行：

```bash
pod install --repo-update
```

安装完成后，使用生成的 `.xcworkspace` 文件打开项目。

## 聚合平台接入

如通过聚合平台接入，将上述 `pod 'HuanxiaoSDK', '1.6.261209'` 替换为对应平台的依赖即可。

| 聚合平台 | Podfile 配置 |
| --- | --- |
| Taku / TopOn | `pod 'HuanxiaoSDK/TakuAdapterSDK', '1.6.261209'` |
| 穿山甲 GroMore | `pod 'HuanxiaoSDK/GromoreAdapterSDK', '1.6.261209'` |
| ToBid | `pod 'HuanxiaoSDK/AwmAdapterSDK', '1.6.261209'` |
| 河木 | `pod 'HuanxiaoSDK/HemuAdapterSDK', '1.6.261209'` |

适配器会自动安装欢效核心 SDK 及对应平台 SDK，无需再单独添加欢效核心依赖。接入多个平台时，可添加多行对应的适配器配置，并保持欢效 SDK 与各适配器的版本一致。

完成依赖安装后，还需按照所用聚合平台的接入文档完成初始化和广告位配置。

## 升级 SDK

将 Podfile 中使用的欢效 SDK 及适配器版本号统一更新为目标版本，然后执行：

```bash
pod update HuanxiaoSDK
```

## 接入注意事项

- 保持欢效源在公共源之前。公共源用于安装适配器所依赖的第三方平台 SDK，以及项目中的其他公共 Pod。
- 从手动集成切换到 CocoaPods 时，请移除项目中手动添加的欢效 SDK 及适配器 Framework，避免重复引用。
- 从本地 `:path` 或 Git `:git` 方式切换时，请统一替换所有欢效 SDK 及适配器依赖的来源。
- 将 `Podfile.lock` 纳入版本管理。日常安装使用 `pod install`，需要升级 SDK 时再执行上述升级命令。
