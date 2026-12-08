# HuanxiaoSpecs

欢效 iOS SDK 官方 CocoaPods Specs 源。该仓库保存版本索引，SDK 二进制由 [huanxiao_ios_sdk](https://github.com/AdHuanxiao/huanxiao_ios_sdk) 对应的 Git tag 提供。

## 媒体接入

在 App 的 Podfile 中加入以下配置，将 `YourApp` 替换为实际 target 名称。欢效源放在公共源前，保留公共源以下载第三方平台依赖。

```ruby
source 'https://github.com/AdHuanxiao/HuanxiaoSpecs.git'
source 'https://cdn.cocoapods.org/'

platform :ios, '13.0'

target 'YourApp' do
  use_frameworks! :linkage => :static

  pod 'HuanxiaoSDK', '1.6.261207'

  # 按需开启对应平台适配器；会自动依赖 Core 和该平台 SDK。
  # pod 'HuanxiaoSDK/TakuAdapterSDK', '1.6.261207'
  # pod 'HuanxiaoSDK/GromoreAdapterSDK', '1.6.261207'
  # pod 'HuanxiaoSDK/AwmAdapterSDK', '1.6.261207'
  # pod 'HuanxiaoSDK/HemuAdapterSDK', '1.6.261207'
end
```

首次安装：

```sh
pod install --repo-update
```

安装后打开 App 的 `.xcworkspace`。日常构建保留并提交 `Podfile.lock`，执行 `pod install`。

升级时修改所用 HuanxiaoSDK Pod 的版本约束，再执行 `pod update HuanxiaoSDK`。从 `:path` 或 `:git` 接入迁移时，统一替换所有 HuanxiaoSDK subspec 的来源；不要同时手动集成同名 Framework。

`1.6.261207` 索引与 SDK 仓库同名 tag 的 podspec 完全一致。该版本的第三方平台依赖没有固定版本，媒体应保留自己的 `Podfile.lock`；后续升级第三方 SDK 时需要重新确认兼容性。

## 发布新版本

1. 在 SDK 源工程中更新版本并打包，提交到 SDK 发布仓库。
2. 创建与 podspec 版本一致的新 tag，并先将提交和 tag 推送到 GitHub。
3. 首次在发布者电脑注册 Specs 源：

   ```sh
   pod repo add huanxiao-specs https://github.com/AdHuanxiao/HuanxiaoSpecs.git
   ```

4. 确认待发布 podspec 与远端对应 tag 一致，再发布索引：

   ```sh
   pod repo push huanxiao-specs /path/to/HuanxiaoSDK.podspec \
     --sources=https://github.com/AdHuanxiao/HuanxiaoSpecs.git,https://cdn.cocoapods.org/ \
     --allow-warnings --skip-tests --no-overwrite
   ```

`--allow-warnings` 用于兼容现有 podspec 的 description 长度警告；发布前仍需检查其他警告并解决实际问题。

发布者需要仓库写入权限，媒体只需公开读取权限。已有 tag 和已发布索引保持不变；有修复时递增版本重新发布。
