# AsterLink iOS 打包工程

本仓库是 [z7786/wenxi](https://github.com/z7786/wenxi) 的公开派生工程，用于通过 GitHub Actions 为 AsterLink（文析助手）生成 iOS ARM64 未签名 IPA。

## 构建入口

1. 打开本仓库的 **Actions**。
2. 选择 **Build AsterLink iOS IPA**。
3. 点击 **Run workflow**。
4. 默认从上游 `v2.2.5+225` 标签构建，与 Windows 2.2.5+225 版本对应。

工作流会完成 Flutter iOS 依赖锁定、原生下载核心编译、ARM64 设备构建、IPA 打包和结构校验。

## 产物

- Actions 运行页的 Artifact：`asterlink-ios-ipa-v2.2.5+225`
- GitHub Release 标签：`ios-v2.2.5-225`
- IPA 文件名：`asterlink-2.2.5+225-ios-arm64-unsigned.ipa`
- 同时提供 `SHA256SUMS.txt` 和说明文件

## 签名说明

工作流不持有 Apple 开发者证书，因此产物是未签名 IPA，不能直接安装到 iPhone 或上传 TestFlight。需要使用自己的 Apple 开发/分发证书和描述文件签名后再安装，或通过可自动签名的侧载工具处理。

本工程使用上游公开的 `config/build.community.json` 配置。原项目未公开的私有解析及远程控制配置不包含在构建中。

## 许可

上游源码和本派生工程遵循 AGPL-3.0。完整源码保留在本公开仓库及其上游来源中。
